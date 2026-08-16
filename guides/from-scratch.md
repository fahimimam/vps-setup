# From scratch — rebuild the VPS

> "If I completely destroyed my VPS tomorrow, how would I rebuild
> everything?"

This is the high-level reconstruction guide. Every step is either
verified against an existing artefact in the project repos, or
explicitly marked TODO/UNKNOWN.

## Overview

```mermaid
flowchart TD
    A[Fresh VPS] --> B[SSH setup]
    B --> C[Firewall]
    C --> D[Install software]
    D --> E[Clone repositories]
    E --> F[Build applications]
    F --> G[Configure Nginx]
    G --> H[Configure DNS]
    H --> I[Configure SSL]
    I --> J[Start applications]
    J --> K[Verify]
```

## 1. Fresh VPS

- Choose a Linux distribution. (TODO: confirm what runs today —
  likely Ubuntu LTS.)
- Pick a hostname. (TODO: confirm what is set today.)
- Set up **SSH key authentication** and **disable password auth** in
  `/etc/ssh/sshd_config` (`PasswordAuthentication no`).

## 2. User setup

```bash
# Create the deploy user.
sudo adduser fahimimam
sudo usermod -aG sudo fahimimam
```

## 3. Firewall

```bash
# Allow SSH and HTTPS.
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

> TODO: confirm the firewall front-end (provider-side panel vs
> `ufw` vs `iptables`).

## 4. Install required software

```bash
sudo apt update
sudo apt install -y nginx certbot jq rsync curl

# Go is only needed if you build on the VPS. Today the project
# builds locally and `scp`s the binary.
# sudo apt install -y golang
```

## 5. Clone repositories

```bash
sudo mkdir -p /var/www/portfolio
sudo chown fahimimam:fahimimam /var/www/portfolio

# Clone the project repos.
mkdir -p ~/go/src/github.com/fahimimam
cd ~/go/src/github.com/fahimimam
git clone https://github.com/fahimimam/portfolio.git
git clone https://github.com/fahimimam/lunch-tracker.git
```

## 6. Build applications

### Portfolio

```bash
cd ~/go/src/github.com/fahimimam/portfolio
hugo --minify
# Deploy to the webroot.
rsync -avz --delete public/ /var/www/portfolio/
```

### Lunch Tracker

```bash
cd ~/go/src/github.com/fahimimam/lunch-tracker
GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -trimpath -o lunch-tracker.linux .
sudo install -m 0755 lunch-tracker.linux /usr/local/bin/lunch-tracker
```

## 7. Configure services (systemd)

Create `/etc/systemd/system/lunch-tracker.service`:

```ini
[Unit]
Description=Lunch Tracker Go service
After=network.target

[Service]
Type=simple
User=www-data
Environment=LUNCH_ADDR=127.0.0.1:5000
ExecStart=/usr/local/bin/lunch-tracker
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

> TODO: capture the actual unit file from the VPS — `User`,
> `EnvironmentFile`, `WorkingDirectory`, exact `Restart=` policy.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now lunch-tracker.service
sudo systemctl status lunch-tracker.service --no-pager
```

## 8. Configure Nginx

Install the actual files. They are stored in this repo under
`infrastructure/nginx/snippets/` and conceptually at:

- `/etc/nginx/nginx.conf` (main config + the shared-secret `map`)
- `/etc/nginx/sites-enabled/portfolio` (server blocks for both domains)
- `/etc/nginx/snippets/lunch_tracker_proxy.conf`
- `/etc/nginx/snippets/hugo_routes.conf`

The exact file contents are in the linked docs above. To recreate
them, copy them by hand from this repo **or** ship them as files in
a config-management system (TODO: not yet done).

After copying:

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl enable nginx
```

## 9. Configure DNS

Point the following records at `103.42.5.178` (TODO: confirm):

- `fahimimam.pro.bd` → A
- `www.fahimimam.pro.bd` → A
- `fahimimam.sytes.net` → A

Verify:

```bash
dig +short fahimimam.pro.bd
dig +short fahimimam.sytes.net
```

## 10. Configure SSL

For each domain, see [ssl-setup.md](ssl-setup.md). One summary:

```bash
# Let's Encrypt.
sudo certbot certonly --webroot -w /var/www/portfolio \
    -d fahimimam.pro.bd -d www.fahimimam.pro.bd

# acme.sh for the free subdomain (if needed).
curl https://get.acme.sh | sh
~/.acme.sh/acme.sh --issue -d fahimimam.sytes.net --nginx
~/.acme.sh/acme.sh --install-cert -d fahimimam.sytes.net \
    --fullchain-file /etc/nginx/ssl/fahimimam.sytes.net.fullchain.pem \
    --key-file /etc/nginx/ssl/fahimimam.sytes.net.key \
    --reloadcmd "sudo systemctl reload nginx"
```

## 11. Configure non-interactive deploys

For each service, run the matching `vps-setup.sh`:

```bash
ssh fahimimam@103.42.5.178
sudo bash ~/go/src/github.com/fahimimam/lunch-tracker/vps-setup.sh
```

This installs `/etc/sudoers.d/lunch-tracker-deploy` so the deploy
script can `sudo install`, `sudo systemctl restart`, etc. without a
password prompt.

See [non-interactive-deploy.md](non-interactive-deploy.md).

## 12. Start applications

Nginx and lunch-tracker should already be enabled from step 7 and 8.
Verify:

```bash
sudo systemctl is-enabled nginx lunch-tracker.service
sudo systemctl is-active  nginx lunch-tracker.service
```

## 13. Verify

```bash
# Nginx is serving.
curl -sI https://fahimimam.pro.bd/   | head -n 1
curl -sI https://fahimimam.sytes.net/ | head -n 1

# The Go service is alive.
curl -fsS https://fahimimam.sytes.net/healthz | jq .

# The API works.
curl -fsS https://fahimimam.sytes.net/api/lunch/state | jq .

# 403 without secret on POST.
curl -sS -X POST https://fahimimam.sytes.net/api/lunch/clockin -d '{}'
# 200 with secret.
curl -fsS -X POST https://fahimimam.sytes.net/api/lunch/clockin \
  -H 'Content-Type: application/json' \
  -H 'X-Client-Secret: <SECRET>' \
  -d '{"date":"2026-08-16","clockIn":"9:00:00 AM"}'
```

## What's intentionally NOT in this guide

- Database setup — there isn't one. (lunch-tracker persists to
  `data.json`.)
- Container/orchestration — there isn't any. (systemd is sufficient.)
- CI — there isn't any. Deploys are manual `./deploy.sh`.

## See also

- [VPS reference](../infrastructure/vps.md)
- [Networking](../infrastructure/networking.md)
- [SSL reference](../infrastructure/ssl.md)
- [Services (systemd)](../infrastructure/services.md)
- [Nginx overview](../infrastructure/nginx/overview.md)
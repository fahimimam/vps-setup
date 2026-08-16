# Deployment — Lunch Tracker (Go service behind Nginx)

A small Go service that tracks daily clock-in / clock-out / leave and
exposes a JSON state and an HTML widget. Fronted by Nginx at
`https://fahimimam.sytes.net/api/lunch/*` (and
`https://fahimimam.pro.bd/api/lunch/*`).

## Project

| Field    | Value                                              |
|----------|----------------------------------------------------|
| Name     | Lunch Tracker                                      |
| Repo     | `github.com/fahimimam/lunch-tracker`               |
| Runtime  | Go (std-lib only, no external deps)                |
| Bind     | `127.0.0.1:5000` (loopback)                        |
| Domains  | `fahimimam.sytes.net`, `fahimimam.pro.bd`          |
| Webroot  | `/var/www/portfolio/` (the static site shares the same domain) |
| Storage  | `data.json` on disk (atomic tmp + rename writes)   |
| Unit     | `lunch-tracker.service`                            |

## Runtime

A single static Go binary at `/usr/local/bin/lunch-tracker`. Managed
by systemd. The widget HTML is embedded into the binary via
`//go:embed widget.go.tmpl`.

```mermaid
flowchart LR
    A[Tampermonkey userscript on pathao.com] -->|HTTPS POST /api/lunch/clockin| B[Nginx :443]
    C[Browser widget at /api/lunch/widget] -->|HTTPS GET /api/lunch/state| B
    B -->|location /api/lunch/| D[Go :5000<br/>loopback]
    D -->|reads/writes| E[data.json]
```

## Ports

- Public: `:443` only (no other ports are exposed).
- Internal: `:5000` on `127.0.0.1` — the Go service. Nginx proxies
  `/api/lunch/*` and `/healthz` to it.

> The Go service must bind to `127.0.0.1:5000`, not `0.0.0.0:5000`.
> If it binds to `0.0.0.0`, the port is publicly reachable and the
> shared-secret gate is the only defence.

## Nginx

The 443 server blocks for both domains include the shared
`lunch_tracker_proxy.conf` snippet:

```nginx
location /api/lunch/ {
    if ($lunch_block_reason) {
        return 403 $lunch_block_reason;
    }
    proxy_pass http://127.0.0.1:5000;
    proxy_http_version 1.1;
    proxy_set_header   Host              $host;
    proxy_set_header   X-Real-IP         $remote_addr;
    proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Proto $scheme;
    proxy_read_timeout 15s;
}
location = /healthz {
    proxy_pass http://127.0.0.1:5000;
    access_log off;
}
```

The `$lunch_block_reason` variable is set by the `map` block in
`/etc/nginx/nginx.conf` (http context).

See [the snippet docs](../infrastructure/nginx/snippets/lunch_tracker_proxy.conf.md)
for the full file.

## Process management

`/etc/systemd/system/lunch-tracker.service` (custom unit):

- `ExecStart=/usr/local/bin/lunch-tracker`
- env: `LUNCH_ADDR` (defaults to `127.0.0.1:5000`)
- restart on failure (TODO: capture exact policy)
- logs via `journalctl -u lunch-tracker.service`

## Deployment procedure

The repo ships a `deploy.sh`:

```bash
./deploy.sh
```

What it does:

1. `GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -trimpath -o lunch-tracker.linux .`
2. `scp` the binary to `/tmp/lunch-tracker.linux.new` on the VPS.
3. SSH in and run a non-interactive block that:
   - `sudo install -m 0755 /tmp/lunch-tracker.linux.new /usr/local/bin/lunch-tracker`
   - `sudo systemctl restart lunch-tracker.service`
   - `sudo systemctl status lunch-tracker.service --no-pager | head -n 5`
   - `rm -f /tmp/lunch-tracker.linux.new`
4. `curl -fsS https://fahimimam.sytes.net/healthz` → asserts
   `.ok == true`.

> ⚠️ **Active issue.** The latest `deploy.sh` run failed with
> `sudo: a terminal is required to read the password`. See
> [Incident: deploy.sh password prompt](../incidents/2026-08-16-deploy-sh-sudo-prompt.md).
> The fix is the `/etc/sudoers.d/lunch-tracker-deploy` rule installed
> by `vps-setup.sh`.

### The non-interactive deploy setup

A one-time script on the VPS (`vps-setup.sh`) installs
`/etc/sudoers.d/lunch-tracker-deploy` with NOPASSWD only for the exact
commands `deploy.sh` runs:

```text
fahimimam ALL=(root) NOPASSWD: \
    /usr/bin/install -m 0755 /tmp/lunch-tracker.linux.new /usr/local/bin/lunch-tracker, \
    /bin/systemctl restart lunch-tracker.service, \
    /bin/systemctl status lunch-tracker.service, \
    /bin/rm -f /tmp/lunch-tracker.linux.new
```

`visudo -c -f <rule>` validates the syntax before the script exits.
Everything else still requires a password — least-privilege.

See [the non-interactive deploy guide](../guides/non-interactive-deploy.md).

## Verification

```bash
# 1. The Go service is up locally on the VPS.
ssh fahimimam@103.42.5.178 'curl -fsS http://127.0.0.1:5000/healthz | jq .'

# 2. Nginx can reach it through HTTPS.
curl -fsS https://fahimimam.sytes.net/healthz | jq .

# 3. State endpoint.
curl -fsS https://fahimimam.sytes.net/api/lunch/state | jq .

# 4. Widget HTML.
curl -sI https://fahimimam.sytes.net/api/lunch/widget | head -n 1

# 5. CORS preflight.
curl -s -X OPTIONS https://fahimimam.sytes.net/api/lunch/state \
  -H 'Origin: https://www.google.com' \
  -H 'Access-Control-Request-Method: GET' -I | grep -i access-control

# 6. POST gate (expect 403 without secret, 200 with secret).
curl -fsS -X POST https://fahimimam.sytes.net/api/lunch/clockin \
  -H 'Content-Type: application/json' \
  -d '{}'  # → 403
curl -fsS -X POST https://fahimimam.sytes.net/api/lunch/clockin \
  -H 'Content-Type: application/json' \
  -H 'X-Client-Secret: <SECRET>' \
  -d '{"date":"2026-08-16","clockIn":"9:00:00 AM"}'  # → 200
```

## Rollback

```bash
# SSH in and stop the service.
ssh fahimimam@103.42.5.178
sudo systemctl stop lunch-tracker.service

# Revert to a known-good binary (assuming the previous one is in /var/backups or
# still on disk — TODO: confirm a backup rotation exists).
sudo install -m 0755 /var/backups/lunch-tracker /usr/local/bin/lunch-tracker
sudo systemctl start lunch-tracker.service
curl -fsS https://fahimimam.sytes.net/healthz
```

> TODO: confirm whether the previous binary is auto-saved before
> install. Today `deploy.sh` does `install` (overwrite), not
> `install … -b`.

## See also

- [`deployments/portfolio.md`](portfolio.md) — sibling project.
- [Decision 002 — localhost binding](../decisions/002-application-localhost-binding.md)
- [Decision 003 — systemd](../decisions/003-process-management-systemd.md)
- [Decision 005 — POST secret gate](../decisions/005-post-secret-gate.md)
- [Active deploy issue](../incidents/2026-08-16-deploy-sh-sudo-prompt.md)
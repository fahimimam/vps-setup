# Guide — Deploy a Go app to the VPS

End-to-end checklist for taking a new Go service from "compiles
locally" to "behind Nginx, controlled by systemd, deployable via
`./deploy.sh`".

## What the result looks like

```mermaid
flowchart LR
    A[github.com/<you>/<service>] -->|go build| B[linux/amd64 binary]
    B -->|scp| C[/tmp/<service>.linux.new]
    C -->|sudo install| D[/usr/local/bin/<service>]
    D -->|systemd| E[systemd unit]
    E -->|loopback| F[Nginx :443]
    F -->|public| G[Visitor]
```

## One-time VPS setup

1. **System user** (probably already `fahimimam`).
2. **`/etc/sudoers.d/<service>-deploy`** — NOPASSWD only for the
   exact commands your `deploy.sh` runs. See
   [non-interactive-deploy.md](non-interactive-deploy.md).
3. **Nginx server block** with a `location` that proxies to the
   loopback port. See
   [nginx-reverse-proxy.md](nginx-reverse-proxy.md).
4. **DNS** — point the host name at the VPS IP. See
   [infrastructure/dns.md](../infrastructure/dns.md).
5. **TLS** — let's encrypt (or acme.sh) for the new domain. See
   [ssl-setup.md](ssl-setup.md).

## Project setup (in the Go repo)

1. **Cross-compile script / Makefile target.**
   ```bash
   GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -trimpath \
       -o <service>.linux .
   ```
2. **Bind to loopback.** The binary must listen on `127.0.0.1:<port>`,
   not `0.0.0.0`. (`LUNCH_ADDR=127.0.0.1:5000` is the canonical env
   var for this codebase.)
3. **Embed any static assets.** `//go:embed widget.go.tmpl` for HTML
   templates, etc. This means the binary contains everything —
   no extra files to keep in sync.
4. **`.gitignore`** — the cross-compiled binary, the test artefacts,
   `data.json`, etc.

## The `deploy.sh` script

A canonical deploy script for this VPS follows this pattern:

```bash
#!/bin/bash
set -e

VPS_USER="fahimimam"
VPS_HOST="103.42.5.178"
REMOTE_TMP="/tmp/<service>.linux.new"
REMOTE_BIN="/usr/local/bin/<service>"
SERVICE_NAME="<service>.service"
HEALTH_URL="https://<your-domain>/<healthz-or-other>"

LOCAL_BIN="<service>.linux"
PROJECT_DIR="$(cd "$(dirname "$0")" && pwd)"

echo "🔨 Cross-compiling..."
cd "$PROJECT_DIR"
GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -trimpath -o "$LOCAL_BIN" .

ls -lh "$LOCAL_BIN"
read -p "Deploy to $VPS_USER@$VPS_HOST? (y/n) " -n 1 -r
echo
[[ $REPLY =~ ^[Yy]$ ]] || { rm -f "$LOCAL_BIN"; exit 1; }

echo "🚀 Uploading binary..."
scp "$LOCAL_BIN" "$VPS_USER@$VPS_HOST:$REMOTE_TMP"

echo "🔧 Installing and restarting..."
ssh "$VPS_USER@$VPS_HOST" "
    set -e
    sudo install -m 0755 $REMOTE_TMP $REMOTE_BIN
    sudo systemctl restart $SERVICE_NAME
    sudo systemctl status $SERVICE_NAME --no-pager | head -n 5
    rm -f $REMOTE_TMP
"

echo "🩺 Health check..."
if curl -fsS "$HEALTH_URL" | jq -e '<healthcheck assertion>' > /dev/null; then
    echo "✅ Live"
else
    echo "❌ Failed — check 'journalctl -u $SERVICE_NAME -n 80'"
    rm -f "$LOCAL_BIN"
    exit 1
fi

rm -f "$LOCAL_BIN"
```

> ⚠️ **This script needs `sudo -n` everywhere it calls `sudo`.**
> The `/etc/sudoers.d/<service>-deploy` rule installed by
> `vps-setup.sh` is what makes this work. Without it, the script
> hangs at `sudo: a terminal is required to read the password`.

## Verification

```bash
# 1. Process is alive.
sudo systemctl status <service>.service --no-pager

# 2. Listening on loopback.
ss -lntp | grep ':<port>'

# 3. Local health.
curl -fsS http://127.0.0.1:<port>/healthz

# 4. Public reachability through Nginx.
curl -fsS https://<your-domain>/healthz
```

## Rollback

```bash
# If the new binary is broken, stop the service and copy the previous
# binary back. (TODO: confirm a backup rotation exists on the VPS.)
sudo systemctl stop <service>.service
sudo install -m 0755 /var/backups/<service> /usr/local/bin/<service>
sudo systemctl start <service>.service
```

## See also

- [Non-interactive deploy](non-interactive-deploy.md) — for the sudoers
  rule.
- [Nginx reverse proxy](nginx-reverse-proxy.md)
- [SSL setup](ssl-setup.md)
- [New project deployment](new-project-deployment.md)
- [Decision 003 — systemd](../decisions/003-process-management-systemd.md)
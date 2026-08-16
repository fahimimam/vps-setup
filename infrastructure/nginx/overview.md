# Nginx — overview

Nginx is the **single public entry point** for everything on the VPS.
It terminates TLS, serves static files, and reverse-proxies to backend
services over loopback.

## Why Nginx (and not the app directly)

- TLS termination in one place — one cert per domain, not per app.
- Centralised logging, gzip, security headers.
- A reverse proxy is the **only** way to safely expose a Go service
  that listens on `127.0.0.1:5000` without opening a public port.
- Path-based routing means multiple apps can share a single origin
  (e.g. `https://fahimimam.sytes.net/` for the static site and
  `https://fahimimam.sytes.net/api/lunch/*` for the API).

See [decisions/001 — Nginx as reverse proxy](../../decisions/001-nginx-as-reverse-proxy.md).

## What Nginx actually does on this box

```mermaid
flowchart LR
    A[User<br/>browser] --> B[DNS<br/>fahimimam.pro.bd → 103.42.5.178]
    B --> C[Nginx :443]
    C -->|TLS, gzip, headers, logs| D{Port 80<br/>redirect?}
    D -->|yes| C
    C -->|location /| E[Hugo /var/www/portfolio]
    C -->|location /api/lunch/| F[Go :5000<br/>loopback]
    C -->|location = /healthz| F
```

## Filesystem layout on the VPS

- `/etc/nginx/nginx.conf` — main config (`http {}` block includes the
  shared-secret `map` and the `sites-enabled/` glob).
- `/etc/nginx/sites-enabled/<name>` — one file per public site.
  Loaded via `include /etc/nginx/sites-enabled/*;`.
- `/etc/nginx/snippets/<name>.conf` — reusable blocks pulled into
  multiple sites with `include /etc/nginx/snippets/<name>.conf;`.
- `/etc/nginx/ssl/` — non-Let's Encrypt certificates (acme.sh).

> ⚠️ **Never leave `.bak` files in `sites-enabled/`.** Nginx loads
> every file matching the `*` glob, and a duplicate `server { ... }`
> block causes confusing 403s. Keep backups in
> `/etc/nginx/sites-enabled-backups/` instead.

## The two public server blocks today

| Site                | File                       | Cert path                                                  |
|---------------------|----------------------------|------------------------------------------------------------|
| `fahimimam.pro.bd`  | `/etc/nginx/sites-enabled/portfolio` | `/etc/letsencrypt/live/fahimimam.pro.bd/fullchain.pem` |
| `fahimimam.sytes.net` | (same file, second block) | `/etc/nginx/ssl/fahimimam.sytes.net.fullchain.pem`         |

Both blocks `include` the same two snippets:

- `snippets/lunch_tracker_proxy.conf` — `/api/lunch/*` and `/healthz`
  reverse proxy, gzip, root, security headers.
- `snippets/hugo_routes.conf` — Hugo route fallbacks, static-asset
  caching, custom 404.

## Useful commands

```bash
# Validate config without applying.
sudo nginx -t

# Reload (zero-downtime).
sudo systemctl reload nginx

# Tail logs.
sudo tail -f /var/log/nginx/portfolio-access.log
sudo tail -f /var/log/nginx/portfolio-error.log

# Active connections.
sudo ss -lntp | grep -E ':(80|443)\b'
```

## What is in this section

- [Configuration tree](configuration.md) — what each file holds.
- [Reverse proxy](reverse-proxy.md) — `proxy_pass`, headers, timeouts.
- [Server blocks](server-blocks.md) — HTTP→HTTPS, multi-domain.
- [Multi-domain mirror](multi-domain.md) — how two domains share one
  build.
- [Snippets](snippets/) — the actual `.conf` snippets currently in
  use on the VPS.

## See also

- [SSL](../ssl.md)
- [Networking](../networking.md)
- [Troubleshooting: Nginx](../../troubleshooting/nginx/502-bad-gateway.md)

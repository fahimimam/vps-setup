# Networking

All inbound traffic enters on the **public IPs of the VPS** and exits
either via Nginx (public) or via loopback (to backends).

## Public ↔ internal port map

| Port (public) | Service               | Lands on (inside VPS)               | Notes |
|---------------|------------------------|-------------------------------------|-------|
| `80`  / `tcp`  | Nginx (HTTP)           | HTTPS redirect + ACME webroot       | Always redirect to 443. ACME challenge is exempted via `location /.well-known/acme-challenge/`. |
| `443` / `tcp`  | Nginx (HTTPS)          | App / static                        | One server block per domain. |
| `5000`        | **Internal only**      | `127.0.0.1:5000` (lunch-tracker)    | Not exposed to the internet — Nginx proxies `/api/lunch/*` and `/healthz` to it. |

> TODO: confirm the firewall front-end (provider side vs `ufw`/`iptables`).

## Why the backend binds to 127.0.0.1

The Go service for lunch-tracker is configured to listen on
`127.0.0.1:5000`. There are **two reasons** for this:

1. **No public attack surface.** Closing the box's `:5000` to the
   internet means only Nginx (which we control) can reach it. CORS
   stops being the only line of defence.
2. **No port forwarding / firewall rules to manage.** Adding more
   services is purely a matter of Nginx config + systemd unit —
   no public port to open.

See [decisions/002 — Application localhost binding](../decisions/002-application-localhost-binding.md).

## Inspecting what is currently listening

Two commands cover most cases:

```bash
# All IPv4 listeners with the owning process.
ss -lntp

# Same idea, host names resolved.
netstat -lntp
```

If a service is missing from the list, the typical culprits are:

- the service is not running (`systemctl status <name>`),
- it bound to a different interface (e.g. `::1` only, not `0.0.0.0`),
- it is running inside a namespace/container.

## Connectivity troubleshooting ladder

For "Nginx returns 502 but the service is fine" cases:

```bash
# Is the service actually listening?
ss -lntp | grep ':5000'

# From the VPS itself, can we reach it?
curl -fsS http://127.0.0.1:5000/healthz

# Public reachability of the same endpoint through Nginx?
curl -fsSI https://fahimimam.sytes.net/healthz
```

If the local `curl` works but the public one doesn't, look at Nginx
configuration and provider firewall in that order.

## Ports that must NEVER be exposed publicly

- `:5000` (Go backend) — meant to be loopback only.
- any database/redis port — `> UNKNOWN: confirm there is no Postgres/Redis`
  on this VPS. Today there is none (lunch-tracker persists to a flat
  JSON file).
- `22` — keep SSH on a non-default port only if the provider allows it.
  > TODO: confirm the SSH port.

## Inbound from other origins

- The lunch tracker userscript runs in the **Pathao HRMS** web UI;
  it POSTs cross-origin to `https://fahimimam.sytes.net/api/lunch/...`.
  This is why CORS allow-listing and the shared-secret gate both exist
  on the same origin.

## See also

- [Nginx reverse proxy](nginx/reverse-proxy.md)
- [SSL](ssl.md)
- [Domain & DNS](dns.md)
- [Troubleshooting: ports](../../troubleshooting/networking/port-debugging.md)
- [Troubleshooting: connectivity](../../troubleshooting/networking/connectivity.md)

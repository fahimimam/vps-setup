# 502 Bad Gateway from Nginx

The most common error on this VPS. Always caused by **Nginx trying to
talk to an upstream it cannot reach.**

## Diagnosis ladder

```mermaid
flowchart TD
    A[502 Bad Gateway] --> B{Is the upstream service running?}
    B -- no --> C[systemctl status / journalctl -u <service>]
    B -- yes --> D{Bind address correct?}
    D -- wrong --> E[Fix LUNCH_ADDR or proxy_pass]
    D -- ok --> F{Nginx can reach 127.0.0.1:<port>?}
    F -- no --> G[ss -lntp to confirm listening interface]
    F -- yes --> H{proxy_pass URI rewriting issue?}
    H -- yes --> I[Remove trailing path from proxy_pass]
    H -- no --> J{Logs?}
    J --> K[/var/log/nginx/<site>-error.log]
```

## Most likely causes (in this order)

1. **The Go service isn't running.**
   ```bash
   sudo systemctl status lunch-tracker.service --no-pager
   sudo journalctl -u lunch-tracker.service -n 50 --no-pager
   ```
2. **The service is running but bound to the wrong address.**
   It must be on `127.0.0.1:5000`, not `0.0.0.0:5000` or `:5000`.
   ```bash
   ss -lntp | grep ':5000'
   ```
3. **`proxy_pass` URI rewrite.** Trailing path on `proxy_pass`
   silently rewrites the upstream URI.
   ```nginx
   # WRONG — strips /api/lunch/ from the upstream URI.
   proxy_pass http://127.0.0.1:5000/api;
   # RIGHT
   proxy_pass http://127.0.0.1:5000;
   ```
4. **Nginx config didn't reload.**
   ```bash
   sudo nginx -t
   sudo systemctl reload nginx
   ```
5. **Nginx can't reach loopback at all.** Rare. Check
   `/etc/nginx/nginx.conf` for an `upstream` block that points
   somewhere wrong.

## Useful one-liners

```bash
# Local: can the Go service answer?
curl -fsS http://127.0.0.1:5000/healthz

# Remote: can Nginx answer?
curl -sI https://fahimimam.sytes.net/healthz | head -n 1

# Error tail.
sudo tail -n 50 /var/log/nginx/portfolio-error.log
```

## See also

- [Nginx reverse proxy](../infrastructure/nginx/reverse-proxy.md)
- [Active issue: deploy.sh password prompt](../../incidents/2026-08-16-deploy-sh-sudo-prompt.md)
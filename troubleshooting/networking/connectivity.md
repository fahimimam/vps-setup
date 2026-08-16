# Connectivity

Public request returns 502 / connection refused / timeout. The
service is "running" but unreachable.

## Ladder

```mermaid
flowchart TD
    A[Public 5xx / timeout] --> B{Service up locally?}
    B -- no --> C[systemctl status / journalctl]
    B -- yes --> D{Service on loopback?}
    D -- no --> E[Bind to 127.0.0.1, not 0.0.0.0]
    D -- yes --> F{Nginx can proxy_pass it?}
    F -- no --> G[Nginx config error - nginx -t]
    F -- yes --> H{Public firewall?}
    H -- blocked --> I[Open port 80/443 on firewall]
    H -- open --> J{DNS points at VPS?}
    J -- no --> K[Fix DNS A records]
    J -- yes --> L[Provider side firewall / NAT]
```

## Useful commands

```bash
# Can the VPS reach itself on the loopback port?
ssh fahimimam@103.42.5.178 'curl -fsS http://127.0.0.1:5000/healthz'

# Can the public reach Nginx?
curl -sI https://fahimimam.sytes.net/healthz | head -n 1

# Is the firewall letting HTTPS through?
sudo ufw status

# DNS resolution.
dig +short fahimimam.sytes.net
```

## See also

- [Networking reference](../../infrastructure/networking.md)
- [Port debugging](port-debugging.md)
- [DNS](dns.md)
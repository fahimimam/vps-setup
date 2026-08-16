# DNS

## Quick checks

```bash
dig +short fahimimam.pro.bd
dig +short fahimimam.sytes.net
```

If those return the expected A records (`103.42.5.178` — TODO confirm),
DNS is fine.

## Common failures

| Symptom | Cause |
|---------|-------|
| `dig` returns NXDOMAIN | The hostname doesn't exist in DNS, or the zone file isn't published yet. |
| `dig` returns the old IP | DNS cache. Wait for TTL, or `sudo systemd-resolve --flush-caches`. |
| `dig` returns nothing | The resolver can't reach the authoritative server. Try `dig @8.8.8.8 <host>`. |
| Works from one ISP, not another | DNS propagation lag. Or the second ISP is using a stale cache. |

## See also

- [DNS reference](../../infrastructure/dns.md)
- [Connectivity](connectivity.md)
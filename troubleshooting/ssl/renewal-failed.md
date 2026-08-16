# Cert renewal failed

## Diagnosis

```bash
# Dry-run.
sudo certbot renew --dry-run --webroot -w /var/www/portfolio

# Live, with verbose output.
sudo certbot renew --webroot -w /var/www/portfolio -v
```

## Common failures

| Symptom | Cause |
|---------|-------|
| `Challenge failed for domain` | The HTTP server block doesn't exempt `/.well-known/acme-challenge/`. Confirm the `location` is in the `*:80` server block. |
| `Could not bind to port 80` | Certbot tried `--standalone` instead of `--webroot`. Force webroot mode. |
| `Missing command line flag` | The `webroot` plugin expects `-w /path` and `-d domain`. |
| `Rate limit` | Too many failed issuances — wait an hour or use the staging server. |

## The fix ladder

1. Re-run with `--webroot -w /var/www/portfolio` explicitly.
2. `curl http://<domain>/.well-known/acme-challenge/test` — expect
   "not found" but **not** a 301.
3. If ACME is fine but Nginx still serves the old cert, reload.

## See also

- [Certificate debugging](certificate-debugging.md)
- [SSL reference](../../infrastructure/ssl.md)
# Certificate debugging

## Quick checks

```bash
# What cert is Nginx actually serving?
echo | openssl s_client -connect <host>:443 -servername <host> 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# What cert does the file point to (file system sanity)?
openssl x509 -in /etc/letsencrypt/live/<domain>/fullchain.pem \
  -noout -subject -dates
```

If those don't match, Nginx is either reading the wrong file or the
file has been overwritten and Nginx wasn't reloaded.

## Common failures

| Symptom | Cause |
|---------|-------|
| Browser shows old cert after renewal | `sudo systemctl reload nginx` was skipped. |
| `ERR_CERT_AUTHORITY_INVALID` | Wrong chain in `fullchain.pem`. Confirm the file is the **fullchain**, not the leaf cert only. |
| `NET::ERR_CERT_DATE_INVALID` | Renewal failed. Run `certbot renew --webroot -w /var/www/portfolio` manually. |
| Two server blocks for the same host | One cert overwrites the other. |

## See also

- [SSL reference](../../infrastructure/ssl.md)
- [Renewal failed](renewal-failed.md)
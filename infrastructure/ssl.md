# SSL / HTTPS

Two domains, two different certificate authorities, both terminating
in Nginx.

## Certificates in use today

| Domain                | Cert authority          | Path on the VPS                                               | Renewal tool          |
|-----------------------|-------------------------|---------------------------------------------------------------|-----------------------|
| `fahimimam.pro.bd`    | Let's Encrypt           | `/etc/letsencrypt/live/fahimimam.pro.bd/fullchain.pem` (+key) | `certbot`             |
| `fahimimam.sytes.net` | acme.sh / ZeroSSL       | `/etc/nginx/ssl/fahimimam.sytes.net.fullchain.pem` (+key)     | `acme.sh` cron        |

> TODO: confirm the path for `fahimimam.pro.bd` is exactly
> `/etc/letsencrypt/live/<domain>/`. Also confirm the `acme.sh` cron
> frequency and where the renewal logs land.

## TLS posture (what Nginx enforces)

- Protocols: `TLSv1.2` + `TLSv1.3` only.
  (`TLSv1` / `TLSv1.1` are dropped — they are insecure.)
- Server ciphers preferred (`ssl_prefer_server_ciphers on`).
- Cipher list: `HIGH:!aNULL:!MD5`.
- HTTP/2 enabled (`listen 443 ssl http2`).

> TODO: confirm the precise cipher list. Today it is `HIGH:!aNULL:!MD5`
> in the portfolio server block; consider tightening to a Mozilla
> "intermediate" profile during the next cert rotation.

## Renewal

Two renewal pipelines run independently:

1. **Let's Encrypt (`certbot`)** — renews via webroot using
   `/var/www/portfolio` (the Hugo root). It then re-issues Nginx.
2. **`acme.sh`** — renews via its own cron; certs land in
   `/etc/nginx/ssl/`. Nginx does **not** need a reload if the file
   path doesn't change, but a reload is harmless.

### Manual renewal commands

```bash
# Let's Encrypt — DO NOT pass `--nginx` to certbot. It rewrites the
# server block in place and reorders lines, breaking the rule order
# we expect (security headers before routes, etc.).
sudo certbot renew --webroot -w /var/www/portfolio
sudo systemctl reload nginx

# acme.sh
sudo /etc/nginx/ssl/<your-acme-script>.sh fahimimam.sytes.net
sudo systemctl reload nginx
```

### Verify a cert is fresh

```bash
# Expiry and issuer for the LE cert.
echo | openssl s_client -connect fahimimam.pro.bd:443 -servername fahimimam.pro.bd 2>/dev/null \
  | openssl x509 -noout -dates -issuer

# Same for the acme.sh one.
echo | openssl s_client -connect fahimimam.sytes.net:443 -servername fahimimam.sytes.net 2>/dev/null \
  | openssl x509 -noout -dates -issuer
```

## Why two CAs?

- `pro.bd` is the canonical name → Let's Encrypt (most common, easy
  automation).
- `sytes.net` is a "free subdomain" service that is sometimes slow to
  issue through Let's Encrypt → `acme.sh` with the ZeroSSL CA was used
  instead.

## See also

- [Nginx: server blocks](nginx/server-blocks.md) — where the cert
  paths are referenced.
- [From-scratch rebuild — SSL step](../guides/from-scratch.md)
- [Troubleshooting: SSL](../../troubleshooting/ssl/certificate-debugging.md)
- [Troubleshooting: cert renewal](../../troubleshooting/ssl/renewal-failed.md)

# Guide — SSL setup

Two paths: **Let's Encrypt** (canonical) and **acme.sh / ZeroSSL**
(for domains where Let's Encrypt is finicky).

## Let's Encrypt (certbot)

### One-time install

```bash
sudo apt install certbot
```

### Issue a cert for the production domain

```bash
sudo certbot certonly --webroot -w /var/www/portfolio \
    -d fahimimam.pro.bd -d www.fahimimam.pro.bd
```

The webroot (`/var/www/portfolio`) is the same `root` Nginx uses for
the static site. The ACME challenge is served host-agnostically from
that location, so one webroot works for every domain that maps to
this box.

### Reference the cert in the server block

```nginx
server {
    listen 443 ssl http2;
    server_name fahimimam.pro.bd;

    ssl_certificate     /etc/letsencrypt/live/fahimimam.pro.bd/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/fahimimam.pro.bd/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers         HIGH:!aNULL:!MD5;
}
```

The `--webroot` path must match the `root` of the 443 server block.
The ACME `location /.well-known/acme-challenge/` in the HTTP server
block must also point at this same root.

### Renew

```bash
sudo certbot renew --webroot -w /var/www/portfolio
sudo systemctl reload nginx
```

> ⚠️ **Do NOT use `certbot --nginx` to renew.** It rewrites the
> server block in place: reorders lines, adds its own `listen 443`
> line, and adds a 301 inside the 443 block. Renew via webroot.

## acme.sh (for free / restricted subdomains)

### Install

```bash
curl https://get.acme.sh | sh
source ~/.bashrc   # expose the alias
```

### Issue a cert

```bash
# Standalone mode requires port 80 to be free; use --nginx if not.
~/.acme.sh/acme.sh --issue -d fahimimam.sytes.net --nginx
~/.acme.sh/acme.sh --install-cert -d fahimimam.sytes.net \
    --fullchain-file /etc/nginx/ssl/fahimimam.sytes.net.fullchain.pem \
    --key-file /etc/nginx/ssl/fahimimam.sytes.net.key \
    --reloadcmd "sudo systemctl reload nginx"
```

Certs land in `/etc/nginx/ssl/`. Restart-less: the renewal script
copies them in place and reloads Nginx.

### Default CA

`acme.sh` defaulted to ZeroSSL in 2021+. If you want plain Let's
Encrypt:

```bash
~/.acme.sh/acme.sh --set-default-ca --server letsencrypt
```

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| `Challenge failed` | The HTTP server block isn't exempting `/.well-known/acme-challenge/`. |
| `Connection refused` on port 80 | The standalone hook can't bind because Nginx is on `:80`. Use `--nginx` or `--webroot`. |
| Chrome shows the old cert | Nginx wasn't reloaded. Old key still in memory. |
| HSTS preloads fail | `Strict-Transport-Security` header not set. (TODO: not currently set.) |

## See also

- [SSL reference](../infrastructure/ssl.md)
- [DNS](../infrastructure/dns.md)
- [Troubleshooting: SSL](../troubleshooting/ssl/certificate-debugging.md)
- [Troubleshooting: renewal failed](../troubleshooting/ssl/renewal-failed.md)
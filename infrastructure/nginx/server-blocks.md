# Nginx — server blocks

The `server { ... }` blocks currently live in
`/etc/nginx/sites-enabled/portfolio`.

## HTTP → HTTPS with ACME exemption

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name 103.42.5.178 fahimimam.pro.bd www.fahimimam.pro.bd portfolio.fahimimam.pro.bd fahimimam.sytes.net;

    # ACME challenges served without redirect (host-agnostic).
    location /.well-known/acme-challenge/ {
        root /var/www/portfolio;
    }

    # Everything else: redirect to HTTPS, preserving the original host.
    location / {
        return 301 https://$host$request_uri;
    }
}
```

### Why `https://$host$request_uri` and not `https://fahimimam.pro.bd$request_uri`

The HTTP server block lists **multiple** server names. If the redirect
hardcoded the canonical domain, every visitor would be funneled to
`pro.bd` regardless of which host they typed. The `$host` variable
preserves the original host so:

- `fahimimam.sytes.net/x` → `https://fahimimam.sytes.net/x`
- `fahimimam.pro.bd/x` → `https://fahimimam.pro.bd/x`

This is what lets the two domains share the same build without
"host-locking" behaviour.

### Why the ACME exemption

The Let's Encrypt HTTP-01 challenge lands at
`http://<domain>/.well-known/acme-challenge/<token>`. If the HTTP
block unconditionally redirected to HTTPS, the challenge would 301
and the cert would never renew. Exempting that path with its own
`location` (rooted at `/var/www/portfolio`) lets it serve a flat file
out of the Hugo webroot.

## HTTPS for the production domain

```nginx
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name fahimimam.pro.bd;

    ssl_certificate     /etc/letsencrypt/live/fahimimam.pro.bd/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/fahimimam.pro.bd/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    include /etc/nginx/snippets/lunch_tracker_proxy.conf;
    include /etc/nginx/snippets/hugo_routes.conf;
}
```

The `include` lines pull in the **shared** route table. The site
block itself only carries what's specific to this domain: the cert
paths, the `server_name`, and the listen ports.

## HTTPS for the mirror

```nginx
server {
    listen 443 ssl http2;
    server_name fahimimam.sytes.net;

    ssl_certificate     /etc/nginx/ssl/fahimimam.sytes.net.fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/fahimimam.sytes.net.key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    include /etc/nginx/snippets/lunch_tracker_proxy.conf;
    include /etc/nginx/snippets/hugo_routes.conf;
}
```

It is **deliberately** a separate server block. nginx needs one
`ssl_certificate` per server block, and the two domains use different
cert authorities.

## Things to remember

- **Don't let `certbot --nginx` rewrite this file.** It will reorder
  lines and add a 301 inside the 443 block, which breaks the
  route order. Renew with `certbot renew --webroot -w /var/www/portfolio`.
- **Don't drop a `.bak` in `sites-enabled/`.** The glob loads every
  file, and a duplicate `server { ... }` causes confusing 403s and
  405s. Store backups in `/etc/nginx/sites-enabled-backups/`.

## See also

- [Multi-domain mirror](multi-domain.md)
- [SSL](../ssl.md)
- [Reverse proxy](reverse-proxy.md)

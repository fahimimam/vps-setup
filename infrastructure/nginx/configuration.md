# Nginx — configuration tree

What's in `/etc/nginx/` on the VPS and what each file does.

## Top-level

```
/etc/nginx/
├── nginx.conf                  # main config (http { ... })
├── sites-enabled/
│   └── portfolio               # both domains live here as server blocks
├── snippets/
│   ├── lunch_tracker_proxy.conf
│   └── hugo_routes.conf
├── ssl/
│   ├── fahimimam.sytes.net.fullchain.pem
│   └── fahimimam.sytes.net.key
├── mime.types
├── modules-enabled/
└── conf.d/
```

## `/etc/nginx/nginx.conf` (http context)

Carries the **shared-secret gate** for the lunch tracker:

```nginx
map "$request_method:$http_x_client_secret" $lunch_block_reason {
    default "";
    "POST:<SECRET>" "";            # master key — never commit the real value
    ~^POST: "Forbidden: invalid client key";
}
```

The map is the **only** cheap way to encode a method+secret combo in
Nginx without writing nested `if` (which Nginx forbids inside
`location`). The downstream `location /api/lunch/` does a single
`if ($lunch_block_reason) { return 403 $lunch_block_reason; }` check.

The placeholder `<SECRET>` above must be replaced by the real value
on the VPS. The real value never lives in this repo.

> **Never `git add` the real secret.** The deployed `nginx.conf` on
> the VPS differs from the template in this repo only in that one line.

## `/etc/nginx/sites-enabled/portfolio`

Two server blocks in one file:

1. `:80` — redirect everything to HTTPS, but serve
   `/.well-known/acme-challenge/` host-agnostically out of
   `/var/www/portfolio`.
2. `:443 ssl http2` for `fahimimam.pro.bd` — uses the Let's Encrypt
   cert, includes the two shared snippets.
3. `:443 ssl http2` for `fahimimam.sytes.net` — uses the acme.sh cert,
   includes the same two snippets.

All three blocks share the same `server_name` set so any host that
points at the box gets a sensible response.

## `/etc/nginx/snippets/`

| Snippet                       | Purpose |
|-------------------------------|---------|
| `lunch_tracker_proxy.conf`    | `/api/lunch/*` proxy + `/healthz`, root, gzip, logging. |
| `hugo_routes.conf`            | Static-site route fallbacks (`try_files`), static-asset cache headers, security headers, custom 404. |

The pattern: **site-specific** stuff (cert path, listen ports,
`server_name`) lives in the site file; **shared** stuff (base
locations, security headers, gzip) lives in a snippet.

## How the includes are wired

```nginx
# /etc/nginx/nginx.conf
http {
    # ... map, gzip, ssl_protocols ...
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;   # ← picks up portfolio
}

# /etc/nginx/sites-enabled/portfolio
server {
    listen 80; ...         # ACME + redirect
}
server {
    listen 443 ssl http2;
    server_name fahimimam.pro.bd;
    # ssl_certificate ...

    include /etc/nginx/snippets/lunch_tracker_proxy.conf;
    include /etc/nginx/snippets/hugo_routes.conf;
}
```

## See also

- [Server blocks](server-blocks.md)
- [Reverse proxy](reverse-proxy.md)
- [Snippets](snippets/)

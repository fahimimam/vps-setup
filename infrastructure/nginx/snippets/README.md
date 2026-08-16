# Nginx — snippets

Reusable configuration blocks that get `include`d into multiple
server blocks.

## What is a snippet

A snippet is a partial config file (no `server { ... }` wrapper) that
holds **shared** directives. It is included like:

```nginx
server {
    listen 443 ssl http2;
    server_name fahimimam.pro.bd;
    # ... cert, ssl_protocols, etc. (site-specific) ...

    include /etc/nginx/snippets/lunch_tracker_proxy.conf;
    include /etc/nginx/snippets/hugo_routes.conf;
}
```

## Snippets in use

| Snippet                                          | Pulled in by                                  |
|--------------------------------------------------|-----------------------------------------------|
| [`lunch_tracker_proxy.conf`](lunch_tracker_proxy.conf.md) | every 443 server block                 |
| [`hugo_routes.conf`](hugo_routes.conf.md)        | every 443 server block                 |

## Conventions

- A snippet file **must not** contain `server { ... }` or `http { ... }`.
- Snippet directives are written in the same `location` / `add_header`
  style as if they were inline.
- A snippet pulled into two server blocks must produce the **same
  effective behaviour** in both.
- Snippets are loaded from `/etc/nginx/snippets/`. The folder exists
  by default on the distro Nginx package.

## Adding a new snippet

1. Create `/etc/nginx/snippets/<name>.conf` on the VPS.
2. `include` it from the site-specific file(s) that need it.
3. `sudo nginx -t && sudo systemctl reload nginx`.
4. Copy the file here for documentation.

## See also

- [Server blocks](../server-blocks.md)
- [Reverse proxy](../reverse-proxy.md)

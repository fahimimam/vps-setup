# `hugo_routes.conf`

The shared Hugo static-site route fallbacks, static-asset caching,
and security headers.

Source on the VPS: `/etc/nginx/snippets/hugo_routes.conf`.

## Full file (verbatim)

```nginx
# =============================================================================
# /etc/nginx/snippets/hugo_routes.conf
# =============================================================================
# Hugo static-site routing, shared between pro.bd and sytes.net. The `root`
# directive is set by the lunch_tracker_proxy.conf snippet so the paths here
# are relative to /var/www/portfolio.
# =============================================================================

# ---- Hugo (unchanged behavior) ----
location / {
    try_files $uri $uri.html $uri/ =404;
}
location = /about { try_files /about.html /about/index.html =404; }
location /about/ { try_files $uri $uri/index.html /about.html =404; }
location /blog   { try_files $uri $uri/ $uri/index.html /blog/index.html =404; }
location /blog/  { try_files $uri $uri/index.html =404; }
location /projects   { try_files $uri $uri/ $uri/index.html /projects/index.html =404; }
location /projects/  { try_files $uri $uri/index.html =404; }

# ---- Static assets / favicon / 404 (unchanged) ----
location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
    access_log off;
}
location = /favicon.ico { log_not_found off; access_log off; }

add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;

error_page 404 /404.html;
location = /404.html { internal; }
```

## Why the route fallbacks exist

Hugo emits each page as `index.html` inside a directory (e.g.
`/about/index.html`). The bare `try_files $uri $uri/ =404` would 404
on `/about` unless a trailing slash is sent. The exact-match
`location = /about` and prefix `location /about/` cover that case
explicitly.

The same pattern is repeated for `/blog` and `/projects` because those
are the most-trafficked directory sections of the portfolio.

## Static-asset cache

```nginx
location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
    access_log off;
}
```

- `expires 1y` + `Cache-Control: public, immutable` lets the browser
  skip revalidation entirely after first load.
- `access_log off` keeps the per-request noise out of the access log.

## Security headers

Three simple headers:

- `X-Frame-Options: SAMEORIGIN` — only embed this site in frames from
  this site.
- `X-Content-Type-Options: nosniff` — prevent MIME sniffing.
- `X-XSS-Protection: 1; mode=block` — legacy XSS filter, harmless.

> TODO: consider adding `Strict-Transport-Security` and a Content
> Security Policy. These are not currently set.

## Custom 404

```nginx
error_page 404 /404.html;
location = /404.html { internal; }
```

Hugo's `404.html` is served for any unmatched path. The `internal`
marker means the path is **only** reachable via Nginx's internal
redirect (i.e. a real 404), not via a public request to `/404.html`.

## See also

- [Server blocks](../server-blocks.md)

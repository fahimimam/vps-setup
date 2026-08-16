# `lunch_tracker_proxy.conf`

The shared `/api/lunch/*` proxy + `/healthz` + gzip + root.

Source on the VPS: `/etc/nginx/snippets/lunch_tracker_proxy.conf`.

## Full file (verbatim except `<SECRET>` markers)

```nginx
# =============================================================================
# /etc/nginx/snippets/lunch_tracker_proxy.conf
# =============================================================================
# Shared between the pro.bd and sytes.net server blocks. Provides:
#   - root / index for the static site
#   - logging
#   - gzip
#   - /api/lunch/ proxy with the POST-only X-Client-Secret gate
#   - /healthz proxy (public, for uptime checks)
# =============================================================================

root /var/www/portfolio;
index index.html index.htm;

access_log /var/log/nginx/portfolio-access.log;
error_log  /var/log/nginx/portfolio-error.log;

gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_types text/plain text/css text/xml text/javascript application/x-javascript \
           application/xml+rss application/json;

# ---- Lunch tracker API (Go service on 127.0.0.1:5000) ----
# GET /api/lunch/*   -> public (state, widget)
# POST /api/lunch/*  -> require X-Client-Secret (clockin, clockout, leave)
location /api/lunch/ {
    if ($lunch_block_reason) {
        return 403 $lunch_block_reason;
    }

    proxy_pass         http://127.0.0.1:5000;
    proxy_http_version 1.1;
    proxy_set_header   Host              $host;
    proxy_set_header   X-Real-IP         $remote_addr;
    proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Proto $scheme;
    proxy_read_timeout 15s;
}

location = /healthz {
    proxy_pass http://127.0.0.1:5000;
    access_log off;
}
```

## Variables this snippet depends on

- `$lunch_block_reason` — set by the `map` in `/etc/nginx/nginx.conf`
  (http context). Empty string means "allow". Non-empty means
  short-circuit with that 403 reason.

## Things to be aware of

- The shared secret for the POST gate is **not** in this snippet; it
  is in the `map` block in `nginx.conf`. Rotating the secret means
  editing three places at once: `nginx.conf`, the userscript, and
  the widget template.
- The proxy is **path-preserving**. The Go router is authoritative
  on `/api/lunch/clockin`, `/api/lunch/widget`, etc. Nginx does not
  rewrite the URI.

## See also

- [Reverse proxy](../reverse-proxy.md)
- [Decision 005 — POST secret gate](../../../decisions/005-post-secret-gate.md)

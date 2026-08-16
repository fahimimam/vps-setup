# Guide — Nginx reverse proxy

How to expose a backend service on the VPS at
`https://<your-domain>/<path>/` without opening a public port.

## What you get

- HTTPS endpoint for the public URL.
- Same TLS posture as the rest of the site (TLSv1.2/1.3, ciphers).
- Single source of truth for security headers.
- The backend service stays on `127.0.0.1`.

## Add a `location` block

Inside the 443 server block that owns the domain:

```nginx
location /api/<service>/ {
    proxy_pass         http://127.0.0.1:<port>;
    proxy_http_version 1.1;
    proxy_set_header   Host              $host;
    proxy_set_header   X-Real-IP         $remote_addr;
    proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Proto $scheme;
    proxy_read_timeout 15s;
}
```

Add a `/healthz` exact-match line if the service exposes one:

```nginx
location = /healthz {
    proxy_pass http://127.0.0.1:<port>;
    access_log off;
}
```

## Static-vs-proxy path precedence

Two paths through the same server block — static first, then proxy:

```nginx
server {
    listen 443 ssl http2;
    server_name <your-domain>;

    # ... cert directives ...

    # Static site (the existing Hugo root).
    root /var/www/portfolio;
    index index.html index.htm;

    # Proxy lives at a path prefix.
    location /api/<service>/ {
        proxy_pass http://127.0.0.1:<port>;
        # ... proxy headers ...
    }

    # Catch-all static fallback.
    location / {
        try_files $uri $uri.html $uri/ =404;
    }
}
```

Longest-prefix match wins, so `/api/<service>/` is matched before
`/`.

## Validate and reload

```bash
sudo nginx -t
sudo systemctl reload nginx
```

`nginx -t` parses the config and exits non-zero if anything is wrong.
**Always run it before reloading.** A bad config in `systemctl reload`
just keeps the old running config; a bad config edited in place at
`nginx -t` time tells you immediately.

## Sanity-check the proxy

```bash
# From the VPS, can we reach the backend over loopback?
ssh fahimimam@103.42.5.178 'curl -fsS http://127.0.0.1:<port>/healthz'

# From your dev machine, can we reach it through Nginx?
curl -fsS https://<your-domain>/api/<service>/<path>
```

## Common pitfalls

- **`proxy_pass` with a trailing path.** A trailing path
  (`proxy_pass http://127.0.0.1:5000/api;`) **rewrites** the URI —
  the upstream doesn't see `/api/<service>/...`. Drop the path if
  the upstream expects the full URI.
- **Missing `proxy_http_version 1.1`.** Without it the upstream
  connection is HTTP/1.0 and keepalives don't work.
- **`Host` header.** `proxy_set_header Host $host;` preserves the
  caller's host. The alternative (`$proxy_host`) sends the upstream
  hostname. For CORS / redirect logic, the original is almost always
  what you want.
- **`.bak` files in `sites-enabled/`.** The glob loads every file,
  including stale backups. Use `sites-enabled-backups/`.

## See also

- [Nginx reverse proxy reference](../infrastructure/nginx/reverse-proxy.md)
- [Nginx configuration tree](../infrastructure/nginx/configuration.md)
- [Troubleshooting: 502](../troubleshooting/nginx/502-bad-gateway.md)
# Nginx — reverse proxy

How Nginx forwards `/api/lunch/*` to the Go backend on
`127.0.0.1:5000`.

## The location block

```nginx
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
```

## What each directive does

| Directive                | Purpose |
|--------------------------|---------|
| `if ($lunch_block_reason) { return 403 $lunch_block_reason; }` | Block unauthenticated POSTs **before** hitting the Go service. The variable is set by the `map` in `nginx.conf`. |
| `proxy_pass http://127.0.0.1:5000;` | Forward to the loopback backend. **No trailing path** — Nginx forwards the full original URI including `/api/lunch/...`. |
| `proxy_http_version 1.1;` | Required for keepalives to the upstream. |
| `proxy_set_header Host $host;` | Preserve the original host so the backend's CORS / redirect logic sees the right origin. |
| `proxy_set_header X-Real-IP $remote_addr;` | The actual client IP in the backend's logs. |
| `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;` | Standard chain. |
| `proxy_set_header X-Forwarded-Proto $scheme;` | Original scheme (http/https). |
| `proxy_read_timeout 15s;` | Cap how long the backend can take. Beyond this Nginx returns 504. |

## Health probe

```nginx
location = /healthz {
    proxy_pass http://127.0.0.1:5000;
    access_log off;
}
```

- `= /healthz` is an **exact** match, so it does not shadow anything
  else.
- `access_log off` keeps uptime-monitor polls out of the access log.

## Why the single `if` is safe

The "if is evil" rule is about `if` inside `location` for content
rewrites. It is **safe** for `return` statements that short-circuit
the request. The pattern here is the canonical one for nginx
method+header gating.

## Generic template for a new reverse-proxied service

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

Add a matching `/healthz` location if the service exposes one.

## See also

- [Why nginx in front](../decisions/001-nginx-as-reverse-proxy.md)
- [Why backend on localhost](../decisions/002-application-localhost-binding.md)
- [Nginx troubleshooting — 502](../../troubleshooting/nginx/502-bad-gateway.md)

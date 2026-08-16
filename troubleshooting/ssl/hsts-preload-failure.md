# HSTS preload failure

## Symptom

[hstspreload.org](https://hstspreload.org) refuses to add a domain.

## Cause

The site must serve:

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
```

- on the **HTTPS** response,
- for **every** HTTPS response (including redirects and 404s),
- with `preload` only if you actually want the domain in the
  browser-baked list.

## Status on this VPS

> TODO: the `Strict-Transport-Security` header is **not** currently
> set in any server block or snippet. Adding it is a clean follow-up
> before requesting preload.

## See also

- [SSL reference](../../infrastructure/ssl.md)
- [Server blocks](../../infrastructure/nginx/server-blocks.md)
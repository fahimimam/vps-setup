# Nginx — multi-domain mirror

Both `fahimimam.pro.bd` and `fahimimam.sytes.net` serve the **same
Hugo build** and the **same Lunch Tracker API**. The differences are
only the certificate path and the `server_name`.

## Request flow

```mermaid
flowchart LR
    A[Visitor on pro.bd] --> B[Nginx :443]
    C[Visitor on sytes.net] --> B
    B -->|server_name match| D{Hugo at /var/www/portfolio}
    B -->|location /api/lunch/| E[Go :5000]
    B -->|location = /healthz| E
    D --> F[Same /var/www/portfolio<br/>files for both domains]
```

## Why two domains at all

- `fahimimam.pro.bd` is the canonical "production" name — the
  `baseURL` in Hugo's `hugo.toml`.
- `fahimimam.sytes.net` is a free **mirror** that exists primarily so
  the Lunch Tracker API can sit on a different hostname (CORS
  smoothness, a second identity for the Pathao HRMS userscript).

The two domains share the same build because Hugo's `baseURL` is the
only thing that would otherwise lock internal links to one domain.
The Hugo project side-cars host-relative URL overrides on four
PaperMod partials (`header`, `head`, `footer`, `breadcrumbs`) so
in-page navigation stays on the host the visitor arrived on.

## Anchor: the cert divergence

The two domains use different cert authorities:

| Domain                  | Cert authority | Why |
|-------------------------|----------------|-----|
| `fahimimam.pro.bd`      | Let's Encrypt  | Easy automation, free. |
| `fahimimam.sytes.net`   | acme.sh / ZeroSSL | Outreach / Let's Encrypt rejection on a free subdomain. |

The fact that **two different CAs** work side-by-side is why each
domain needs its own server block — one `ssl_certificate` per block.

## Adding a third domain

1. Get a cert (LE via webroot, or acme.sh).
2. Add a third `server { listen 443 ssl http2; server_name ...; }` to
   `/etc/nginx/sites-enabled/portfolio` (or a new file).
3. `include` the same two snippets.
4. `sudo nginx -t && sudo systemctl reload nginx`.
5. Document the new domain in `infrastructure/dns.md` and
   `infrastructure/ssl.md`.

> No new nginx configuration is needed for the static site to start
> serving the new domain — the same `/var/www/portfolio` root is used
> in every block.

## See also

- [Server blocks](server-blocks.md)
- [SSL](../ssl.md)
- [DNS](../dns.md)
- [Decision 004 — Multi-domain mirror](../../decisions/004-multi-domain-mirror.md)

# ADR 004 — Multi-domain mirror

## Status

Accepted. `fahimimam.pro.bd` and `fahimimam.sytes.net` serve the
same build.

## Context

A single Hugo build has to be reachable on two domains:

- `fahimimam.pro.bd` — the production, "canonical" name.
- `fahimimam.sytes.net` — a free mirror, also used as the origin
  for the Lunch Tracker API.

Hugo's `baseURL` is the production domain. If left as-is, every
in-page link becomes absolute and locks visitors to that domain.

## Decision

- Serve the same `./public/` from both domains. Nginx distinguishes
  them by `server_name` and serves the same webroot.
- On the Hugo side, override four PaperMod partials (`header`,
  `head`, `footer`, `breadcrumbs`) to use host-relative URLs instead
  of `absURL`. Visitors stay on whichever host they arrived on.
- On the Nginx side, keep the HTTP→HTTPS redirect host-agnostic
  (`https://$host$request_uri` rather than
  `https://fahimimam.pro.bd$request_uri`).

### What stays absolute (intentionally)

- `<link rel="canonical">` — search-engine dedupe.
- RSS / JSON feed links — feed readers require absolute URLs.
- OpenGraph / Twitter card tags — OG spec requires absolute URLs.
- JSON-LD `url` and `@id` — schema.org requires absolute URLs.

## Consequences

### Positive

- Single build, no duplication.
- Either domain can be retired without changes to the build.
- Search engines see one canonical host.

### Negative

- The PaperMod partial overrides must be kept in sync with future
  upstream PaperMod changes.
- Without the override, every visitor bounces to `pro.bd`.

## Alternatives

### Two separate webroots

Build twice, rsync twice. **Rejected:** doubles the deploy work
without any benefit.

### Redirect all to one domain

Pure ergonomic plus. **Rejected:** the sytes.net origin is useful
for the Lunch Tracker userscript (a different TLS identity, no
collision with the portfolio's `baseURL`).

## See also

- [Multi-domain mirror](../infrastructure/nginx/multi-domain.md)
- [DNS](../infrastructure/dns.md)
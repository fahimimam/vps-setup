# ADR 005 — POST secret gate at the Nginx edge

## Status

**Superseded by [ADR 006](006-lunch-tracker-token-auth.md) on 2026-12-03.** The gate
was removed from nginx; the Lunch Tracker now authenticates per-device
tokens itself. The secret below no longer protects anything.

(Originally: Accepted. The `/api/lunch/*` POST endpoints were gated by
`X-Client-Secret` at the Nginx level.)

## Context

The Lunch Tracker API has two surfaces:

- **Public reads** — `GET /api/lunch/state`, `GET /api/lunch/widget`.
  Anyone can read.
- **Privileged writes** — `POST /api/lunch/clockin`,
  `POST /api/lunch/clockout`, `POST /api/lunch/leave`. The HRMS
  userscript is the only legitimate caller.

The risk: anyone who clones the userscript and runs it against the
same HRMS origin can mount the same `clockin` request to the same
backend. The cookie-based CORS layer is real, but it isn't a
defence — it's a transport rule.

## Decision

Gate the `POST /api/lunch/*` endpoints at the Nginx edge with a
shared secret in the `X-Client-Secret` header. The gate is
implemented as a `map` in the `http {}` context of `/etc/nginx/nginx.conf`
plus a single `if` in the `location`:

```nginx
map "$request_method:$http_x_client_secret" $lunch_block_reason {
    default "";
    "POST:<SECRET>" "";
    ~^POST: "Forbidden: invalid client key";
}
```

```nginx
location /api/lunch/ {
    if ($lunch_block_reason) { return 403 $lunch_block_reason; }
    proxy_pass http://127.0.0.1:5000;
    # ... proxy headers ...
}
```

The string-encoded `METHOD:SECRET` key is the only way to encode
that decision in a single `map` entry without nested `if` (which
nginx forbids inside `location`).

## Consequences

### Positive

- Unauthenticated POSTs are rejected at the edge. The Go backend
  never sees them.
- The shared secret is rotated in three places (the map, the
  userscript, the widget template).
- The `default ""` map entry means GETs are unaffected.

### Negative

- Three places to keep in sync when the secret rotates.
- The secret is in the userscript, which any user can read. This
  is **not** a defence against a determined attacker who already
  has access to the Tampermonkey script — it is a defence against
  the casual case (someone copying the script and pointing it at
  the production backend).
- The map's real secret value is sensitive. It must not be
  committed to this repo.

## Alternatives

### Same-origin only

The userscript only runs on `*.pathao.com` / `*.pathaohr.live`. CORS
already blocks cross-origin reads. **Insufficient for POSTs** —
cross-origin POSTs are pre-flighted but the preflight is a
participating request in itself.

### Per-user bearer token

A per-user bearer token gives much stronger guarantees. **Rejected
for now** because it's overkill for a single-user backend, and the
bearer would need to be persistable in the Tampermonkey script
anyway.

### IP allow-list

The HRMS server is in a managed datacentre. **Rejected** because
the IP may change and the tanle of allowed IPs would be brittle.

## See also

- [Networking](../infrastructure/networking.md)
- [Reverse proxy](../infrastructure/nginx/reverse-proxy.md)
- See the troubleshooting entry on rotating the X-Client-Secret
  when it is added under `troubleshooting/nginx/`.
- See also [non-interactive deploy](../guides/non-interactive-deploy.md)
  for the principle of least-privilege sudoers rules applied to
  secrets the same way.
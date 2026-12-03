# ADR 006 — Lunch Tracker: per-device tokens in the app replace the Nginx secret gate

## Status

Accepted, 2026-12-03. Supersedes [ADR 005](005-post-secret-gate.md).

## Context

ADR 005 protected the Lunch Tracker's write endpoints with one shared `X-Client-Secret`, checked by an Nginx `map` + `if`. Over time that secret:

- was embedded in the **public** widget HTML (`GET /api/lunch/widget`), so anyone who opened the page could read it;
- was committed to git history in three client files;
- could only be rotated by editing nginx and every client at the same time.

The rebuilt Lunch Tracker (repo `lunch-tracker`, version `a35822c`) is extension-first. The Chrome extension works offline and the server is an optional sync target for the owner's phone. That needs real per-device identity anyway.

## Decision

Authentication moves **into the Go service**:

- `lunch-tracker pair` (on the VPS: `sudo lunch-tracker-ctl pair`) prints a one-time 6-character code (10 min TTL, single use, burned after 5 wrong guesses).
- A device trades it at `POST /api/lunch/v1/pair` for a random 32-byte bearer token. The server stores only SHA-256 hashes (`/var/lib/lunch-tracker/auth.json`, 0600).
- Every `/api/lunch/v1/*` route except `pair` requires `Authorization: Bearer`. Devices can be listed and revoked (`devices`, `revoke <id>`), or revoke themselves.
- The legacy unauthenticated routes (`/api/lunch/{clockin,clockout,leave,state}`) are deleted from the code.

The Nginx `map` in `/etc/nginx/nginx.conf` and the `if` in `/etc/nginx/snippets/lunch_tracker_proxy.conf` were **removed** in the same sitting (backups: `*.bak.2026-12-03`). Nginx is a plain proxy again.

## Consequences

### Positive

- No shared secret anywhere: in nginx, in client code or in HTML.
- Per-device revocation. A copied client can't write without its own token.
- Nginx config is simpler; nothing app-specific lives in `nginx.conf`'s `http {}` any more.

### Negative

- Each device must be paired once (laptop extension, phone page).
- The old userscript and old LunchLine extension stopped syncing at the cutover (expected; retired).

## Alternatives

### Rotate the shared secret and keep the gate

**Rejected** because it would still be shipped to every client (one of which is a public page), with no per-device revocation.

### Basic auth at Nginx

**Rejected** because browsers' extension service workers and the installable phone page handle it poorly, and it would still be one shared credential.

## See also

- [deployments/lunch-tracker.md](../deployments/lunch-tracker.md): the current deployment.
- The `lunch-tracker` repo: `docs/SELF_HOSTING.md`, `deploy/`.

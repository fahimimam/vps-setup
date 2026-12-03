# Deployment — Lunch Tracker (Go service behind Nginx)

Optional sync server for the Lunch Tracker Chrome extension. It serves the owner's phone page, the API the extension syncs with, and a public guide page with the extension download. Fronted by the portfolio site's nginx at `https://fahimimam.sytes.net/api/lunch/` (and the same path on `fahimimam.pro.bd`).

Rebuilt and cut over on **2026-12-03** (version `a35822c`). See [ADR 006](../decisions/006-lunch-tracker-token-auth.md).

## Project

| Field    | Value |
|----------|-------|
| Repo     | `github.com/fahimimam/lunch-tracker` (deploy kit in `deploy/`) |
| Runtime  | Go, standard library only |
| Binary   | `/opt/lunch-tracker/bin/lunch-tracker` |
| User     | `lunch-tracker` (system, no login) |
| Data     | `/var/lib/lunch-tracker/` → `data.json` (current workweek), `auth.json` (device token hashes, 0600) |
| Settings | `/etc/lunch-tracker/env` (optional overrides) + drop-in `/etc/systemd/system/lunch-tracker.service.d/override.conf` (`LUNCH_TZ=Asia/Dhaka`, `LUNCH_ADDR=127.0.0.1:5000`) |
| Unit     | `/etc/systemd/system/lunch-tracker.service` (from `deploy/lunch-tracker.service`: strict sandbox, `MemoryMax=64M`) |
| Bind     | `127.0.0.1:5000` |
| Helper   | `sudo lunch-tracker-ctl pair \| devices \| revoke <id>`: runs the CLI as the service user |

## Nginx

Site `portfolio` includes `/etc/nginx/snippets/lunch_tracker_proxy.conf`. That snippet has `location ^~ /api/lunch/ { proxy_pass http://127.0.0.1:5000; ... }`. The `^~` is required: `hugo_routes.conf` has a `location ~* \.(css|js|png|...)$` regex that otherwise wins and 404s the app's assets (fixed 2026-12-03; backup `lunch_tracker_proxy.conf.bak.2026-12-03-before-caret`) and `location = /healthz`. It's a plain proxy: **no secret gate since 2026-12-03** (auth is per-device tokens in the app).

Public surface under `/api/lunch/`:
- `/` the guide page;
- `/widget` the phone page;
- `/download/*.zip` the extension;
- `/v1/pair` (public, one-time codes);
- `/v1/*` (bearer token);
- `/healthz`.

## Deploy

From the laptop, in the repo, with committed code only:

```bash
LUNCH_HOST=vps-claude deploy/deploy.sh
```

This runs vet and the tests, cross-compiles linux/amd64, rsyncs to `/opt/lunch-tracker/bin/lunch-tracker.new`, swaps it in, restarts, and polls `/healthz`. If the working tree is dirty, deploy from a clean `git worktree` of the commit.

## Verification

```bash
curl -s https://fahimimam.sytes.net/healthz                                                    # version
curl -s -o /dev/null -w '%{http_code}\n' https://fahimimam.sytes.net/api/lunch/v1/state         # 401
curl -s -o /dev/null -w '%{http_code}\n' https://fahimimam.sytes.net/api/lunch/                 # 200 guide
ssh vps-claude 'sudo lunch-tracker-ctl devices'
```

## Rollback

- **Bad release:** redeploy the previous commit with `deploy.sh`.
- **Back to the pre-2026-12-03 install:** the old binary `/usr/local/bin/lunch-tracker` and old data `/var/lib/lunch` are still on disk (until cleanup).
  1. Restore `/etc/systemd/system/lunch-tracker.service.bak.2026-12-03`.
  2. Run `daemon-reload` and `restart`.
  3. Restore `nginx.conf.bak.2026-12-03` and `snippets/lunch_tracker_proxy.conf.bak.2026-12-03`.
  4. Run `nginx -t` and reload.

## Pending cleanup (after a few good days)

- `sudo rm /usr/local/bin/lunch-tracker`
- Archive `/var/lib/lunch` (holds `data.json` and `data.json.bak.2026-12-03`), then remove it.
- `sudo userdel lunch`

## See also

- [ADR 006](../decisions/006-lunch-tracker-token-auth.md) (supersedes [ADR 005](../decisions/005-post-secret-gate.md))
- Repo docs: `docs/SELF_HOSTING.md`

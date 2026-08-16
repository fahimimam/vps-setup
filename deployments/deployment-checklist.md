# Deployment checklist (generic)

Run through this for every deploy, whether it's the Portfolio or
Lunch Tracker.

## Pre-deploy

- [ ] `git status` is clean on the relevant repo.
- [ ] Tests pass: `go test ./...` (Go) or `hugo --minify` (Hugo).
- [ ] Build size sanity check: `ls -lh lunch-tracker.linux` or
      `du -sh public/`.

## Deploy

- [ ] `./deploy.sh` (or the equivalent manual sequence).
- [ ] The deploy script exited 0.

## Post-deploy verification

- [ ] `/healthz` returns 200 OK through HTTPS.
- [ ] The known-good API path returns the expected JSON.
- [ ] No new error patterns in `journalctl -u <service>` or
      `tail -f /var/log/nginx/<site>-error.log`.

## Smoke tests

- [ ] Click through the static site (or curl `/`, `/about/`,
      `/projects/`, etc.).
- [ ] POST a clock-in via the widget or userscript, verify it
      persists.
- [ ] Open the widget page; confirm it shows the live state.

## If anything looks wrong

- [ ] `sudo systemctl status <service>` — is it running?
- [ ] `ss -lntp | grep ':5000'` — is it listening on loopback?
- [ ] `sudo nginx -t` — is the config valid?
- [ ] `sudo tail -50 /var/log/nginx/<site>-error.log` — any 502s?

## See also

- [`deployments/portfolio.md`](portfolio.md)
- [`deployments/lunch-tracker.md`](lunch-tracker.md)
- [Troubleshooting: Nginx 502](../troubleshooting/nginx/502-bad-gateway.md)
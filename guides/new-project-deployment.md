# Guide — adding a new project

Step-by-step checklist for adding a third project to the VPS.

## Decide the shape

| Question | If yes | If no |
|----------|--------|-------|
| Service state (DB, queue, etc.) | Need a backend → Go service, deploy.sh + systemd | Static → Hugo, rsync only |
| Where does it live? | New systemd unit + second `location` block | Reuse the existing webroot |

For the canonical "Go service behind Nginx" case, follow
[deploy-go-app.md](deploy-go-app.md). For static, follow
[deploy-hugo-site.md](deploy-hugo-site.md).

## Always-do-these items

These are the same for every project:

1. **DNS** — point the hostname at `103.42.5.178` (TODO: confirm).
2. **Acme cert** — Let's Encrypt or acme.sh, depending on the domain.
3. **Nginx server block** — add a new `server { ... }` or extend an
   existing one. `include` the shared snippets
   (`lunch_tracker_proxy.conf`, `hugo_routes.conf`) if appropriate.
4. **Deploy script** — `./deploy.sh` with the non-interactive sudo
   rule installed.
5. **Documentation** — copy `templates/deployment.md` into
   `deployments/<project>.md` and fill it in.
6. **Troubleshooting entry** — if anything new broke, add an incident
   and a troubleshooting row.

## Things to keep in mind

- **Same webroot.** If the new project is a static site, **reuse the
  Hugo webroot** rather than creating a new one. Nginx routes by
  `server_name`, not by filesystem path.
- **One systemd unit per service.** A Go service that exposes multiple
  ports via a single binary is still one service.
- **One certificate per domain.** Don't try to share a cert across
  unrelated domains — issuance will fail.
- **NOPASSWD scope is one unit.** The `/etc/sudoers.d/<name>-deploy`
  rule must list exactly the commands your deploy script runs.
  Wildcards are tempting but break the rule of least privilege.

## After the deploy

Run the [deployment checklist](../deployments/deployment-checklist.md)
and capture any new findings in the troubleshooting index.

## See also

- [Deploy a Go app](deploy-go-app.md)
- [Deploy a Hugo site](deploy-hugo-site.md)
- [Nginx reverse proxy](nginx-reverse-proxy.md)
- [SSL setup](ssl-setup.md)
- [Non-interactive deploy](non-interactive-deploy.md)
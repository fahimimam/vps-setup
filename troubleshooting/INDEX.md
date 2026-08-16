# Troubleshooting — index

> "I remember having this problem before."

If you don't remember the exact symptom, the easiest way to use this
index is to grep. Otherwise, scan the table.

## Nginx

| Symptom | Doc |
|---------|-----|
| `502 Bad Gateway` from Nginx | [nginx/502-bad-gateway.md](nginx/502-bad-gateway.md) |
| `nginx -t` says config invalid | [nginx/config-validation.md](nginx/config-validation.md) |
| Wrong site served for a host | [nginx/server-block-routing.md](nginx/server-block-routing.md) |
| Static 404 on a path that exists | [nginx/try-files-fallbacks.md](nginx/try-files-fallbacks.md) |
| `certbot --nginx` mangled the config | [nginx/certbot-rewrote-server-block.md](nginx/certbot-rewrote-server-block.md) |

## SSL

| Symptom | Doc |
|---------|-----|
| `ERR_CERT_AUTHORITY_INVALID` in browser | [ssl/certificate-debugging.md](ssl/certificate-debugging.md) |
| Cert renewal failed | [ssl/renewal-failed.md](ssl/renewal-failed.md) |
| HSTS preload fails | [ssl/hsts-preload-failure.md](ssl/hsts-preload-failure.md) |

## Networking

| Symptom | Doc |
|---------|-----|
| Port already in use | [networking/port-debugging.md](networking/port-debugging.md) |
| Service unreachable publicly | [networking/connectivity.md](networking/connectivity.md) |
| DNS not resolving | [networking/dns.md](networking/dns.md) |

## Deployment

| Symptom | Doc |
|---------|-----|
| `./deploy.sh` hangs at "sudo" | [deployment/sudo-prompt-on-deploy.md](deployment/sudo-prompt-on-deploy.md) |
| Healthz fails after deploy | [deployment/healthz-fails-after-deploy.md](deployment/healthz-fails-after-deploy.md) |
| Binary not a Linux ELF | [deployment/wrong-platform-binary.md](deployment/wrong-platform-binary.md) |

## systemd

| Symptom | Doc |
|---------|-----|
| Service won't start | [systemd/service-not-running.md](systemd/service-not-running.md) |
| Service keeps restarting | [systemd/service-restart-loop.md](systemd/service-restart-loop.md) |

## Adding a new entry

If you solve a problem that's not in this index:

1. Write an incident under `incidents/` using `templates/incident.md`.
2. Add a row to the right category table here.
3. (Optional) Promote recurring patterns into a generic
   troubleshooting doc under `troubleshooting/<category>/<slug>.md`.
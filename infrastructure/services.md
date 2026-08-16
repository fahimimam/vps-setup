# Services (systemd)

Long-running processes on the VPS are managed by `systemd`.

## Currently running

| Unit                       | Type             | Path                                | Started by       | Port  |
|----------------------------|------------------|-------------------------------------|------------------|-------|
| `nginx.service`            | nginx            | `/usr/sbin/nginx`                   | distro package   | :80, :443 |
| `lunch-tracker.service`    | Go binary        | `/usr/local/bin/lunch-tracker`      | custom unit      | 127.0.0.1:5000 |
| `certbot.timer`            | systemd timer    | renew webroot hooks                 | distro / install | n/a |
| `acme.sh` cron             | cron             | renewal script                      | installed by acme.sh | n/a |

> TODO: list the exact certbot + acme.sh timers/cron lines.

## Anatomy of `lunch-tracker.service`

The unit file lives at:

- `/etc/systemd/system/lunch-tracker.service` (custom)

> TODO: capture the exact unit file contents — at minimum
> `[Service] ExecStart`, `Restart=`, `EnvironmentFile=`, `User=`.

What is known today:

- **ExecStart**: `/usr/local/bin/lunch-tracker` (Go binary).
- **Environment**: `LUNCH_ADDR` (overrides the `127.0.0.1:5000`
  default) and the path to the JSON store.
- **Logs**: `journalctl -u lunch-tracker.service`.
- **Restart policy**: `restart=...` on failure (TODO: capture the
  actual policy).

## Why systemd (and not Docker / nohup / tmux)

- **Boot-time start**, automatic restart on crash, integrated logging
  (`journalctl`), and standard commands (`systemctl restart <unit>`).
- **No orchestration tax** — for one binary that reads a flat JSON
  file, a `systemd` unit is simpler than Docker.
- **Non-interactive deploys** — `sudo systemctl restart <unit>` is a
  command that's easy to grant NOPASSWD via `/etc/sudoers.d/`, which
  is what enables `./deploy.sh` to run unattended.

See [decisions/003 — Process management: systemd](../decisions/003-process-management-systemd.md).

## Common commands

```bash
# Status + last few lines of journal.
sudo systemctl status lunch-tracker.service --no-pager
sudo journalctl -u lunch-tracker.service -n 100 --no-pager

# Restart + verify.
sudo systemctl restart lunch-tracker.service
curl -fsS https://fahimimam.sytes.net/healthz
```

## Adding a new long-running service

1. Place the binary in `/usr/local/bin/<name>` (0755, owned by root).
2. Drop a unit file in `/etc/systemd/system/<name>.service`.
3. `sudo systemctl daemon-reload && sudo systemctl enable --now <name>.service`.
4. Add the NOPASSWD sudoers rule so the deploy script can restart it
   non-interactively.
5. Add an Nginx `location` block that proxies to its loopback port.
6. Add a deployment doc under `deployments/` and a row to this file.

## See also

- [Non-interactive deploy guide](../guides/non-interactive-deploy.md)
- [Nginx reverse proxy](nginx/reverse-proxy.md)
- [Troubleshooting: systemd](../../troubleshooting/systemd/service-not-running.md)

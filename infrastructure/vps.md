# VPS — the box

The single virtual server that hosts all personal projects.

## What is known (verified from project repos)

| Item            | Value                                |
|-----------------|--------------------------------------|
| SSH user        | `fahimimam`                          |
| Public IPv4     | `103.42.5.178`                       |
| Public domain 1 | `fahimimam.pro.bd` (production)      |
| Public domain 2 | `fahimimam.sytes.net` (mirror)       |

> TODO: verify the OS distribution and version (`lsb_release -a`).

> TODO: verify the VPS provider and plan tier.

> TODO: verify whether a non-root user is in the `sudo` group, and
> whether `PasswordAuthentication` is disabled.

## What runs on it

- **Nginx** — public entry point on `:80` / `:443`, reverse-proxies
  to backend services.
- **lunch-tracker** — Go service on `127.0.0.1:5000`, managed by
  `systemd` as `lunch-tracker.service`.
- **Hugo** static output (Portfolio) served directly by Nginx from
  `/var/www/portfolio/`.
- **Let's Encrypt** renewal timer — touches Nginx webroot, not the
  Nginx config.

> TODO: capture the exact output of `systemctl list-unit-files --type=service
> --state=enabled` so future deploys know what else is on the box.

## SSH access

```bash
ssh fahimimam@103.42.5.178
```

Each project's deploy script uses non-interactive SSH commands (no
`-t`) so it works inside `cron` and CI later if needed.

## Convention for new projects

All projects share one assumption: **the box already has an SSH user
with `sudo` rights**, and the user can `scp` to the box without
password prompts (key-based auth).

Adding a new project to the VPS does **not** add a new SSH user — it
adds either:

- a new Nginx `server` block, and/or
- a new systemd unit (if it has a long-running process).

---

## See also

- [Networking / ports](networking.md)
- [SSL](ssl.md)
- [Services (systemd)](services.md)
- [Nginx overview](nginx/overview.md)
- [From-scratch rebuild guide](../guides/from-scratch.md)

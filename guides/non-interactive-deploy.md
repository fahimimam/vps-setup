# Guide — non-interactive deploys

How `./deploy.sh` manages to SSH in and `sudo systemctl restart` a
service without a TTY or a password prompt. Behind it: a single
`/etc/sudoers.d/<name>-deploy` file that lists the **exact** commands
deploy needs to run with NOPASSWD.

## Why this is needed

Just running `sudo systemctl restart app.service` over
`ssh user@host "..."` fails because:

- `sudo` wants a password for **any** user that isn't explicitly
  allow-listed.
- `sudo` reads the password from a TTY, and `ssh ... "..."` is
  non-interactive. Without `-t`, you can't even redirect a password.

The correct fix is to whitelist the **specific commands** the deploy
script runs, not to give `sudo` blanket no-password access.

## The rule template

```text
# /etc/sudoers.d/<service>-deploy
<user> ALL=(root) NOPASSWD: \
    /usr/bin/install -m 0755 /tmp/<service>.linux.new /usr/local/bin/<service>, \
    /bin/systemctl restart <service>.service, \
    /bin/systemctl status <service>.service, \
    /bin/rm -f /tmp/<service>.linux.new
```

Replace `<user>` with the SSH user (e.g. `fahimimam`) and `<service>`
with the actual service name.

## One-time install

```bash
# As the user (so the first install uses sudo for the visudo check).
sudo install -m 0440 -o root -g root <rule-file> /etc/sudoers.d/<service>-deploy
sudo visudo -c -f /etc/sudoers.d/<service>-deploy
# Smoke test — should run without a password.
sudo -n systemctl status <service>.service --no-pager | head -n 5
```

> The file mode **must** be `0440` and the owner **must** be
> `root:root`. If either is wrong, sudo ignores the file.

## The `vps-setup.sh` script

The lunch-tracker repo ships a `vps-setup.sh` that automates the
install + validation. It also runs a smoke test as the unprivileged
user to confirm the rule actually grants the access it claims.

```bash
ssh fahimimam@103.42.5.178
sudo bash vps-setup.sh
```

It is safe to re-run — it overwrites the file in place and re-validates.

## Rotating the rule

If you add a new step to `deploy.sh` (e.g. `nginx -t`), append it to
the rule file and re-run `visudo -c -f`. Don't blanket-add wildcards.

## Why not `NOPASSWD: ALL`?

For a single-developer box it's tempting. The reasons not to:

- **Least privilege.** A typo in `deploy.sh` that runs `sudo rm -rf /`
  now requires a password.
- **Auditability.** Every sudo invocation outside the allow-list is
  visible in `journalctl`.
- **Defense in depth.** A compromised deploy script can't pivot to
  uninstalling a service.

## See also

- [Decision 003 — systemd](../decisions/003-process-management-systemd.md)
- [Active issue: deploy.sh password prompt](../incidents/2026-08-16-deploy-sh-sudo-prompt.md)
# `sudo` prompt on deploy

Symptom: `deploy.sh` halts with:

```text
sudo: a terminal is required to read the password; either use the -S option
to read from standard input or configure an askpass helper
```

## Cause

The deploy script calls `sudo` over a non-interactive `ssh`. By
default, `sudo` requires a password for **any** command, and it
reads that password from a TTY. The `ssh "..."` block has no TTY.

## Fix

Install the `/etc/sudoers.d/<service>-deploy` rule that allows
`fahimimam` to run the exact commands the deploy script needs,
without a password. See
[non-interactive-deploy.md](../../guides/non-interactive-deploy.md).

For the lunch-tracker specifically:

```bash
ssh fahimimam@103.42.5.178
sudo bash ~/go/src/github.com/fahimimam/lunch-tracker/vps-setup.sh
```

## See also

- [Active incident: 2026-08-16 deploy.sh sudo prompt](../../incidents/2026-08-16-deploy-sh-sudo-prompt.md)
- [Non-interactive deploy guide](../../guides/non-interactive-deploy.md)
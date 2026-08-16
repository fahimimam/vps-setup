# Incident: `deploy.sh` halts on `sudo` prompt

## Date

2026-08-16

## Project

Lunch Tracker

## Symptoms

`./deploy.sh` uploads the cross-compiled binary successfully, then
fails on the remote block with:

```text
sudo: a terminal is required to read the password; either use the -S
      option to read from standard input or configure an askpass helper
sudo: a password is required
```

The deploy script exits with the remote `sudo` returning non-zero;
the `set -e` propagates it as a script failure.

## Expected behavior

The deploy script should:

1. `scp` the new binary to `/tmp/lunch-tracker.linux.new`.
2. SSH in and run the install + restart + status block.
3. `curl` the `/healthz` endpoint and print success.

It should run **without** a TTY and **without** a password prompt.

## Actual behavior

The `scp` step succeeds. The SSH step succeeds enough to start
running `sudo install ...` — which then hangs on the TTY-required
error. The deploy script exits non-zero, leaving the new binary in
`/tmp/lunch-tracker.linux.new` and the systemd service
**unchanged** (old binary still running).

## Investigation

- **Was the issue the deploy script?** No. The script's structure
  is correct.
- **Was Nginx configured correctly?** Yes — `/api/lunch/*` proxies
  200/403 as expected after the smoke test below.
- **Was the binary cross-compiled correctly?** Yes — `file
  lunch-tracker.linux` showed `ELF 64-bit LSB executable, x86-64`.
- **Could the previous binary be replaced manually?** Yes — `sudo
  install` worked interactively when SSH'd in with a TTY.
- **Did the sudoers rule exist?** **No.** The `/etc/sudoers.d/lunch-tracker-deploy`
  rule installed by `vps-setup.sh` was never applied. The settings
  in the shipped `vps-setup.sh` list the exact commands the deploy
  script needs, but the script was never run on the VPS.

## Root cause

The `/etc/sudoers.d/lunch-tracker-deploy` rule granting `fahimimam`
NOPASSWD for the exact commands `deploy.sh` runs was **never
installed on the VPS**. Without it, the first `sudo` inside the
remote block fails because sudo requires a password and there's no
TTY to read it from.

Working as designed — the recipe (the `vps-setup.sh` script) ships
with the repo, but it has to be run once on the VPS.

## Solution

```bash
ssh fahimimam@103.42.5.178
sudo bash ~/go/src/github.com/fahimimam/lunch-tracker/vps-setup.sh
```

The script writes `/etc/sudoers.d/lunch-tracker-deploy` with mode
`0440`, owner `root:root`, then `visudo -c -f <rule>` validates the
syntax. If validation fails, the file is removed.

After the install, re-run `./deploy.sh` from the dev machine.

## Commands

```bash
# Verify the rule is in place.
ssh fahimimam@103.42.5.178 'sudo -n systemctl status lunch-tracker.service --no-pager | head -n 5'

# Should print the service status without a password prompt.
```

## Verification

```bash
./deploy.sh
# ... should print "✅ Deployment complete!" ...
curl -fsS https://fahimimam.sytes.net/healthz | jq .
```

## Lesson learned

`vps-setup.sh` is a **one-time** prerequisite, not part of the
every-deploy flow. It's easy to forget because nothing tells you
to run it — the deploy script just fails at the first sudo.

## Prevention

Two options:

1. **Self-installing deploy.** Have `deploy.sh` detect the missing
   rule and prompt the user to run `vps-setup.sh` first. (Cheap,
   no security surface added.)
2. **`README.md` ordering.** Put the one-time setup step **before**
   the deploy steps so it's obvious. (Cheap, but easy to skim past.)

A future iteration of `deploy.sh` should output a clear "missing
sudo rule" message along with the exact command to fix it, instead
of just printing the raw `sudo` error.

## See also

- [Non-interactive deploy guide](../guides/non-interactive-deploy.md)
- [Troubleshooting: sudo prompt on deploy](../troubleshooting/deployment/sudo-prompt-on-deploy.md)
- [Deployments/lunch-tracker.md](../deployments/lunch-tracker.md)
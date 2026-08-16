# ADR 003 — Process management via systemd

## Status

Accepted. `lunch-tracker.service` is a custom systemd unit.

## Context

The Go service needs to be:

- started at boot,
- restarted on crash,
- loggable (`journalctl`),
- restartable non-interactively (so deploy.sh works).

## Decision

Use `systemd` and a custom unit file. The unit file lives at
`/etc/systemd/system/<service>.service`.

The `/etc/sudoers.d/<service>-deploy` rule grants the deploy user
NOPASSWD for the exact `systemctl` commands the deploy script needs.

## Consequences

### Positive

- Standard tooling — `systemctl`, `journalctl`, `systemd-analyze`.
- Boot-time start with `systemctl enable`.
- `Restart=on-failure` (or `always`) gives free crash recovery.
- `journalctl -u <unit>` is the canonical log view.
- The sudoers rule is auditable and follows least-privilege.

### Negative

- Two config artefacts to keep in sync (the unit file and the
  sudoers rule).
- `systemd` is Linux-only; can't be lifted to a different OS without
  rewriting the deploy story.

## Alternatives

### Docker

Reasonable for multi-service boxes. **Rejected for this scale** because
lunch-tracker is a single-binary Go service that reads a flat JSON
file; adding Docker adds an orchestration layer without paying for
itself. (TODO: may be revisited if we add Postgres or Redis.)

### `nohup` / `screen` / `tmux`

Work, but lose boot-time start, automatic restart, and standard
log integration. **Rejected.**

### Bare `crontab @reboot`

Boot-time start with no crash recovery. **Rejected.**

## See also

- [Services reference](../infrastructure/services.md)
- [Non-interactive deploy guide](../guides/non-interactive-deploy.md)
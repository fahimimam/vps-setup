# Service restart loop

Symptom: `systemctl status` shows the service starting, exiting,
and restarting in a tight loop.

## Ladder

```bash
sudo journalctl -u lunch-tracker.service -n 200 --no-pager
```

Look at the **last** lines — that's the most recent attempt.

## Common causes

- **Bad config / env var.** E.g. the Go service can't bind to the
  address because the port is taken.
- **`Restart=on-failure` with an immediate exit.** systemd treats
  the first failure as fatal; `Restart=always` with `RestartSec=5s`
  is the safer pattern for a binary that takes a moment to be ready.
- **`data.json` corrupted.** The service crashes on the first read.
  Restore from backup (TODO: confirm a backup rotation exists).
- **Disk full.** `df -h` on the partition that holds `/var`.

## Once the root cause is found

```bash
sudo systemctl stop lunch-tracker.service
# ... fix the root cause ...
sudo systemctl start lunch-tracker.service
sudo systemctl status lunch-tracker.service --no-pager
```

## See also

- [Service won't start](service-not-running.md)
- [Healthz fails after deploy](../deployment/healthz-fails-after-deploy.md)
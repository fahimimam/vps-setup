# Service won't start

Symptom: `systemctl status lunch-tracker.service` shows `inactive`
or `failed`.

## Ladder

```bash
sudo systemctl status lunch-tracker.service --no-pager
sudo journalctl -u lunch-tracker.service -n 50 --no-pager
sudo systemctl restart lunch-tracker.service
sudo systemctl status lunch-tracker.service --no-pager
```

## Common causes

| Cause | Fix |
|-------|-----|
| `ExecStart` path is wrong | Confirm `/usr/local/bin/lunch-tracker` exists and is executable (`-m 0755`). |
| Unit file has a typo | `systemd-analyze verify /etc/systemd/system/lunch-tracker.service`. |
| Working directory missing | `WorkingDirectory=/var/lib/lunch-tracker` if the binary expects to read `data.json` from CWD. (TODO: confirm today's CWD.) |
| Environment vars missing | Pass via `Environment=` or `EnvironmentFile=`. Confirm `LUNCH_ADDR=127.0.0.1:5000` is set if the default was overridden. |
| Port already in use | `ss -lntp | grep ':5000'`. Kill the holder. |

## See also

- [Service keeps restarting](service-restart-loop.md)
- [Services reference](../../infrastructure/services.md)
- [Port debugging](../networking/port-debugging.md)
# Healthz fails after deploy

Symptom: deploy script reports:

```text
❌ /healthz failed — check: ssh ... 'sudo journalctl -u lunch-tracker.service -n 80'
```

## Ladder

```bash
# 1. Is the service running?
sudo systemctl status lunch-tracker.service --no-pager

# 2. Is the binary installed?
ls -l /usr/local/bin/lunch-tracker

# 3. What's the most recent log line?
sudo journalctl -u lunch-tracker.service -n 80 --no-pager

# 4. Is it listening?
ss -lntp | grep ':5000'
```

## Common causes

- **Wrong platform binary.** `file lunch-tracker.linux` should say
  `ELF 64-bit LSB executable, x86-64, ...`. If it says `Mach-O`,
  the env vars (`GOOS=linux`, `GOARCH=amd64`) were missing.
- **Wrong binary on disk.** The deploy script `install`s into
  `/usr/local/bin/lunch-tracker`. Confirm that's where the file
  landed and the systemd unit's `ExecStart=` matches.
- **Old process still bound.** `kill <pid>` the old one if `systemctl
  restart` left a zombie behind.
- **Wrong `LUNCH_ADDR`.** If the binary was started with
  `LUNCH_ADDR=0.0.0.0:5000`, Nginx's `proxy_pass http://127.0.0.1:5000`
  still works, but a public port has been opened. Check `ss -lntp`.

## See also

- [Wrong-platform binary](wrong-platform-binary.md)
- [Nginx 502](../nginx/502-bad-gateway.md)
- [`deployments/lunch-tracker.md`](../../deployments/lunch-tracker.md)
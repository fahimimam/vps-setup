# Wrong platform binary

Symptom: `journalctl -u lunch-tracker.service` shows
`exec format error`. Or `file /usr/local/bin/lunch-tracker` reports
`Mach-O` (mac) or `PE32+` (Windows) instead of `ELF`.

## Cause

The Go cross-compile env vars were missing:

```bash
# CORRECT
GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -trimpath \
    -o lunch-tracker.linux .

# WRONG — produces a host-platform binary.
go build -o lunch-tracker.linux .
```

## Fix

```bash
GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -trimpath \
    -o lunch-tracker.linux .
file lunch-tracker.linux
# ELF 64-bit LSB executable, x86-64, ...
scp lunch-tracker.linux fahimimam@103.42.5.178:/tmp/lunch-tracker.linux.new
ssh fahimimam@103.42.5.178 'sudo install -m 0755 /tmp/lunch-tracker.linux.new /usr/local/bin/lunch-tracker && \
                             sudo systemctl restart lunch-tracker.service'
```

## Prevention

The `deploy.sh` and `Makefile` already pass the env vars. If you
are building manually, never skip them. A `file lunch-tracker.linux`
check before `scp` catches the mistake.

## See also

- [Healthz fails after deploy](healthz-fails-after-deploy.md)
- [Deploy a Go app](../../guides/deploy-go-app.md)
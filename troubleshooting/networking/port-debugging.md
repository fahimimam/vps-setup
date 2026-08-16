# Port debugging

## Is the port listening?

```bash
# IPv4 listeners with the owning process.
ss -lntp

# Only the port you care about.
ss -lntp | grep ':5000'
```

If nothing shows up:

- The service isn't running (`systemctl status <name>`).
- The service bound to a different interface (e.g. `::1` only).
- The service crashed at start (`journalctl -u <name>`).

## Port already in use

Symptom: `bind: address already in use` when starting a service.

```bash
# What's holding the port?
sudo lsof -i :5000
# or
sudo ss -lntp | grep ':5000'
```

The fix is usually:

- the previous instance didn't shut down (`systemctl stop <name>`,
  then `kill` if needed),
- something else (e.g. macOS AirPlay on `:5000`) is hogging the port.
  On the VPS this is rare; on macOS dev hosts it's the canonical
  cause.

## See also

- [Networking reference](../../infrastructure/networking.md)
- [Connectivity](connectivity.md)
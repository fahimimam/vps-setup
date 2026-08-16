# Server-block routing — wrong site served

Symptom: hitting `https://fahimimam.pro.bd/` returns the
`sytes.net` content (or vice versa), or hitting `https://<ip>/`
returns nothing sensible.

## Causes

1. **Two server blocks with the same `listen` + `server_name` pair.**
   Nginx picks the **first** matching one — usually the wrong one.
2. **A `.bak` file in `sites-enabled/`** that re-defines the same
   `server_name`.
3. **A `default_server` declared somewhere unexpectedly.**

## Confirm

```bash
# What does Nginx think it loaded?
sudo nginx -T 2>/dev/null | grep -E 'server_name|listen' | sort -u
```

## Fix

```bash
# Move the duplicate out of the load path.
sudo mkdir -p /etc/nginx/sites-enabled-backups
sudo mv /etc/nginx/sites-enabled/portfolio.bak \
        /etc/nginx/sites-enabled-backups/
sudo nginx -t
sudo systemctl reload nginx
```

## Rule of thumb

> **Never leave a `.bak` file inside `sites-enabled/`.** The glob
> loads everything that matches `*`. Use `sites-enabled-backups/`
> for retired configs.

## See also

- [Config validation](config-validation.md)
- [Nginx configuration tree](../../infrastructure/nginx/configuration.md)
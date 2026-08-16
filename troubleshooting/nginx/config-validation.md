# Nginx config validation

`sudo nginx -t` is the only safe way to know whether a config change
will apply.

## What it does

- Parses every file in `/etc/nginx/`.
- Verifies `server { ... }` blocks don't have duplicate `listen`
  + `server_name` pairs.
- Resolves includes and the `map` variables referenced.
- Exits 0 if everything is fine, non-zero if it isn't.

## Common failures

| Error | Cause |
|-------|-------|
| `duplicate listen options for [::]:443` | Two server blocks listening on the same address. Often a leftover `.bak` file in `sites-enabled/`. |
| `unknown directive "..."` | Typo, missing semicolon, or wrong indentation in a snippet. |
| `invalid number of arguments in "map"` | Usually a `~^POST:` with a bad regex. The map key is the **string** `"METHOD:SECRET"` — the `~^POST:` catch-all is a separate map entry. |
| `the same path ... is used twice` | Two `location` blocks with the same prefix at the same nesting level. |

## Workflow

```bash
# 1. Edit.
sudo vim /etc/nginx/sites-enabled/portfolio

# 2. Validate.
sudo nginx -t
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful

# 3. Apply.
sudo systemctl reload nginx
```

A bad config means Nginx keeps the old running config. **A reload
never breaks a working site** as long as you ran `nginx -t` first.

## See also

- [Server block routing](server-block-routing.md)
- [`try_files` fallbacks](try-files-fallbacks.md)
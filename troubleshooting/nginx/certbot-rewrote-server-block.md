# `certbot --nginx` mangled the server block

## Symptom

After running `certbot --nginx`, the `server { listen 443 ... }`
block is rewritten. Common side-effects:

- Lines reordered — security headers move **after** the routes.
- An extra `listen 443 ssl;` and `return 301 https://...$request_uri;`
  inside the 443 block, creating a redirect loop.
- The `include /etc/nginx/snippets/*` lines moved or duplicated.

## Why this happens

`certbot --nginx` does string-level surgery on the file. It works
fine for a "default" Nginx config but breaks the hand-tuned layout
we use.

## The correct renewal command

```bash
sudo certbot renew --webroot -w /var/www/portfolio
sudo systemctl reload nginx
```

`--webroot` does **not** touch the server block at all. It just
serves the ACME challenge out of the documented webroot.

## If the block is already mangled

1. Restore from `sites-enabled-backups/` (TODO: confirm a backup
   rotation exists).
2. Or hand-edit:
   - Remove the `return 301` from inside the 443 block.
   - Restore `include /etc/nginx/snippets/lunch_tracker_proxy.conf;`
     and `include /etc/nginx/snippets/hugo_routes.conf;` at the end
     of the 443 block.
   - Restore `ssl_protocols`, `ssl_ciphers`, etc.
3. `sudo nginx -t && sudo systemctl reload nginx`.

## See also

- [SSL reference](../../infrastructure/ssl.md)
- [SSL setup guide](../../guides/ssl-setup.md)
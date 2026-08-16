# Deployment — Portfolio (Hugo static)

Hugo static site served by Nginx at `https://fahimimam.pro.bd/` and
`https://fahimimam.sytes.net/`.

## Project

| Field    | Value                                       |
|----------|---------------------------------------------|
| Name     | Portfolio                                   |
| Repo     | `github.com/fahimimam/portfolio`            |
| Runtime  | Static — Hugo extended ≥ 0.155              |
| Build    | `hugo --minify` → `./public/`               |
| Output   | Plain HTML, CSS, JS — ~600 KB               |
| Domains  | `fahimimam.pro.bd`, `fahimimam.sytes.net`   |
| Webroot  | `/var/www/portfolio/` on the VPS            |

## Runtime

There is **no** server-side runtime. After `hugo --minify`, the
`./public/` directory is just files. Nginx serves them directly.

No systemd unit is involved for the static site itself.

## Deployment architecture

```mermaid
flowchart LR
    A[Developer machine] -->|hugo --minify| B[./public/]
    B -->|rsync -avz --delete| C[/var/www/portfolio/]
    C -->|location /| D[Nginx]
    D -->|HTTPS :443| E[Visitor]
```

The two domains share the same webroot. Nginx distinguishes them by
`Host` header. The Hugo project uses host-relative URLs on four
PaperMod partial overrides so visitors don't get host-locked.

## Ports

- Public: `:80` → `:443` redirect; `:443` for actual content.
- Internal: none — there is no backend process for the static site.

## Nginx

The 443 server blocks for both domains `include` the shared
`hugo_routes.conf` snippet (which carries the `try_files` fallbacks,
static-asset cache, security headers, and the custom 404).

The relevant snippets:

- [`infrastructure/nginx/snippets/hugo_routes.conf.md`](../infrastructure/nginx/snippets/hugo_routes.conf.md)
- [`infrastructure/nginx/snippets/lunch_tracker_proxy.conf.md`](../infrastructure/nginx/snippets/lunch_tracker_proxy.conf.md) (the `/api/lunch/*` proxy lives in this same file because the same domain also serves the API)

The actual site file on the VPS:

- `/etc/nginx/sites-enabled/portfolio` — contains the HTTP→HTTPS
  redirect block plus the two HTTPS blocks (one per cert).

## Process management

None — pure static.

## Deployment procedure

The repo ships a `deploy.sh` that does the full flow:

```bash
./deploy.sh
```

What it does:

1. `hugo --minify` → `./public/`.
2. Prints `public/` size + file count.
3. Asks for confirmation (`y/n`).
4. `rsync -avz --delete public/ fahimimam@103.42.5.178:/var/www/portfolio/`.
5. Asks for confirmation to reload Nginx (or just prints a reminder —
   TODO: confirm which).

> TODO: confirm whether `deploy.sh` reloads Nginx automatically or
> leaves that to the operator. The shipped README mentions "Reloads
> Nginx on the VPS" but the script source ends at `rsync`.

### Manual deployment

```bash
# Local.
hugo --minify

# Push.
rsync -avz --delete --exclude='.DS_Store' --exclude='.git' \
    public/ fahimimam@103.42.5.178:/var/www/portfolio/

# Reload Nginx (the static files don't need a restart, but reload
# is cheap and makes sure any future location changes are picked up).
sudo systemctl reload nginx
```

## Rollback

Three options:

1. **Previous local `public/`** — `rsync` it back into the webroot.
2. **`git checkout` the last good commit** — rebuild + redeploy.
3. **In-place edit** — for tiny fixes, `ssh` in and fix the file
   directly. (Don't leave this state for long.)

There is no CI to bypass and no blue/green deploy.

## Verification

After the rsync:

```bash
# File count matches local.
ssh fahimimam@103.42.5.178 "find /var/www/portfolio -type f | wc -l"

# 200 OK on a known path.
curl -sI https://fahimimam.sytes.net/ | head -n 1

# Domain routing — neither host locks to the other.
curl -sI https://fahimimam.pro.bd/   | head -n 1
curl -sI https://fahimimam.sytes.net/ | head -n 1
```

## See also

- [`deployments/lunch-tracker.md`](lunch-tracker.md) — sibling project.
- [From-scratch rebuild](../guides/from-scratch.md)
- [Hugo deploy guide](../guides/deploy-hugo-site.md)
- [Nginx configuration](../infrastructure/nginx/configuration.md)
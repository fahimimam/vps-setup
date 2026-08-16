# Guide — Deploy a Hugo static site

End-to-end checklist for taking a Hugo project from "builds locally"
to "live on the VPS behind Nginx".

## Build locally

```bash
hugo --minify
# Output → ./public/ — ~600 KB for the Portfolio
```

The build is fully static. `./public/` is just files.

## Sync to the VPS

```bash
rsync -avz --delete --exclude='.DS_Store' --exclude='.git' \
    public/ fahimimam@103.42.5.178:/var/www/portfolio/
```

The `--delete` flag is important — it removes files on the server
that are no longer in the new build (e.g. a deleted blog post).

## Reload Nginx

Static files don't strictly need a reload, but the reload is cheap
and picks up any new `location` block changes:

```bash
sudo systemctl reload nginx
```

## One-shot deploy script

The portfolio repo ships `deploy.sh`:

```bash
#!/bin/bash
set -e

VPS_USER="fahimimam"
VPS_HOST="103.42.5.178"
VPS_PATH="/var/www/portfolio"

echo "🔨 Building Hugo site..."
hugo --minify

echo ""
echo "📊 Build stats:"
du -sh public/
echo "Files: $(find public -type f | wc -l)"
echo ""

read -p "Deploy to VPS? (y/n) " -n 1 -r
echo
if [[ $REPLY =~ ^[Yy]$ ]]; then
    echo "🚀 Deploying to VPS..."
    rsync -avz --delete --exclude='.DS_Store' --exclude='.git' --progress \
        public/ $VPS_USER@$VPS_HOST:$VPS_PATH/
    echo ""
    echo "✅ Deployment complete!"
fi
```

> TODO: confirm whether this script reloads Nginx automatically. The
> shipped README mentions "Reloads Nginx on the VPS" but the script
> source ends at the rsync.

## Nginx requirements

The destination webroot (`/var/www/portfolio/` in our case) must
already be referenced by a `server { ... }` block that:

- listens on `:443` with a valid cert,
- has `root /var/www/portfolio;` (or includes the snippet that does),
- has `try_files` fallbacks for popular paths (see
  [`hugo_routes.conf.md`](../infrastructure/nginx/snippets/hugo_routes.conf.md)).

If you're deploying a second Hugo site, you almost certainly want to
just **reuse the same webroot** and the same server block. The path
on disk is the only thing that changes.

## Verification

```bash
# 200 OK on the landing page.
curl -sI https://fahimimam.sytes.net/ | head -n 1

# File count matches local.
ssh fahimimam@103.42.5.178 "find /var/www/portfolio -type f | wc -l"

# HTML meta tags point at the right domain.
curl -s https://fahimimam.sytes.net/ | grep -E 'og:url|canonical'
```

## See also

- [`deployments/portfolio.md`](../deployments/portfolio.md)
- [Nginx configuration](../infrastructure/nginx/configuration.md)
- [Nginx troubleshooting — 502](../troubleshooting/nginx/502-bad-gateway.md)
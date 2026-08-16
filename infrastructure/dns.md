# DNS

Domains and how they resolve to the VPS.

## The domains

| Domain                     | Purpose                                  | Notes |
|----------------------------|------------------------------------------|-------|
| `fahimimam.pro.bd`         | Portfolio production (`baseURL`)         | A → `103.42.5.178` (TODO: verify the exact record) |
| `www.fahimimam.pro.bd`     | Portfolio, www-prefixed                  | A → `103.42.5.178` (TODO: verify) |
| `portfolio.fahimimam.pro.bd` | Portfolio, subdomain alias             | A → `103.42.5.178` (TODO: verify) |
| `fahimimam.sytes.net`      | Portfolio mirror + Lunch Tracker API     | A → `103.42.5.178` (TODO: verify) |

> TODO: capture the actual DNS records (`dig +short`) so future
> troubleshooting doesn't have to guess.

## Public IP

```text
103.42.5.178
```

This IP is hardcoded in `portfolio/deploy.sh` and
`lunch-tracker/deploy.sh`. If the VPS gets a new IP, both scripts need
updating and so do all DNS A records.

## Subdomains observed in the Nginx config

Nginx listens on every host name that resolves to this box (the
`server_name` lines in the portfolio server block include the IP
itself plus every named vhost). The intent is to make both `https://`
and bare-IP HTTPS serve the same content, with HTTP redirecting to
the right host.

## ACME challenges

`location /.well-known/acme-challenge/` is served host-agnostically
out of `/var/www/portfolio`. That means **the same webroot is the
challenge directory for every cert**, regardless of the domain in the
challenge token. This is what makes single-server-block ACME renewal
work for two different cert authorities.

## See also

- [SSL](ssl.md)
- [VPS](vps.md)
- [Troubleshooting: DNS](../../troubleshooting/networking/dns.md)

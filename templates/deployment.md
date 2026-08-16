# Deployment — <project name>

## Project

| Field    | Value |
|----------|-------|
| Name     |       |
| Repo     |       |
| Runtime  |       |
| Build    |       |
| Output   |       |
| Domains  |       |
| Webroot  |       |

## Runtime

What actually runs on the VPS?

## Deployment architecture

```mermaid
flowchart LR
    A[Developer] --> B[Build]
    B --> C[Push]
    C --> D[VPS]
    D --> E[Reverse proxy]
    E --> F[App]
```

## Ports

- Public:
- Internal:

## Nginx

What server block / location block serves this project?

## Process management

systemd unit? `nohup`? cron? None?

## Deployment procedure

```bash
# 1. Validate locally.
# 2. Build.
# 3. Sync.
# 4. Reload.
```

## Rollback

How do you recover from a bad deploy?

## Verification

```bash
# 1. <URL> returns 200
# 2. <endpoint> returns expected JSON
# 3. <browser flow> works
```

## See also

- Links to any related entry under troubleshooting/, decisions/, or
  incidents/.

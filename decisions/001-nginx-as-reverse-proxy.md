# ADR 001 — Nginx as reverse proxy

## Status

Accepted. In production since today's deploy.

## Context

A single VPS hosts multiple services with public endpoints. Plain
options considered:

- Expose each Go service directly on a public port.
- Use a process manager with built-in TLS.
- Use a single reverse proxy.

## Decision

Use **Nginx** as the single public entry point. It terminates TLS,
serves static files, and reverse-proxies to backend services over
loopback.

## Consequences

### Positive

- One TLS termination point: one cert per domain, not per app.
- Centralised gzip, logging, security headers.
- Single point of fail/recover for all public traffic.
- Static files are served by Nginx, not by an app, so the backend
  isn't on the hot path for read traffic.

### Negative

- An extra layer to debug.
- The reverse proxy adds a TTL to every request (sub-millisecond
  on loopback).

## Alternatives

### Direct exposure

Skip Nginx, listen on `0.0.0.0:5000`, terminate TLS in the Go
service. Rejected: every app needs its own cert, log pipeline, and
security headers. The whole "one config to update" promise disappears.

### Caddy

Conceptually similar to Nginx. Rejected: less familiarity, smaller
ecosystem of reverse-proxy guides for the specific 502 / SSL edge
cases on this stack.

### HAProxy for TLS, Nginx for static

More moving parts than the problem warrants.

## See also

- [Nginx overview](../infrastructure/nginx/overview.md)
- [Reverse proxy](../infrastructure/nginx/reverse-proxy.md)
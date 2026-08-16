# ADR 002 — Applications bind to localhost only

## Status

Accepted. Lunch Tracker listens on `127.0.0.1:5000`.

## Context

The Go service for lunch-tracker has to be reachable from Nginx but
not from the public internet.

## Decision

The application listens on `127.0.0.1:<port>` (loopback only). The
public path is gated entirely by Nginx.

## Consequences

### Positive

- **No public attack surface.** Closing the box's `<port>` to the
  internet means only Nginx (which we control) can reach the service.
- **CORS stops being the only line of defence.** The browser's
  mixed-content rules still apply, but the more important layer is
  the network one.
- **No firewall rule to remember.** The default firewall config
  doesn't need to expose `<port>`.

### Negative

- The containerised deploy story is more annoying (but we don't
  use containers).
- Hard to debug from outside the VPS without SSHing in.

## Alternatives

### Bind to `0.0.0.0` and rely on firewall

Functionally equivalent **if** the firewall is correctly configured.
The risk is that the firewall is the only line of defence; a typo
in a rule exposes the service. The localhost-default is a strictly
tighter posture.

### Bind to a Unix domain socket

Marginal perf win. Rejected: Nginx's `proxy_pass` config is more
verbose for UDS, and the perf is irrelevant at this scale.

## See also

- [Networking](../infrastructure/networking.md)
- [Reverse proxy](../infrastructure/nginx/reverse-proxy.md)
- [Decision 001](001-nginx-as-reverse-proxy.md)
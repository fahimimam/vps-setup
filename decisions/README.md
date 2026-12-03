# Decisions (Architecture Decision Records)

Lightweight ADRs that capture the **why** behind the architecture so
the choices are recoverable from the docs alone.

## Format

Each ADR is a separate file: `NNN-short-slug.md`. Numbered in the
order they were decided. The numbering is append-only.

## Existing decisions

| #   | Decision                                       | Doc |
|-----|------------------------------------------------|-----|
| 001 | Nginx as reverse proxy                         | [001-nginx-as-reverse-proxy.md](001-nginx-as-reverse-proxy.md) |
| 002 | Applications bind to localhost only            | [002-application-localhost-binding.md](002-application-localhost-binding.md) |
| 003 | Process management via systemd                  | [003-process-management-systemd.md](003-process-management-systemd.md) |
| 004 | Multi-domain mirror (pro.bd + sytes.net)       | [004-multi-domain-mirror.md](004-multi-domain-mirror.md) |
| 005 | POST secret gate at the Nginx edge (superseded by 006) | [005-post-secret-gate.md](005-post-secret-gate.md) |
| 006 | Lunch Tracker: per-device tokens replace the gate | [006-lunch-tracker-token-auth.md](006-lunch-tracker-token-auth.md) |

## Adding a new ADR

1. Copy `templates/adr.md` to `decisions/<next-number>-<slug>.md`.
2. Fill in the **Context**, **Decision**, **Consequences**, and
   **Alternatives** sections.
3. Don't rewrite old ADRs. If a decision is reversed, write a new
   ADR that supersedes the old one and link to it from the original.

## See also

- [`templates/adr.md`](../templates/adr.md)
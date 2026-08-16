# VPS Knowledge Base

A personal infrastructure / DevOps engineering knowledge base. This is
**not** an application — it is a living playbook that documents how
the VPS is wired together, how projects are deployed, and how problems
were solved in the past.

> **Goal:** never solve the same infrastructure problem from scratch twice.

---

## What this repo is

- A **chronological + project-oriented** record of what was configured
  on the VPS (Portfolio, Lunch Tracker, future projects).
- A **problem / solution** index for the recurring issues (Nginx 502,
  SSL renewal, deploy failure, secret rotation, etc.).
- A **reusable guide set** for spinning up new projects the same way
  every time.
- A **decision log** explaining *why* the architecture is shaped the way
  it is (Nginx in front, systemd for processes, application bound to
  localhost, etc.).

## What this repo is NOT

- A copy of the application source code (lives in the project repos).
- A copy of the VPS configuration files (those live on the VPS).
- A general DevOps tutorial — generic concepts are kept short and only
  documented once.

---

## Layout

```
.
├── README.md                       # this file
├── .gitignore                      # secrets, backups, local notes
│
├── infrastructure/                 # the host layer
│   ├── vps.md                      # the box itself
│   ├── networking.md               # ports, firewall, listening sockets
│   ├── dns.md                      # domains → VPS IP
│   ├── ssl.md                      # certificates, ACME, renewal
│   ├── services.md                 # systemd, process management
│   └── nginx/                      # Nginx: the bulk of the work
│       ├── overview.md
│       ├── configuration.md
│       ├── reverse-proxy.md
│       ├── server-blocks.md
│       ├── multi-domain.md
│       └── snippets/
│
├── deployments/                    # one folder per project
│   ├── portfolio.md
│   └── lunch-tracker.md
│
├── guides/                         # reusable how-to
│   ├── from-scratch.md             # rebuild the VPS from zero
│   ├── deploy-go-app.md
│   ├── deploy-hugo-site.md
│   ├── nginx-reverse-proxy.md
│   ├── ssl-setup.md
│   ├── new-project-deployment.md
│   └── non-interactive-deploy.md
│
├── troubleshooting/                # symptom → solution index
│   ├── INDEX.md
│   ├── nginx/
│   ├── ssl/
│   ├── networking/
│   ├── deployment/
│   └── systemd/
│
├── incidents/                      # time-ordered incidents
│   ├── README.md
│   └── YYYY-MM-DD-<slug>.md
│
├── decisions/                      # Architecture Decision Records
│   ├── README.md
│   ├── 001-nginx-as-reverse-proxy.md
│   ├── 002-application-localhost-binding.md
│   ├── 003-process-management-systemd.md
│   ├── 004-multi-domain-mirror.md
│   └── 005-post-secret-gate.md
│
└── templates/                      # boilerplate for new docs
    ├── incident.md
    ├── deployment.md
    ├── troubleshooting.md
    └── adr.md
```

---

## Projects on this VPS

| Project        | Domain(s)                                                                 | Backend          | Doc                                  |
|----------------|----------------------------------------------------------------------------|------------------|--------------------------------------|
| Portfolio      | `fahimimam.pro.bd`, `fahimimam.sytes.net`                                  | Hugo static      | [deployments/portfolio.md](deployments/portfolio.md) |
| Lunch Tracker  | `https://fahimimam.sytes.net/api/lunch/*`                                  | Go (`:5000`)     | [deployments/lunch-tracker.md](deployments/lunch-tracker.md) |

Future projects follow the same pattern: one doc under `deployments/`,
plus the new nginx server block / systemd unit referenced from
`infrastructure/`.

---

## Quick links

- **VPS** → [infrastructure/vps.md](infrastructure/vps.md)
- **Networking / ports** → [infrastructure/networking.md](infrastructure/networking.md)
- **Nginx** → [infrastructure/nginx/overview.md](infrastructure/nginx/overview.md)
- **SSL** → [infrastructure/ssl.md](infrastructure/ssl.md)
- **DNS** → [infrastructure/dns.md](infrastructure/dns.md)
- **Services (systemd)** → [infrastructure/services.md](infrastructure/services.md)
- **From-scratch rebuild** → [guides/from-scratch.md](guides/from-scratch.md)
- **Troubleshooting index** → [troubleshooting/INDEX.md](troubleshooting/INDEX.md)
- **Incidents** → [incidents/README.md](incidents/README.md)
- **Decisions** → [decisions/README.md](decisions/README.md)

---

## How to use this repo

```
Encounter problem
        ↓
Investigate
        ↓
Solve
        ↓
Document                           ← copy templates/incident.md into incidents/
        ↓
Add to troubleshooting/INDEX.md
        ↓
Never solve the same problem from scratch again
```

Two habits keep this repo useful:

1. **When you solve a problem, write it down immediately.** Use the
   incident template and update the troubleshooting index. Future
   you will thank present you.
2. **When you make an architectural choice, capture the why.** Use
   the ADR template so the decision is recoverable from the doc alone,
   not the chat history.

---

## Conventions

- Paths and filenames are written as **what they are on the VPS**
  (e.g. `/etc/nginx/sites-enabled/portfolio`) — never invent paths.
- Unknown facts are marked either:
  - `> TODO: verify against the VPS configuration.`
  - `> UNKNOWN: needs to be confirmed.`
- Secrets are **never** committed. When a config snippet needs a
  secret, write it as `<SECRET>` or `${ENV_VARIABLE}` and document
  where the real value is stored.
- Markdown only. Diagrams use Mermaid where they add clarity, not as
  decoration.

---

## Maintenance

This repo is intentionally append-only-friendly. Adding a new project
or a new incident never requires restructuring existing docs.

- **New project** → copy `templates/deployment.md` into `deployments/`.
- **New problem** → write an incident, then add a row to
  `troubleshooting/INDEX.md`.
- **New architectural decision** → copy `templates/adr.md` into
  `decisions/`.
- **New reusable ritual** → add a guide under `guides/`.

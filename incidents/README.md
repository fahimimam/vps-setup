# Incidents

Time-ordered record of problems that hit the VPS. Each is a small
file with a consistent shape so they can be searched and remembered.

## Conventions

- Filename: `YYYY-MM-DD-<slug>.md`.
- One incident per file. If a problem has multiple pieces, write one
  per **root cause**, not one per user-visible symptom.
- Tag with the project(s) affected and the broad category (nginx,
  ssl, deployment, systemd, networking).

## Active incidents

- [2026-08-16 — deploy.sh halts on sudo prompt](2026-08-16-deploy-sh-sudo-prompt.md)

## Adding a new incident

1. Copy `templates/incident.md` to
   `incidents/YYYY-MM-DD-<slug>.md`.
2. Fill in date, project, symptoms, investigation, root cause,
   solution, commands, verification, lesson, prevention.
3. If generic, **also** add a row to
   `troubleshooting/INDEX.md`.
4. If the fix is permanent, link to any code/config that captures it.

## What goes where

| If the problem is…                  | Add to                               |
|-------------------------------------|--------------------------------------|
| One-time deploy failure             | `incidents/<date>-<slug>.md`         |
| Recurring (or likely to recur)      | Also `troubleshooting/INDEX.md`      |
| A useful general pattern            | Also `guides/<topic>.md`             |
| An architectural choice / reversal  | `decisions/<NNN>-<slug>.md`          |

---
name: ansible-deploy
description: Use when changing playbooks/, the deploy pipeline, or anything that reaches the gym-server. Covers the deploy flow, runner model, and safety rules.
---

# Ansible deploy conventions

## Flow

Push to main -> tests job on a GitHub-hosted runner (pytest + ansible
syntax check) -> deploy job on the self-hosted runner, which IS
gym-server (192.168.1.11) and runs `sudo ansible-playbook -c local
playbooks/deploy-app.yml`. Nothing broken reaches the server.

## Rules

- Playbooks stay idempotent: re-running a playbook must be a no-op when
  already converged. Use handlers, not unconditional restarts.
- New server-side changes belong in a role/task inside the existing
  playbook structure, never as ad-hoc shell in CI.
- Files under `website/` are the legacy static site - do not wire new
  app features through them.
- Anything scheduled on the server will use systemd units + timers with
  the unit files managed by Ansible. No such timer exists yet - do not
  search for an existing pattern. `playbooks/backup.yml` is a manual
  one-shot playbook; a scheduled backup timer is tracked in #31.
- Schema changes to the SQLite DB ship with a migration that runs on
  deploy and is safe on existing data; use sqlite3-safe operations
  (`.backup`, transactions) - never a plain file copy of a live DB.

## Verification

`ansible-playbook --syntax-check` must pass (CI enforces it). For
behavioral checks, extend the pytest suite with a mocked or temp-dir
playbook test rather than requiring the real server.

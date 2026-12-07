---
name: secrets-and-env
description: Use when a feature needs credentials, API keys, tokens, or external-service configuration (Sheets, SMTP, Telegram, API keys). Covers how secrets reach the server and what must never be committed.
---

# Secrets and environment configuration

## Hard rules

- No secret values in the repository, ever - not in playbooks, not in
  defaults, not in examples with real-looking values, not in test
  fixtures. Use placeholders like `<your-token>`.
- No secret values in logs: never print or log a credential, and never
  include it in an error message that reaches the UI.
- Credentials go in env vars (e.g. `GYM_SHEETS_CREDENTIALS`,
  `GYM_SMTP_PASSWORD`) read by the Flask app at startup.

## Getting them to the server

The Flask app runs under systemd on gym-server. The committed unit
template (`playbooks/templates/gymapp.service.j2`) currently wires all
non-secret config (paths, URLs, feature flags) via plain `Environment=`
lines. That mechanism is fine for non-secret values only. Any *new*
secret must be wired via a new `EnvironmentFile=` pointing at a file on
the server that is created/managed outside the repo (or injected via
ansible-vault if a value must be versioned) - never by adding another
plaintext `Environment=` line to `gymapp.service.j2`. No
`EnvironmentFile=` exists in the repo yet; one would be introduced
alongside the first secret that needs it.

## Patterns

- Features must degrade gracefully when their env var is unset: the
  feature reports "not configured" instead of crashing the app (see how
  the Telegram integration behaves).
- Tests use dummy values or mocks; the real credential path is never
  exercised in CI.
- External API clients (Google Sheets, SMTP) are initialized lazily and
  behind a small module boundary so tests can mock the whole client.

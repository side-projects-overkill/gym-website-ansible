---
name: flask-conventions
description: Use when changing the Flask app under app/ - routes, templates, data storage, or tests. Covers module layout, storage patterns, and the test suite.
---

# Flask app conventions

## Layout

The app lives in `app/` with `app/gymapp/` modules (one file per feature
area, e.g. `attendance.py`, `insights.py`, `progress.py`), templates under
`app/gymapp/templates/`, static assets under `app/gymapp/static/`, and the
entry points `app/wsgi.py` / `app/manage.py`. Feature tests mirror the
module name in `app/tests/test_<feature>.py` (pytest, with `conftest.py`
fixtures).

## Rules

- One feature area = one module + one test file. Do not grow a god-module.
- Auth: routes that need login use the `@auth.login_required` decorator from
  `gymapp/auth.py`; public routes stay in `public.py`-style modules.
- Configuration comes from environment/config files - never hardcode hosts,
  paths, or credentials in Python.
- Shared data-shaping logic goes in a pure function with direct tests;
  route handlers stay thin.
- Templates: extend the existing base template; reuse existing macro/
  partial patterns; keep admin and public surfaces visually consistent.

## Tests

Run `./scripts/run-python-tests.sh` from the repo root (or `make test`) -
AGENTS.md and the Makefile canonicalize this as the suite entry point.
New behavior ships with tests in the matching test file.
Fixtures create isolated temp SQLite databases - never touch a real DB in
tests.

# Gym Website Deployment System

[![CI](https://github.com/side-projects-overkill/gym-website-ansible/actions/workflows/tests.yml/badge.svg)](https://github.com/side-projects-overkill/gym-website-ansible/actions/workflows/tests.yml)
[![Tests](https://img.shields.io/badge/tests-passing-brightgreen)](app/tests)
[![Python](https://img.shields.io/badge/python-3.12%2B-blue)](app/requirements-dev.txt)
[![Flask](https://img.shields.io/badge/Flask-3.x-lightgrey)](app/requirements.txt)
[![Ansible](https://img.shields.io/badge/ansible--core-2.16%2B-black)](playbooks/)

A simple, practical Ansible setup for deploying and managing a fitness website. Perfect for personal projects, small teams, or learning automation.

## What This Does

This system automates website deployment to a Linux server using Ansible. It handles backups, file permissions, and service management so you can focus on content instead of server administration.

The primary deployment target is now the **Gym Tracker app** (`app/`): a small Flask + SQLite site with an admin panel for editing your workout program (as YAML) and logging body metrics (weight, height, or anything else you want to track) over time. See [Gym Tracker App](#gym-tracker-app-dynamic-site--admin-panel) below. The older static-HTML playbooks (`deploy-local.yml`, `deploy-website.yml`, etc.) still work if you ever want to go back to a plain static site.

**Live Example**: [http://192.168.1.11](http://192.168.1.11) - Gym Tracker app (public workout page + `/admin` panel)

## Architecture

Three moving parts: the Flask app (`app/`), the Ansible playbooks that deploy and manage it (`playbooks/`), and the GitHub Actions pipeline that connects them (`.github/workflows/`). `website/` is the legacy static HTML site the app replaced.

### How a change reaches the server

```
push to main
  |
  v
tests job (GitHub-hosted runner)
  Python test suite + Ansible syntax check (.github/workflows/tests.yml,
  runs on every push and PR; on push to main, deploy.yml re-runs the
  Python suite before deploying) - nothing broken reaches the server
  |
  v
deploy job (self-hosted runner)
  The runner IS gym-server (192.168.1.11), so it runs the same playbook
  locally: sudo ansible-playbook -c local playbooks/deploy-app.yml
  |
  v
gym-server
  dnf packages, gymapp user, code sync, systemd unit, Apache proxy config
```

Ansible remains the deploy engine: CI only invokes `playbooks/deploy-app.yml` with `-c local` - exactly what you would run by hand over SSH.

### Runtime topology on gym-server

```
browser --> Apache (httpd, port 80)
              |  ProxyPass / (mod_proxy)
              v
            gunicorn (127.0.0.1:8099, systemd unit "gymapp")
              |
              v
            Flask app (/opt/gymapp/app, wsgi:application)
              |
              v
            SQLite + per-user YAML in /opt/gymapp/data
```

- The app runs as its own unprivileged `gymapp` system user (nologin shell) - not `apache`, not `root`. `ProtectSystem=full` in the unit mounts system directories (`/usr`, `/etc`) read-only and `ReadWritePaths=` grants the data dir; it is not a full sandbox - the service can still write its own code directory and `/tmp`.
- Everything the app persists lives under `/opt/gymapp/data`: the SQLite db, per-user workout/food YAML, logins, and the session key. The code sync never touches it - deploys only run idempotent migrations and ownership fixes against the data dir. Copy that one directory to move the app to another host.
- Apache proxies every URL to the app; nothing is served from disk, so no internal files can leak publicly.

## Project Structure

```
gym-website-ansible/
├── ansible.cfg                 # Ansible configuration (points at inventory.yml)
├── inventory.yml               # Server settings (edit this first)
├── app/                         # Gym Tracker Flask app (primary deployment target)
│   ├── wsgi.py                  # gunicorn entry point
│   ├── manage.py                # Admin bootstrap CLI (used by Ansible)
│   ├── requirements.txt         # For local dev only (server uses dnf packages)
│   ├── config/gym.yml           # Seed/default workout config
│   └── gymapp/                  # Flask package (routes, db, templates, static)
├── playbooks/
│   ├── deploy-app.yml           # Deploy the Gym Tracker app (systemd + Apache proxy) - primary
│   ├── deploy-website.yml      # Deploy from Git repository (static HTML)
│   ├── deploy-quick.yml        # Git deploy, no backup (wraps deploy-website.yml)
│   ├── deploy-local.yml        # Deploy local website/index.html, with backup
│   ├── deploy-local-quick.yml  # Local deploy, no backup (wraps deploy-local.yml)
│   ├── deploy-tracker.yml      # Deploy website/gym-tracker.html as the main site
│   ├── backup.yml              # Create a manual backup
│   ├── rollback.yml            # Emergency restore from backup
│   ├── performance-test.yml    # Install & configure load-testing tools on the server
│   ├── templates/               # systemd unit + Apache proxy conf for the app
│   └── tests/
│       ├── test-playbooks.yml          # Comprehensive test suite
│       └── test-local-deploy-tasks.yml # Reusable tasks for local-deploy tests
├── website/                     # Static HTML fallback (used by the older playbooks)
│   ├── index.html              # Main site content (workout guide)
│   ├── gym-tracker.html        # Alternate SPA (workout tracker)
│   ├── readme.html             # HTML docs (legacy; no longer served - the app proxies every URL)
│   └── test-index.html         # Unused draft/alternate copy of index.html
├── scripts/
│   ├── manage.sh                    # Primary CLI for day-to-day operations
│   ├── deploy.sh                    # Lightweight deploy/backup/test wrapper
│   ├── run-tests.sh                 # Test runner (playbooks + connectivity)
│   ├── test-connectivity.sh         # Pre-flight connectivity diagnostics
│   ├── run-performance-tests.sh     # Orchestrates local + remote load tests
│   ├── local-performance-test.sh    # Load tests run from your machine
│   ├── monitor-resources.sh         # Local + remote resource monitoring
│   ├── test-backup-performance.sh   # Backup/restore/I-O benchmarking
│   └── deploy-manual.sh             # Historical note from a manual deployment
└── docs/
    ├── setup-deployment.md
    ├── sample-website-structure.md
    ├── DEPLOYMENT_STATUS.md
    ├── PERFORMANCE_BASELINE_REPORT.md
    ├── SCALING_RECOMMENDATIONS.md
    └── TESTING_SUMMARY.md
```

All commands below assume you run them from the repository root.

## Quick Setup

### The Easy Way (Make)

After the prerequisites below, everything is one command:

```bash
make help        # list everything you can do
make check       # pre-flight: tests + playbook syntax + server ping
make deploy      # deploy the Gym Tracker app
make status      # uptime, services, disk
make logs        # tail the app journal
make backup      # manual backup
make rollback    # emergency restore
```

Tip: on first deploy only, pass an admin password:
`make deploy EXTRA='-e admin_password=secret'` (omit it and a random one
is generated and printed once).

`scripts/manage.sh` remains available with the same operations plus
`app`, `app-status`, `app-logs`, `app-restart` commands.

### Prerequisites

1. **Install Ansible**:
   ```bash
   pip install ansible
   # or on macOS:
   brew install ansible
   ```

2. **Configure SSH access**:
   ```bash
   # Add to ~/.ssh/config:
   Host gym
     HostName 192.168.1.11
     User root
     StrictHostKeyChecking no
   
   # Test connection:
   ssh gym
   ```

3. **Clone and test**:
   ```bash
   git clone <this-repo>
   cd gym-website-ansible
   ansible gym-server -m ping  # Should return "pong"
   ```

## Basic Usage

### Deploy the Local Website

1. **Edit `website/index.html`** with your content.

2. **Deploy it**:
   ```bash
   ansible-playbook playbooks/deploy-local.yml
   ```

3. **Visit your site**: http://192.168.1.11

### Update Your Website

When you have changes:

```bash
# Edit your website/index.html file
vim website/index.html

# Deploy changes (with backup)
ansible-playbook playbooks/deploy-local.yml

# Quick deploy (no backup)
ansible-playbook playbooks/deploy-local-quick.yml
```

### Deploy from Git Repository

If you keep your website in Git:

```bash
# Edit inventory.yml to set your repository URL
vim inventory.yml

# Deploy from Git
ansible-playbook playbooks/deploy-website.yml

# Or quickly, without a backup
ansible-playbook playbooks/deploy-quick.yml
```

### Using the Management Script

`scripts/manage.sh` wraps the common playbooks into one CLI:

```bash
./scripts/manage.sh deploy https://github.com/user/gym-website.git
./scripts/manage.sh local              # Deploy website/index.html
./scripts/manage.sh local-quick        # Quick local deploy
./scripts/manage.sh status
./scripts/manage.sh rollback
./scripts/manage.sh help               # See all commands
```

## Gym Tracker App (Dynamic Site + Admin Panel)

`app/` is a small Flask + SQLite application that replaces the static HTML page with:

- A **public workout page** rendered from a YAML config (no code changes needed to update your program).
- An **admin panel** (`/admin`) to edit that YAML, protected by a login.
- A **body-metric tracker** (weight, height, body fat, or any custom metric you define) backed by SQLite, with history, a trend chart, and CSV export.

It runs behind the existing Apache server via `mod_proxy` (gunicorn on `127.0.0.1:8099`); Apache proxies every URL to the app - nothing is served from disk. No new ports need to be opened.

- `/` - landing page for visitors; logged-in members go straight to **Today** (`/dashboard`). The old static guide is merged into Today (`/guide` redirects there): golden rules come from `site.rules` in the workout YAML, and logging an exercise starts an automatic rest timer based on its `rest` value.
- **Sync from watch** (`/import`, also in the ⚙️ menu) - upload an Apple Health `export.zip`, a Google Takeout zip (Fitbit and/or Google Fit), or `.gpx`/`.tcx` files. You get a preview, then confirm. Walks, strength workouts (as gym check-ins) and weight are added; days you already logged are never changed. The upload is parsed as a stream and discarded, and only a small single-use summary is kept until you confirm.

**Theme:** one stylesheet (`app/gymapp/static/style.css`) - minimal dark surfaces, a single blue accent, Red Hat Display for headings and Red Hat Text for body copy. Change the tokens in `:root` to retheme everything.

> Legacy: the `website/` static pages and the `deploy-local*`/`deploy-website`/`deploy-quick` playbooks predate the app and are no longer served at `/`.

### Deploy / Update the App

```bash
# First deploy (also installs python3-flask/pyyaml/gunicorn via dnf,
# creates a dedicated 'gymapp' system user, and prints admin credentials once):
ansible-playbook playbooks/deploy-app.yml

# Every later deploy just syncs code + restarts the service.
# Your data (SQLite db, workout YAML, admin login) is untouched.
ansible-playbook playbooks/deploy-app.yml
```

On the very first run, the playbook creates the admin account and prints a random password to the console **once** - copy it immediately, it is never stored in this repo or logged anywhere else. You can also set your own on that first run:

```bash
ansible-playbook playbooks/deploy-app.yml -e admin_username=yourname -e admin_password='YourOwnPassword123'
```

If you ever lose the password, reset it directly on the server (this does not touch your workout config or tracked metrics):

```bash
ansible gym-server -m command -a \
  "python3 manage.py --data-dir /opt/gymapp/data set-admin --username admin --password 'NewPassword123' --force" \
  -a "chdir=/opt/gymapp/app"
```

### Using the App

1. Visit `http://192.168.1.11/` for the public workout page, or `http://192.168.1.11/foods` for the food guide (both public, no login needed).
2. Visit `http://192.168.1.11/admin/login` and sign in.
3. **Dashboard** (`/admin/`): the fastest way to log weight - a one-field "Log Today's Weight" form plus a trend chart, right at the top.
4. **Workout Config** (`/admin/config`): edit the YAML that defines your days/exercises. It's validated before saving, and every save keeps a timestamped backup (`/admin/config/backups`) you can restore from.
5. **Tracker** (`/admin/tracker`): log any metric (weight, height, waist, custom ones you add) with a date and optional notes; see a trend chart and full history; export everything as CSV.
6. **Food Guide** (`/admin/foods` to edit, `/foods` to view publicly): a curated list of high-volume, low-calorie-density foods (vegetables, fruits, lean proteins, soups, whole grains) grouped by category and sorted by calories per 100g - useful for eating filling meals while losing weight. Edit it the same way as the workout config (validated YAML, with backups).
7. **Metrics** (`/admin/metrics`): define new trackable metrics (key/label/unit) beyond the defaults (weight, height, body fat %, waist, chest, arm, resting heart rate).
8. **Account** (`/admin/password`): change your password.

### App Data & Portability

Everything the app persists lives under **`/opt/gymapp/data`** on the server:

```
/opt/gymapp/data/
├── gym.db           # SQLite: metric definitions + logged entries
├── gym.yml          # Your current workout config (YAML)
├── foods.yml         # Your current food guide config (YAML)
├── auth.json         # Admin username + password hash
├── secret_key.txt    # Session signing key
└── backups/          # Timestamped gym.yml / foods.yml backups
```

To move the whole app to another host, copy this one directory and re-run `deploy-app.yml` targeting the new host - that's it, by design (per the "simple as SQLite so it can move easily" goal).

```bash
# Backup/move example
ansible gym-server -m fetch -a "src=/opt/gymapp/data/gym.db dest=./backups/gym.db flat=yes"
```

### Reverting to the Static Site

The app's Apache config (`/etc/httpd/conf.d/gymapp.conf`) proxies *all* paths to the Flask app, so the old static files in `website/` are no longer served while it's active. To go back to a plain static site:

```bash
ansible gym-server -m file -a "path=/etc/httpd/conf.d/gymapp.conf state=absent"
ansible gym-server -m systemd -a "name=httpd state=restarted"
ansible-playbook playbooks/deploy-local.yml
```

## Common Tasks

### Check if Everything is Working
```bash
# Test connection
ansible gym-server -m ping

# Check website is accessible
curl -I http://192.168.1.11

# Check server status
ansible gym-server -m shell -a "systemctl status httpd && df -h"
```

### View Logs
```bash
# Recent website visits
ansible gym-server -m shell -a "tail -10 /var/log/httpd/access_log"

# Server errors
ansible gym-server -m shell -a "tail -10 /var/log/httpd/error_log"
```

### Backup and Restore
```bash
# Create backup
ansible-playbook playbooks/backup.yml

# List backups
ansible gym-server -m shell -a "ls -la /var/backups/website/"

# Emergency restore
ansible-playbook playbooks/rollback.yml
```

### Restart Web Server
```bash
ansible gym-server -m systemd -a "name=httpd state=restarted"
```

## Configuration

Edit `inventory.yml` to match your setup:

```yaml
all:
  hosts:
    gym-server:
      ansible_host: 192.168.1.11    # Your server IP
      ansible_user: root             # SSH user
  vars:
    git_repo_url: "https://github.com/your-username/your-website.git"
    web_root: "/var/www/html"
    backup_dir: "/var/backups/website"

    # Gym Tracker app (playbooks/deploy-app.yml)
    app_dir: "/opt/gymapp"
    app_port: 8099
    admin_username: "admin"
```

## Local Development

You can run the whole app on your machine - no server, no network access, and no real credentials needed.

### Prerequisites

- Python 3.12+ (on the server the same stack comes from Fedora dnf packages; locally you use PyPI)

### Run the app locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r app/requirements.txt -r app/requirements-dev.txt
python app/wsgi.py          # Flask dev server on http://127.0.0.1:5000
```

Data (SQLite db, workout YAML, logins) is created on first run under `app/data/`. Point it somewhere else with `GYMAPP_DATA_DIR`:

```bash
GYMAPP_DATA_DIR=/tmp/gymapp-dev python app/wsgi.py
```

To sign in locally, create an account directly (bypasses the Telegram registration flow). Run it with the same `GYMAPP_DATA_DIR` as the server (or pass `--data-dir`), otherwise the account is created in a different data dir than the one the server reads, and sign-in fails with no obvious cause:

```bash
read -rsp 'Choose a dev password: ' DEV_PASSWORD; echo
GYMAPP_DATA_DIR=/tmp/gymapp-dev python app/manage.py create-user \
  --username admin --password "$DEV_PASSWORD"
```

### Configuration (environment variables)

| Variable | Default | Purpose |
|---|---|---|
| `GYMAPP_DATA_DIR` | `app/data` | Data directory (db, YAML, logins, session key) |
| `GYMAPP_ENABLE_TELEGRAM_POLLER` | off | Set to `1` to enable the Telegram poller. Off by default so local dev makes no network calls; the systemd unit enables it on the server. |
| `GYMAPP_TELEGRAM_HELPER_API_BASE` | *(empty)* | REST API of the separate Telegram helper service (it owns the bot token; this app never talks to Telegram directly) |
| `GYMAPP_PUBLIC_BASE_URL` | `http://127.0.0.1:5000` | Base URL used for links the app generates |
| `GYMAPP_TIMEZONE` | `Asia/Kolkata` | Timezone for all "today" computations (workout of the day, charts, check-ins) |

### Run the tests

```bash
./scripts/run-python-tests.sh   # or: make test
```

The suite needs no server and no real credentials - tests run against temporary data dirs (see `app/tests/conftest.py`).

## Testing

Run tests to make sure everything works:

```bash
# Quick test
./scripts/run-tests.sh quick

# Full test suite
./scripts/run-tests.sh

# Test specific functionality
ansible-playbook playbooks/tests/test-playbooks.yml
```

### Continuous Integration

`.github/workflows/tests.yml` runs the test suite on GitHub-hosted runners for
every PR and push to `main`; `deploy.yml` then runs the Ansible deploy on the
self-hosted runner (gym-server) when tests pass. Merges to `main` are also
supposed to wait for the fullsend review check (`dispatch / Review`) to
complete with an approving verdict - check completion alone is not approval.
Do not merge a PR that carries the `requires-manual-review` label until the
review findings are resolved (a re-review approves / clears the label) or
an approving human review is recorded on the PR (a GitHub review approval
from a human maintainer, not the automation bot). Until branch protection
for `main` requires both that check and review approvals, these rules are
advisory - and the verdict and label conditions stay advisory even then,
since a required check cannot distinguish verdicts or labels. See
`docs/BRANCH_PROTECTION.md` for the current verified state and how to verify
it without admin access.

### Dispatch-authorization governance

Fullsend `/fs-*` command authorization via the `owners_file` provider is
configured by the `OWNERS` file at the repo root plus the fullsend config
layer - and since PR #45 that layer is fleet-managed. The two config files
are rendered by `fullsend repos install` from the
[`hybridx/fullsend-fleet`](https://github.com/hybridx/fullsend-fleet)
manifest (`repos.yaml` + `preset.yaml`, both in that repo), so hand
edits to either are lost on the next re-render - but only
`.fullsend/config.yaml` carries a "do not edit this file directly;
changes will be overwritten" header; `.fullsend/config.base.yaml`
carries a layering-description header with no such warning.
Per-field fallthrough for the effective config:
repo overlay -> preset -> compiled-in fullsend defaults. Changes to any
of these follow the review-gated process below (full governance record:
`docs/BRANCH_PROTECTION.md`):

- `OWNERS` - dispatch-authorization roles (see **Roles** below).
- `.fullsend/config.yaml` - the repo overlay; its `authorization` key
  lists extra sources of permission for triggering agents, checked
  before the GitHub collaborator API. This repo uses:

  ```yaml
  authorization:
      - provider: owners_file
  ```

- `.fullsend/config.base.yaml` - the shared fleet preset, rendered from
  `preset.yaml` in `hybridx/fullsend-fleet`. It carries the agents and
  models, the gateway configuration, and `allowed_remote_resources`,
  whose `https://raw.githubusercontent.com/hybridx/fullsend-fleet/`
  entry trusts that repo's `main` branch for per-run remote agent/skill
  fetches (union semantics - it adds to, not replaces, the built-in
  allowlist).

- **Roles**: `approvers` get write-equivalent access (every slash command
  and custom agent); `reviewers` get triage-equivalent access
  (`/fs-triage`, `/fs-review`, and triage/review-role custom agents). A
  user not listed falls through to the GitHub collaborator API, and OWNERS
  can only raise a role above the collaborator-API level - never lower it.
- **Current model**: single maintainer (`hybridx`) holds both roles. That
  is a deliberate single-maintainer model for a personal repo, stated here
  so it is a decision rather than an accident. Adding a second maintainer
  or splitting the roles follows the change process below; nothing
  requires both roles to be held by the same person.
- **Changing the authorization surface is review-gated**: any PR that
  touches `OWNERS`, the `authorization:` key of
  `.fullsend/config.yaml`, `.fullsend/config.base.yaml`, or the fleet
  manifest/preset where it affects this repo's effective
  `authorization`, `allowed_remote_resources`, models, gateway,
  `roles`, or `tracker.github.allowed_targets` must
  reference this governance, wait for the `dispatch / Review` run to
  complete with an approving verdict, and carry either an approving
  human review (a GitHub review approval from a human maintainer, not
  the automation bot) or the `requires-manual-review` label resolved
  before merge. Never self-merge such a change silently: a merged
  self-authored PR can add approvers on this public repo. Fleet-layer
  changes reach this repo only via a `fullsend repos install` re-render
  PR that states what it renders and what changed in the effective
  config - the fleet repo is maintained by the same sole maintainer and
  treated as inside that trust boundary, but that does not bypass this
  gate. Note the limit of this gate, though: the
  `requires-manual-review` route can be driven end-to-end by the PR
  author (findings fixed, bot re-review approves and clears the label),
  so in the single-maintainer model that route is the accepted norm -
  the guarantee is visibility (the review run and its verdict on the
  PR), not a human sign-off. See `docs/BRANCH_PROTECTION.md` for the
  full discussion, including the fleet layer and trust posture.
- **Verified semantics**: checked against fullsend's owners-file and
  config-reference docs. The full record (collaborator-API fall-through,
  the fail-open parse edge, trusted-ref reads, the `/fs-fix-stop`
  exception, and shape limits) lives in the "Verified semantics of the
  owners_file provider" section of `docs/BRANCH_PROTECTION.md` - keep it
  updated there rather than duplicating the caveats here.

## Troubleshooting

### Can't Connect to Server
```bash
# Full diagnostics
./scripts/test-connectivity.sh

# Test SSH directly
ssh gym

# Check Ansible inventory
ansible-config view

# Debug connection
ansible gym-server -m ping -vvv
```

### Website Not Loading
```bash
# Check if Apache is running
ansible gym-server -m shell -a "systemctl status httpd"

# Restart Apache
ansible gym-server -m systemd -a "name=httpd state=restarted"

# Check file permissions
ansible gym-server -m shell -a "ls -la /var/www/html/"
```

### Deployment Fails
```bash
# Check if website/index.html exists locally
ls -la website/index.html

# Check server disk space
ansible gym-server -m shell -a "df -h"

# Check error logs
ansible gym-server -m shell -a "tail -20 /var/log/httpd/error_log"
```

## Performance Testing

```bash
# Deploy load-testing tools to the server and run the full suite
./scripts/run-performance-tests.sh

# Run only local load tests against the deployed site
./scripts/local-performance-test.sh

# Monitor resource usage during a test run
./scripts/monitor-resources.sh 300
```

See `docs/PERFORMANCE_BASELINE_REPORT.md` and `docs/SCALING_RECOMMENDATIONS.md` for historical results and scaling guidance.

## Real-World Examples

### Personal Blog Setup
```bash
# 1. Replace website/index.html with your content
vim website/index.html

# 2. Deploy
ansible-playbook playbooks/deploy-local.yml

# 3. Update regularly
ansible-playbook playbooks/deploy-local-quick.yml
```

### Team Website with Git Workflow
```bash
# 1. Set up Git repository
git init
git add website/index.html
git commit -m "Initial website"
git remote add origin https://github.com/team/website.git
git push -u origin main

# 2. Configure deployment
# Edit inventory.yml with your repo URL

# 3. Deploy
ansible-playbook playbooks/deploy-website.yml

# 4. Team workflow
# Team members push to Git, then anyone can deploy:
ansible-playbook playbooks/deploy-website.yml
```

### Backup Before Major Changes
```bash
# Before big updates
ansible-playbook playbooks/backup.yml

# Make your changes
vim website/index.html

# Deploy
ansible-playbook playbooks/deploy-local.yml

# If something breaks, restore:
ansible-playbook playbooks/rollback.yml
```

## Tips for Success

1. **Start Simple**: Deploy a basic HTML file first, then add complexity
2. **Test Changes**: Always test in a browser after deployment
3. **Use Backups**: Create backups before major changes
4. **Monitor Logs**: Check logs if something doesn't work
5. **Keep It Updated**: Regularly update your content

## System Requirements

- **Control Machine**: Any computer with Ansible and SSH
- **Target Server**: Linux server with Apache installed
- **SSH Access**: Key-based authentication to the server
- **Disk Space**: Minimal (website files + backups)

## Security Notes

- Uses SSH key authentication (no passwords)
- Creates backups before destructive operations
- Sets proper file permissions (apache:apache for static files, gymapp:gymapp for the app)
- Runs in isolated container environment
- The Gym Tracker app runs as its own unprivileged `gymapp` system user (not `apache`, not `root`)
- Admin password is hashed (never stored in plaintext) and only ever printed to your terminal once, on first deploy - it is never committed to git or written into any file in this repo

## Support

- **Test your setup**: Run `./scripts/run-tests.sh`
- **Check logs**: Look in `/var/log/httpd/` on the server
- **Documentation**: See `README.md` and `docs/` in this repository
- **Emergency**: Use `ansible-playbook playbooks/rollback.yml`

## License

This is a personal project template. Use it however you like.

---

**Quick Reference**:
- Deploy: `ansible-playbook playbooks/deploy-local.yml`
- Test: `./scripts/run-tests.sh quick`
- Backup: `ansible-playbook playbooks/backup.yml`
- Rollback: `ansible-playbook playbooks/rollback.yml`
- Website: http://192.168.1.11

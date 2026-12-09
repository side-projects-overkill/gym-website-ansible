# Branch protection: the `dispatch / Review` gate on `main`

Merges to `main` deploy straight to the live gym-server, so `main` is supposed
to be gated on the fullsend review check (`dispatch / Review` from
`.github/workflows/fullsend.yaml`) in addition to the Tests checks. This page
records the current, verified state of that gate and how to re-verify it
without admin access. It also records the governance for the `OWNERS`
dispatch-authorization file and the fleet-rendered fullsend configuration
(see
[dispatch-authorization governance](#dispatch-authorization-governance)
below), which protects the same merge path.

## Verified state

**As of 2026-12-03 (re-verified), `dispatch / Review` is NOT configured as a
required status check on `main`** - the merge rule in AGENTS.md's CI Contract
is advisory only.

Evidence, gathered without admin access (methods below):

- `gh api repos/side-projects-overkill/gym-website-ansible/branches/main`
  reports `"protected": false` (2026-12-03). The `protected` flag is
  readable without admin access and reflects classic branch protection, so
  no classic branch-protection settings - required status checks included -
  exist on `main`.
- `gh api repos/side-projects-overkill/gym-website-ansible/rules/branches/main`
  returns `[]` - no rules of any kind (including required-status-check
  rules) apply to `main`, regardless of whether they originate from a
  repository or organization ruleset.
- `gh api repos/side-projects-overkill/gym-website-ansible/rulesets` returns
  `[]` - no repository-level ruleset enforcement exists. Organization-level
  rulesets applied to the repo are not reliably included in this listing for
  a non-admin token, so this alone does not fully exclude ruleset-based
  enforcement - the branch-rules listing above is what rules that out.

Together the first two checks are conclusive: `main` carries no branch
protection of any kind (neither classic branch protection nor ruleset
rules), so no status check - `dispatch / Review` or otherwise - is required
on `main`.

Earlier verification (2026-11-30, before the `protected`-flag probe was
known to be readable): an open PR whose `dispatch / Review` run was in
progress reported `mergeable: MERGEABLE` / `mergeStateStatus: UNSTABLE`.
GitHub answers `BLOCKED` when a required check is pending or failing, so
the review check could not be required then either. The classic
branch-protection API (`gh api repos/.../branches/main/protection`) returns
403 for the automation token, which is why that behavioral probe was
needed - see step 1 below for the simpler check that now replaces it.

Issue #6 (closed via PR #7, which landed only the docs half) and issue #8
track this gap.

## How to verify the gate without admin access

1. Branch `protected` flag (readable without admin) - one command settles
   classic branch protection:

   ```bash
   gh api repos/side-projects-overkill/gym-website-ansible/branches/main \
     --jq .protected
   ```

   `false` means no classic branch protection - required status checks
   included - applies to `main`. `true` means classic protection exists;
   use steps 3 and 5 to learn its required checks without and with admin
   access.

2. Branch rules (readable without admin) - returns every rule applying to
   `main` regardless of source, so this is the strongest non-admin check
   for ruleset-based enforcement:

   ```bash
   gh api repos/side-projects-overkill/gym-website-ansible/rules/branches/main
   ```

   Look for a required-status-check rule containing `dispatch / Review`.
   An empty list (`[]`) means no ruleset-based enforcement of any kind
   applies to the branch.

   Steps 1 and 2 together are conclusive: `protected: false` plus an empty
   rules list means no branch protection of any kind applies to `main`, so
   nothing can be requiring `dispatch / Review`.

3. Behavioral probe (only needed when step 1 reports `protected: true` and
   no admin access is available): find an open PR whose `dispatch / Review`
   run is queued or in progress (any fullsend-dispatched PR mid-review
   qualifies), then:

   ```bash
   gh pr view <number> --json mergeable,mergeStateStatus
   ```

   - `BLOCKED` → a required check is pending or failing; if the only
     incomplete check is `dispatch / Review`, the gate is configured.
   - `UNSTABLE` or `MERGEABLE` while the review run is pending → the
     review check is NOT required.
   - `UNKNOWN` (either field) → GitHub is still recomputing mergeability,
     which happens transiently after a push or base-branch change. Wait a
     few seconds and re-poll until the computation finishes.

4. Repository rulesets (readable without admin):

   ```bash
   gh api repos/side-projects-overkill/gym-website-ansible/rulesets
   ```

   An empty list rules out repository-level ruleset enforcement.
   Organization-level rulesets are not reliably included here for a
   non-admin token - use step 2 for that.

5. With admin access, the authoritative check:

   ```bash
   gh api repos/side-projects-overkill/gym-website-ansible/branches/main/protection
   ```

   Look for `dispatch / Review` under `required_status_checks`.

## Check success is not approval

A green `dispatch / Review` check only means the review completed - it does
not mean the review approved the PR. The fullsend review agent leaves
comment verdicts and applies the `requires-manual-review` label when a human
must look at the change (e.g. protected-path files like `AGENTS.md`). A
completed check passes even on a comment verdict, so a required check alone
cannot enforce approval. The rule is therefore stated as the required end
state, mirroring AGENTS.md: do not merge unless the `dispatch / Review` run
has completed and produced a verdict - a run that is queued, in progress,
failed, skipped, or never dispatched has not. GitHub counts a skipped check
run as satisfying a required status check, so this gap persists even once
the check is configured as required; the verdict, not the check state, is
what gates the merge. An approving verdict is an explicit approve /
ready-to-merge verdict from the fullsend review agent's review - a comment
or request-changes verdict, or a review with no verdict, is not approval.

Therefore, mirroring AGENTS.md's CI Contract: do not merge a PR to
`main` while it carries the `requires-manual-review` label. First either
resolve the review findings (and get a re-review that approves / clears the
label) or record an approving human review on the PR (a GitHub review
approval from a human maintainer, not the automation bot - not just the
passing check).

## Outstanding maintainer step

Configuring the required check is a repo-settings change that cannot be made
from a PR (the automation token has no admin access):

1. Go to **Settings → Branches** (or **Settings → Rules → Rulesets**) on
   `side-projects-overkill/gym-website-ansible`.
2. For `main`, add **required status checks** covering the Tests checks and
   `dispatch / Review` (the exact check name to search for in the picker).
3. Also require review approvals on `main` and dismiss stale pull request
   approvals when new commits are pushed (both are branch-protection
   settings). Bot approvals have no setting that auto-dismisses or excludes
   them from counting toward required reviews - they must be dismissed
   manually, or excluded via automation the repo would need to add, so the
   gate cannot be satisfied by the automation bot account itself.
4. Once steps 2 and 3 are both done: remove the branch-protection clause of
   the "advisory only" hedge from AGENTS.md's CI Contract paragraph (the
   verdict and label conditions stay advisory even then - see "Check success
   is not approval" above), note the enforced state in README's CI section,
   and update this page's "Verified state" above.

Ongoing validation (from issue #6): over the next 5 PRs merged to `main`,
none merges while its `dispatch / Review` run is queued or in progress.

Ongoing validation (from issue #19): over the next 3 agent-authored PRs that
carry `requires-manual-review` at review time, none merges until the label
is cleared (findings resolved / re-review approves) or a human approval
review is recorded on the PR.

## Dispatch-authorization governance

`/fs-*` dispatch commands are authorized per-repo by the `owners_file`
provider, selected by the `authorization:` key in `.fullsend/config.yaml`
and backed by the `OWNERS` file at the repo root. Any merged PR can amend
`OWNERS` to add approvers on this public repo, and merges to `main` deploy
to the live gym-server - so this section records the governance for that
file. It exists because the review of PR #35 (which introduced `OWNERS`
and the `authorization` block) flagged the self-supplied authorization
structure with no documented change process; see issue #39. PR #45 later
moved the fullsend config files to the fleet-managed layer below, and this
section now covers that layer too (see issue #46).

### Where the effective fullsend config comes from (fleet layer)

Since PR #45, the effective fullsend configuration is rendered from the
external fleet manifest in
[`hybridx/fullsend-fleet`](https://github.com/hybridx/fullsend-fleet) by
`fullsend repos install -f repos.yaml` (both the manifest `repos.yaml` and
the preset `preset.yaml` it points at live in that repo, not this one):

- `.fullsend/config.yaml` - the repo overlay, rendered from this repo's
  entry in the fleet manifest (`github.repos`). It currently holds only
  the `authorization:` block selecting the `owners_file` provider and the
  `runtime`.
- `.fullsend/config.base.yaml` - the shared fleet preset, rendered from
  `preset.yaml` in the fleet repo. It carries the agents and their models,
  the gateway configuration, and `allowed_remote_resources`.

Both files are rendered output, so hand edits to either are lost on
the next re-render - but only `.fullsend/config.yaml` says so
explicitly: it carries a "managed by 'fullsend repos'... Do not edit
this file directly; changes will be overwritten." header.
`.fullsend/config.base.yaml` instead carries a layering-description
header ("Shared fullsend fleet baseline. / Layered under each fleet
repo's `.fullsend/config.yaml`...") with no do-not-edit or overwrite
warning - do not rely on the header to spot the hazard. Per-field
fallthrough when resolving the effective config:
repo overlay (`.fullsend/config.yaml`) -> shared preset
(`.fullsend/config.base.yaml`) -> compiled-in fullsend defaults.

The preset's `allowed_remote_resources` entry
(`https://raw.githubusercontent.com/hybridx/fullsend-fleet/`) widens the
built-in remote-resource allowlist to permit remote agents and skills
sourced from the fleet repo, fetched per-run by consumers. Trusting that
prefix means trusting the fleet repo's `main` branch at fetch time -
anyone with write access there can change what runs here. The entry uses
union semantics (it merges with the fullsend-ai code defaults, it does
not replace them).

### Fleet trust posture

The fleet repo (`hybridx/fullsend-fleet`) is maintained by the same sole
maintainer as this repo and is treated as inside that maintainer's trust
boundary - a deliberate posture, recorded here so it is a decision rather
than an accident (mirroring the single-maintainer model above). That
posture does not bypass this repo's review gate: a change landed in the
fleet repo only affects this repo when it is re-rendered here, and the
re-render lands as a PR in this repo. Fleet-layer changes that affect
this repo's effective `authorization`, `allowed_remote_resources`,
models, gateway, `roles`, or `tracker.github.allowed_targets` must flow
through a re-render PR that follows the
approval process below - the same gate as a direct edit, one layer up.
If the fleet repo ever gains additional maintainers or its write access
is otherwise widened, revisit this posture and treat the fleet layer as
outside the trust boundary; the approval process below is unchanged
either way.

### Roles and who may hold them

- `approvers` - write-equivalent access: every slash command and custom
  agent registered under `agents:`.
- `reviewers` - triage-equivalent access: `/fs-triage`, `/fs-review`, and
  custom agents whose harness sets `role: triage` or `role: review`; any
  other custom agent still requires `write`.
- A user not listed in `OWNERS` falls through to the GitHub collaborator
  API, and `OWNERS` can only raise a user's role above the
  collaborator-API level - never lower it.

Current model: single maintainer (`hybridx`) holds both roles - a
deliberate single-maintainer model for a personal repo. If that changes
(a second maintainer, or splitting the roles between people), the PR
follows the approval process below; nothing requires both roles to be
held by the same person.

### Approval process for dispatch-authorization changes

Any PR that changes the dispatch-authorization surface - `OWNERS`, the
`authorization:` block of `.fullsend/config.yaml`, `.fullsend/config.base.yaml`,
or a fleet-manifest/preset change that affects this repo's effective
`authorization`, `allowed_remote_resources`, models, gateway, `roles`,
or `tracker.github.allowed_targets` - must:

1. Reference this governance section and state why the role membership,
   provider list, or fleet-rendered configuration is changing.
2. Wait for the `dispatch / Review` run to complete with an approving
   verdict - the same rule as the merge gate above; check completion
   alone is not approval.
3. Carry either an approving human review (a GitHub review approval from
   a human maintainer, not the automation bot) or the
   `requires-manual-review` label resolved before merge (findings
   addressed and a re-review that approves / clears it).

A `fullsend repos install` re-render that updates `.fullsend/config.yaml`
or `.fullsend/config.base.yaml` is a change to this surface: the re-render
PR must state that it is a re-render, which fleet commit it renders, and
what changed in the effective configuration - never an unexplained
out-of-band config diff.

The intent is that a self-merge can never add approvers *silently*: every
route above runs the review agent's findings publicly on the PR, so an
authorization change always leaves a visible review record. Be clear
about the limit of that protection, though: the
`requires-manual-review` route can be driven end-to-end by the PR author
(who holds write access and both OWNERS roles), because the re-review
that resolves the findings and clears the label is produced by the
automation bot, not a human. In the single-maintainer model that route
is the accepted norm - the sole maintainer cannot approve their own PR
on GitHub - so an OWNERS change can merge with no human review of it;
this governance guarantees visibility, not a human sign-off. A human
sign-off on every OWNERS change would require either a second
maintainer (the approving-human-review route) or branch protection on
`main` that requires review approvals (see "Outstanding maintainer
step"); with more than one maintainer, the human-review route becomes
available and is the preferred one for these changes.

### Verified semantics of the owners_file provider

Checked against fullsend's documentation
(`docs/guides/user/owners-file-authorization.md` and
`docs/reference/config-reference.md#authorization` in
fullsend-ai/fullsend, verified 2026-12-07):

- **Fall-through**: a user not found in `OWNERS` falls through to the
  GitHub collaborator API. The `OWNERS` header comment's claim is
  verified correct.
- **Raise-only**: `OWNERS` can raise a user's effective role above the
  collaborator-API level, never lower it.
- **Fail-open edge**: if `OWNERS` or `OWNERS_ALIASES` cannot be parsed, or
  two alias keys differ only by case, the OWNERS check is skipped and
  only the collaborator API decides. This is the fail-open gap flagged in
  the PR #35 review and tracked platform-side in
  fullsend-ai/fullsend#6072 (open at the time of writing); re-check this
  behavior when that issue lands.
- **Trusted ref**: `OWNERS` is read from a trusted ref so PR authors
  cannot add themselves - `pull_request`, `pull_request_target` and
  `pull_request_review` events use the PR's base-branch SHA; all other
  events, including slash commands posted on a PR (`issue_comment`), use
  the default branch. A PR therefore cannot add entries via its own
  diff, but a merged self-authored PR still can - which is why the
  approval process above exists.
- **`/fs-fix-stop` exception**: `/fs-fix-stop` always checks the forge's
  collaborator API (or PR authorship) and does not read `OWNERS`.
- **Shape limits**: only the flat root `approvers`/`reviewers` lists are
  read; Prow `filters:` blocks and per-directory `OWNERS` files are
  ignored. `OWNERS_ALIASES` keys stand for their members (a GitHub login
  equal to an alias key never matches; aliases do not nest).

Ongoing validation (from issue #39): the next PR that touches `OWNERS` or
the `.fullsend/config.yaml` authorization block references this section
and merges only per the approval process above.

Ongoing validation (from issue #46): over the next 3 PRs that touch
`OWNERS`, `.fullsend/config.yaml`, `.fullsend/config.base.yaml`, or the
fleet manifest for this repo, each references this section and follows
the approval process above - including the next `fullsend repos install`
re-render PR, which must land as an explained re-render rather than an
unexplained out-of-band config diff.

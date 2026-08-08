# Nakama Vault Agent Guide

This file is the canonical shared guide for Codex, Claude Code, and every
future coding agent working in this repository. All agents must read and
follow it before changing repository content.

## Authority and roles

- Human Owner: Tobias
- Repository: `OfficialZirex/nakama-vault`
- Default branch: `main`
- Stable roadmap and decisions: `PLAN.md`
- Claude entry point: `CLAUDE.md`
- Working language for documentation, Issues, and Pull Requests: English

The Human Owner decides product direction, priorities, breaking changes,
security or compliance trade-offs, destructive operations, ambiguous business
semantics, release decisions, and every merge.

Agents may inspect and triage Issues, claim startable work, implement scoped
changes, add tests and documentation, create commits, push their own branches,
open Pull Requests, review work authored by another agent, and fix review
feedback when authorized.

Agents must not:

- merge Pull Requests;
- approve code they authored;
- treat a chat message as the only record of an important decision;
- silently make an unresolved product, licensing, or security decision;
- edit files owned by another active Issue;
- broaden an Issue into unrelated work;
- work directly on `main` after the authorized bootstrap commit.

Codex and Claude do not have permanent implementation or review roles. The
agent that authors any commit in a Pull Request cannot independently approve
that Pull Request.

## Product guardrails

Nakama Vault is an unofficial, local-only One Piece Card Game collection,
deck, and reference-value tracker. It is not affiliated with or endorsed by
Bandai, Cardmarket, CardTrader, or another data provider.

The following rules are non-negotiable:

- Do not commit Cardmarket or CardTrader dumps, API responses, real product or
  offer IDs, crosswalk rows, card images, card text, third-party logos,
  personal collection data, backups, SQLite databases, secrets, tokens, or
  `.env` files. Publicly documented schema field names and category constants
  such as Cardmarket category `1621` are allowed.
- Tests, examples, screenshots, and public fixtures must be entirely
  synthetic. Do not disguise copied third-party material as a fixture.
- Never infer that two products are the same printing from name, card number,
  finish, artwork, or price alone. Base, alternate-art, manga, promo, and
  reprint variants remain distinct until an exact mapping is verified.
- Missing mappings and missing quotes stay visible. They must never become a
  plausible-looking `0 EUR` value.
- Monetary values are persisted as integer cents.
- English is the only MVP catalog language.
- The server binds to loopback only. No LAN exposure, public hosting, or
  hosted demo is part of the MVP.
- Provider credentials remain server-side and outside the repository.
- Cardmarket acquisition is a manual file upload in the MVP. Do not add
  `/prices/sync`, scheduled downloads, or another automatic external sync.
- Imports and restores must be fully validated before an atomic database
  transaction begins. A failed operation must leave prior state intact.
- The MIT License covers only original project code and synthetic assets.
- Public M0 reports may contain only method, official source links, inspection
  date, aggregate coverage, error counts, and the gate decision.

If an Issue conflicts with a guardrail, stop and request a Human-Owner
decision in the Issue.

## Locked MVP data rules

The following rules are durable unless Tobias approves a dedicated decision
change:

- Cardmarket category `1621` is the only accepted product category.
- A Cardmarket mapping identifies one exact local printing and one exact
  `idProduct`.
- `external_refs` has no configurable price metric.
- Cardmarket `price_quotes.price_type` is always `trend`.
- `trend-foil` is not used; `finish` is metadata and does not select a price
  field.
- `trend === null` or `trend === 0` means `missing_quote`.
- Negative, non-finite, or values with more than two decimal places are
  invalid.
- A positive valid amount is converted with `Math.round(value * 100)` only
  after checking, within a small numeric tolerance, that cents are integral.
- The importer fixes the currency to EUR and documents that this is an
  external Cardmarket assumption because the source file has no currency.
- Replacing a snapshot with `null` or `0` removes an older quote for that
  product; stale values must not survive.
- Deck entry `section` is exactly `leader`, `main`, or `don`.
- Deck legality is out of scope: no one-Leader, 50-card, 10-DON, four-copy, or
  tournament-legality validation.
- Deck shortages are calculated independently per deck and exact printing;
  collection quantities are not reserved between decks.

## Planned stack

Application code must not begin before the M0 gate in Issue #9 is merged.
Issue #10 establishes this pinned stack:

- Runtime: Node.js `24.19.x`; `.nvmrc` and CI use `24.19.0`
- Package manager: `pnpm@11.16.0`
- One TypeScript package
- Web: React, Vite, React Router
- HTTP: Express 5, same origin in production
- Validation: Zod 4
- Persistence: `node:sqlite`, with the Node minor deliberately pinned
- Tests: `node:test`
- Deployment: none; local process bound to `127.0.0.1`

Do not add an ORM, IndexedDB, Docker configuration, a global state library, a
job queue, or a provider interface with only one implementation.

## Planned architecture boundaries

After Issue #10 creates the application, code belongs in these boundaries:

- `src/shared/`: API contracts and types shared by server and web.
- `src/server/http/`: Express routes, status codes, and HTTP formatting.
- `src/server/services/`: valuation, shortage, backup, restore, and business
  rules.
- `src/server/db/`: `node:sqlite`, migrations, and concrete data access.
- `src/server/imports/`: local catalog and Cardmarket JSON validation and
  normalization.
- `src/web/`: React UI; it accesses persisted data through the local API.
- `test/`: `node:test` tests using synthetic fixtures only.
- `migrations/`: numbered SQL migrations.
- `scripts/`: repository and protocol checks.
- `var/`: ignored per-checkout runtime data.

Presentation layers do not duplicate business calculations. Reuse the native
runtime and existing helpers before adding dependencies. Do not create
speculative abstractions.

If an Issue needs an interface outside its claimed files, record this in the
Issue and wait for approval:

```text
Interface request:
- Required interface:
- Owning module:
- Reason:
- Compatibility impact:
```

## Sources of truth

1. `AGENTS.md` defines the canonical operating rules.
2. `CLAUDE.md` points Claude to this guide and must not diverge from it.
3. A GitHub Issue records scope, dependencies, acceptance criteria, claim,
   ownership, assumptions, and blockers.
4. A Pull Request records the actual diff, tests, commits, review history,
   assumptions, and residual risks.
5. `PLAN.md` records only the stable roadmap, durable decisions, gate links,
   and deliberately excluded behavior with unblock conditions.
6. ADRs and project specifications record lasting product and architecture
   decisions.

Chat is not a source of truth. Copy every decision that affects later work to
the linked Issue, Pull Request, ADR, or `PLAN.md`.

`PLAN.md` never contains live claims, active file ownership, or transient
agent status. Feature Pull Requests do not edit it. Only a specifically scoped
roadmap or decision change may edit `PLAN.md`.

## Issue selection and startability

Every repository change after bootstrap starts from an open GitHub Issue.
Exceptions are limited to a pure review, read-only investigation, local-only
diagnostic, or an explicit Human-Owner maintenance request.

Before claiming an Issue, verify all of the following:

- For Issues #2-#35, Issue #1 is merged. Issue #1 is the one protocol-gate
  exception and validates this workflow itself.
- For Issues #10-#35, the M0 gate in Issue #9 is merged.
- Every declared dependency is merged; an open predecessor Pull Request is
  not sufficient unless Tobias explicitly permits a stacked PR.
- No unresolved Human-Owner decision blocks the work.
- Required stored data and interfaces actually exist.
- The Issue is open and has no older valid claim.
- Open Pull Request file lists do not overlap the needed files.
- Acceptance criteria can be satisfied without invented data or hidden scope.

If an Issue is not honestly startable, document its blocker and defer it.

## Agent claim and race handling

Agents may claim an Issue carrying `status:ready`. The claim is a GitHub Issue
comment with this exact shape:

```text
Agent-Claim:
Agent-Owner: tobias/codex-18-20260808T180000Z
Branch: codex/feat/18-card-printing-api
Base-SHA: <40-character SHA>
Claimed-At: <ISO-8601>
Status: in-progress
Owned modules:
- src/server/http/cards/
- src/server/services/cards/
- test/cards/
Overlap-Check: <date>; open PR files checked; no overlap.
```

The agent identity describes the concrete session, not merely `codex` or
`claude`. Immediately after posting, reread the Issue comments. If concurrent
valid claims exist, the oldest GitHub timestamp wins. Every later claimant
must post a withdrawal and make no changes.

Valid workflow labels are exactly one of:

- `status:ready`
- `status:in-progress`
- `status:ready-for-review`
- `status:changes-requested`
- `status:blocked`
- `status:blocked-m0`
- `status:done`

Tobias, or a governance agent explicitly authorized by Tobias, changes a
blocked Issue to `status:ready` only after every dependency and gate is merged.
Merging Issue #9 does not make Issues #10-#35 ready in bulk; only individually
startable Issues become ready. Agents remain free to self-claim a ready Issue.
The winning claimant changes the label to `status:in-progress` and applies the
matching `agent:codex` or `agent:claude` visibility label. The branch owner
changes it to `status:ready-for-review`; a reviewer uses
`status:changes-requested` for blockers, and the branch owner restores
`status:ready-for-review` after fixes. Tobias sets `status:done` only after the
completing PR is merged. An `agent:*` label is a visibility hint, never the
ownership source of truth.

A blocked claim does not release files. The current owner may release an
unused or abandoned claim only by posting:

```text
Agent-Release:
Agent-Owner: <current owner>
Claimed-At: <original ISO-8601 timestamp>
Released-At: <ISO-8601>
Branch-State: <no changes|pushed at 40-character SHA>
Released modules:
- <exact file or module>
Reason: <concise reason>
```

A valid release invalidates the referenced old claim. Governance removes its
`agent:*` label and sets `status:ready` only if the Issue remains independently
startable; otherwise it sets the applicable blocked status. A released claim
does not participate in later timestamp races.

Unpushed work is never handed over. A direct transfer requires the old owner
to push all retained work, Tobias to authorize it in the Issue, and this block:

```text
Agent-Handover:
From: <old concrete agent ID>
To: <new concrete agent ID>
Branch: <branch>
Head: <40-character SHA>
Owned modules:
- <exact file or module>
Authorized-By: Tobias
```

A valid handover invalidates the old claim, reserves the Issue for `To`, and
switches the `agent:*` label. The new owner then posts a fresh replacement
Agent Claim and repeats the overlap checks. This replacement claim is the only
claim allowed while the Issue already has `status:in-progress`; the invalidated
old timestamp no longer wins a race. If an agent is unavailable, only Tobias
may invalidate its stale claim with an explicit Human-Claim-Release comment.

## File and module ownership

One active Issue and one branch own a file or module at a time.

- Edit only paths listed under `Owned modules`.
- Add a clearly related new path to the claim before editing it.
- Do not mix unrelated cleanup, formatting, dependency upgrades, or
  refactoring into feature work.
- Shared hotspots such as `package.json`, the lockfile, migrations, CI,
  central routers, and shared contracts must be named explicitly.
- Before every commit, compare `git diff --name-only` and
  `git diff --cached --name-only` with the claim.
- Before opening or updating a Pull Request, inspect open Pull Request file
  lists again.
- On overlap, stop until the first change is merged, ownership is released, or
  Tobias explicitly authorizes the overlap.

## Local isolation

Agents never work simultaneously in the same working directory. The standard
checkouts are:

```text
C:\Users\Tobias\Documents\Codex\nakama-vault-codex
C:\Users\Tobias\Documents\Codex\nakama-vault-claude
C:\Users\Tobias\Documents\Codex\nakama-vault-run
```

- Codex development port: `3211`
- Claude development port: `3212`
- Operational local port: `3210`

Each checkout has independent ignored `.env`, `var/`, SQLite, cache, and
temporary paths. Review checkouts contain no provider credentials or personal
data. Only `nakama-vault-run` is used as the operational instance.

## Git workflow

New work happens on a feature or fix branch, never directly on `main`.

```text
codex/feat/<issue>-<short-name>
codex/fix/<issue>-<short-name>
claude/feat/<issue>-<short-name>
claude/fix/<issue>-<short-name>
```

Start new work with:

```bash
git fetch --prune origin
git switch main
git pull --ff-only
git switch -c <branch>
```

Refresh an existing feature branch with:

```bash
git fetch --prune origin
git rebase origin/main
```

Only the branch owner may rebase or rewrite it. Rebase only with a clean work
tree and push a rebased branch with `git push --force-with-lease`. Never use
`git push --force`, never overwrite another agent's branch, and never use
`git reset --hard` without Tobias explicitly approving the exact operation.

Use small thematic commits with `feat:`, `fix:`, `test:`, `docs:`,
`refactor:`, or `chore:` prefixes.

## Agent commit identity

Every agent commit ends in one contiguous trailer block:

```text
Human-Owner: Tobias
Agent-Author: tobias/<agent-instance>
Agent-Issue: #<issue-number>
```

Do not put a blank line inside the trailer block. An explicitly authorized
maintenance exception uses `Agent-Issue: none`, and its body explains why an
Issue did not exist or was inappropriate. Never amend or impersonate another
agent's commit identity.

## Implementation rules

Before editing, trace the real data flow, inspect callers of shared functions,
verify the owning layer, and reuse existing contracts. Fix a shared root cause
when an Issue describes a symptom.

Do not silently add behavior, change public semantics, create fallback values
that look real, downgrade an error into success, suppress partial failure, or
turn absent data into a positive result.

For Cardmarket imports specifically:

- request body limit is 10 MiB;
- use `JSON.parse` for the whole current-size file;
- validate top-level metadata with Zod and rows individually with a small
  schema;
- collect no more than 20 detailed row errors before aborting;
- ignore unknown extra fields but reject missing or wrongly typed required
  fields;
- begin the SQLite transaction only after full validation;
- product imports accept only category `1621`;
- price imports accept only category `1621` and IDs present in the local
  Cardmarket product catalog, report unknown IDs, and atomically replace the
  previous Cardmarket quote snapshot without touching collection, deck, or
  manual mapping data.

## Quality gate

Until Issue #10 establishes application commands, bootstrap and documentation
work must run at least:

```bash
git diff --check
git status --short
```

It must also manually verify Markdown links, changed-file scope, ignored data
boundaries, commit trailers, and absence of secrets or private data.

After Issue #10, every Pull Request must run the repository-defined focused
tests and full quality command. The intended command surface is:

```bash
pnpm install --frozen-lockfile
pnpm test
pnpm format:check
pnpm lint
pnpm typecheck
pnpm build
pnpm check:repo
pnpm check
git diff --check
```

Issue #10 owns the exact scripts; do not invent a passing result before those
scripts exist. A failing required check blocks review. Bug fixes add a
regression test whenever feasible. Tests prove behavior and use synthetic
data. If a check cannot run, report the exact environmental reason and never
call it passed.

## Pull Requests

Open Pull Requests as Draft. Before requesting review:

1. Rebase onto current `origin/main`.
2. Run the complete quality gate again.
3. Push the final branch, using `--force-with-lease` only after a rebase.
4. Update the Issue claim and PR body to `ready-for-review`.
5. Mark the PR ready.

Every PR records what and why, `Closes #<issue>`, the complete claim, affected
paths, overlap check, focused and full test evidence, exact commit hashes and
agent identity, breaking-change status, assumptions, risks, checklist, and
requested independent reviewer. Keep the body current after every fix.

## Independent review and self-review protection

Before reviewing, inspect every commit trailer. `Reviewer-Agent` must not
match any `Agent-Author` in the Pull Request. If it does, post:

```text
Self-review blocked: Reviewer-Agent <id> is Agent-Author in this PR.
```

Because Codex, Claude, and Tobias currently use the same GitHub account,
independence is an organizational audit protocol, not a GitHub-enforced
identity boundary. Formal required approvals are disabled. The independent
agent posts this exact PR comment:

```text
Reviewer-Agent: tobias/claude-review-18-20260808T190000Z
Reviewer-Human-Owner: Tobias
Reviewed-Head: <40-character SHA>
Reviewed-Base: <40-character SHA>
Self-review-check: passed

Conclusion: Approve|Changes requested
```

Every new commit, rebase, or changed base invalidates the review. Review the
new exact head and base. Blocking findings identify severity, concrete failure,
path or flow, required correction, and expected regression test. Explicitly
label improvements that do not block merge as `non-blocking`.

## Review-fix cycle

The branch owner normally fixes feedback in a separate fix commit, reruns the
full quality gate, pushes, updates the PR evidence, and requests a fresh
review. Another agent may edit the branch only with explicit branch-owner or
Human-Owner authorization. That contributor uses their own trailer and can no
longer approve the PR; a third uninvolved agent must review the new head.

## Human merge

Only Tobias decides and performs a merge. Before merging, Tobias posts:

```text
Human-Merge-Authorization:
Human-Owner: Tobias
Authorized-Head: <reviewed 40-character SHA>
Authorized-Base: <reviewed 40-character SHA>
Decision: merge
```

The authorized SHAs must equal the latest independently reviewed head and the
current `origin/main`. `Reviewed-Base` is the result of
`git rev-parse origin/main` after the final rebase. If `main` changes before
merge, rebase, retest, and review again. The repository uses only **Create a
merge commit** so reviewed commit SHAs and trailers remain visible. Squash,
rebase merge, auto-merge, and linear-history requirements are disabled. Head
branches are deleted after merge.

After Issue #15 creates passing checks on `main`, branch protection requires
exactly `protocol` and `quality` with strict up-to-date-branch enforcement:

```json
{
  "strict": true,
  "contexts": ["protocol", "quality"]
}
```

GitHub cannot technically distinguish the Human Owner and the two agents while
they share `OfficialZirex`; the authorization block is therefore an audit
record. Separate accounts or narrowly scoped app identities are required
before formal required approvals can represent genuine identity separation.

## Secrets and local data

Never commit any of the following:

```text
.env
.env.*
tokens.json
credentials.json
*.db
*.sqlite
*.sqlite3
var/
output/
tmp/
temp/
cache/
provider dumps or responses
real crosswalks or identifiers
personal collection or backup data
```

Secrets stay in ignored local configuration. Never place them in Issues, PRs,
logs, prompts, screenshots, or tests. Test credentials must be obviously
synthetic. If a sensitive value appears locally, scan against an ignored local
denylist; never commit the denylist.

## Human escalation

Stop and request a Human-Owner decision when acceptance criteria permit
materially different semantics, a breaking or destructive change is needed,
active ownership overlaps, an external interface is unapproved, required data
is not persisted, a dependency is unmerged, rights/security/privacy behavior
would change, or required external access is unavailable.

Do not escalate questions that code, tests, existing decisions, or repository
conventions answer safely.

## Definition of done

An Issue is done only when its scope and acceptance criteria are met; only
claimed files changed; focused and complete checks pass; secret and private
data checks are clean; commits and trailers are accurate; the final branch is
current and pushed; PR evidence is complete; the exact final head received an
independent review; all blockers were fixed and re-reviewed; residual risks
are documented; and Tobias merged the PR.

Opening a PR is not completion. Passing tests is not completion. An agent
review is not completion. The Human-Owner merge is the terminal state.

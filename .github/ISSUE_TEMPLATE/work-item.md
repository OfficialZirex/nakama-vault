---
name: Work item
about: A scoped implementation, research, decision, or documentation task
title: ""
labels: ""
assignees: ""
---

## Goal

Describe the observable user outcome or architectural result.

## Startability Check

- [ ] For Issues #2-#35, Issue #1 is merged; Issue #1 is the protocol-gate
      exception.
- [ ] For Issues #10-#35, the M0 gate in Issue #9 is merged.
- [ ] Every dependency listed below is merged.
- [ ] The Issue has `status:ready`; no conflicting `agent:*` visibility label
      or older valid Agent Claim exists.
- [ ] No unresolved Human-Owner decision blocks this work.
- [ ] Required persisted data and interfaces actually exist.
- [ ] Open Pull Request file lists were checked for overlap.
- [ ] The acceptance criteria can be met without invented data or hidden
      scope.

If any applicable item is false, record the exact blocker and do not claim the
Issue.

## Scope

- Exact behavior or evidence to add.
- Existing service, contract, or source to reuse.
- Exact module boundaries.

## Acceptance Criteria

- [ ] Observable criterion.
- [ ] Empty, missing-data, validation, and failure states are covered.
- [ ] Identity and version fields needed to distinguish exact printings remain
      visible.
- [ ] Focused checks pass.
- [ ] The complete repository quality gate passes.

## Dependencies

- Depends on #...
- Each dependency must be merged, not merely represented by an open PR.

## Out of Scope

- Behavior that must not be added.
- Related future work.

## Human Decisions

- None.

## Public Repository Guardrail

- [ ] Only synthetic data and assets are committed.
- [ ] No provider dumps or responses, real product/offer IDs or crosswalk
      rows, card images, or card text are committed. Publicly documented
      schema fields and category constants are allowed.
- [ ] No secrets, personal collection data, backups, or local databases are
      committed.
- [ ] Any M0 report contains only method, official links, inspection date,
      aggregate results, error count, and gate decision.

## Agent Claim

Do not edit this Issue body to claim work. An agent with a concrete session ID
must post exactly one current claim as an Issue comment and then reread all
comments. The oldest valid GitHub timestamp wins a concurrent claim race.

```text
Agent-Claim:
Agent-Owner: tobias/<agent>-<issue>-<UTC timestamp>
Branch: <agent>/feat/<issue>-<short-name>
Base-SHA: <40-character SHA>
Claimed-At: <ISO-8601>
Status: in-progress
Owned modules:
- <exact file or module>
Overlap-Check: <date>; open PR files checked; no overlap.
```

## Summary

- What changed:
- Why:
- User or developer impact:

## Linked Issue

Closes #

## Agent Claim

```text
Agent-Claim:
Agent-Owner:
Branch:
Base-SHA:
Claimed-At:
Status: ready-for-review
Owned modules:
-
Overlap-Check:
```

## Affected Files and Modules

-

## Assumptions and Scope Boundaries

-

## Test Evidence

Focused:

```text
<FOCUSED_COMMAND>
<RESULT — do not call an unexecuted check passed>
```

Full quality gate:

```text
<FULL_COMMAND>
<RESULT — do not call an unexecuted check passed>
```

Additional checks:

```text
git diff --check
<RESULT>
<SECRET_AND_PRIVATE_DATA_CHECK>
<RESULT>
```

## Final Head and Base

```text
Head: <40-character SHA>
Base: <40-character SHA>
```

## Agent Identity

```text
Feature commits:
Fix commits:
Human-Owner: Tobias
Agent-Author:
Agent-Issue:
```

## Breaking Changes

- [ ] None
- [ ] Yes, described below and approved by Tobias

Details:

## Residual Risks

-

## Checklist

- [ ] Only claimed files changed.
- [ ] No unrelated refactoring or formatting was mixed in.
- [ ] Open PR file lists were checked immediately before opening this PR.
- [ ] No secrets, provider material, or private data are committed.
- [ ] Required validation, accessibility, and error behavior are preserved.
- [ ] Focused checks passed.
- [ ] The complete quality gate passed.
- [ ] The branch was rebased on current `origin/main`, retested, and pushed.
- [ ] Commit trailers are complete and use the real agent identity.
- [ ] `PLAN.md` was not changed by this feature PR.
- [ ] The PR is ready, not Draft, before independent review begins.

## Requested Independent Reviewer

```text
Reviewer-Agent: tobias/<other-agent>-review-<issue>-<UTC timestamp>
Reviewer-Human-Owner: Tobias
```

The reviewer must inspect every commit trailer and post the following as a PR
comment. A new commit, rebase, or changed base invalidates the review.

```text
Reviewer-Agent:
Reviewer-Human-Owner: Tobias
Reviewed-Head: <40-character SHA>
Reviewed-Base: <40-character SHA>
Self-review-check: passed|blocked

Conclusion: Approve|Changes requested
```

## Human Merge Authorization

Only Tobias may post this after an independent approval of the exact current
head and base and then perform the merge:

```text
Human-Merge-Authorization:
Human-Owner: Tobias
Authorized-Head: <reviewed 40-character SHA>
Authorized-Base: <reviewed 40-character SHA>
Decision: merge
```

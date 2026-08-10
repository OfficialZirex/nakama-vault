# Collaboration Protocol Validation

This documentation-only change is the test vehicle for Issue #1. It validates
the GitHub collaboration path before product code or data research begins.
`AGENTS.md` remains the canonical protocol; this file does not redefine it.

## Evidence location

Live status and audit evidence belong in GitHub:

- Issue #1 contains the winning timestamped Agent Claim and file ownership.
- The linked Pull Request contains the exact diff, checks, commits, review,
  fixes if needed, and Human-Merge-Authorization.
- The repository history preserves the reviewed commits and final merge
  commit.

This file intentionally contains no live status fields that would become stale.

## Validation path

The protocol passes only when the GitHub record demonstrates all of these
steps:

1. An implementation agent claims Issue #1 from an isolated checkout and
   records its concrete agent ID, branch, base SHA, timestamp, owned path, and
   overlap check.
2. Only this file changes on the claimed feature branch.
3. The implementation commit carries the required Human-Owner, Agent-Author,
   and Agent-Issue trailers.
4. A Draft Pull Request records the real checks and is rebased onto current
   `origin/main` before it becomes ready for review.
5. An agent who authored no commit reviews the exact final head and base and
   posts the structured review block.
6. Any real blocker is corrected in a separate fix commit and the new head is
   reviewed again. No defect is introduced merely to exercise the loop.
7. Tobias authorizes the exact reviewed head and base, creates a merge commit,
   and GitHub deletes the feature branch.

## Boundaries

- No application code, dependency, provider call, card content, or personal
  data belongs in this validation.
- Passing this exercise unlocks M0 research only; it does not approve the data
  route or unlock application Issues #10-#35.
- Codex, Claude, and Tobias currently share one GitHub account. Commit trailers
  and structured comments form an organizational audit trail, not a
  GitHub-enforced identity boundary.

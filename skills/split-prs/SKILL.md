---
name: split-prs
description: Plan how to divide planned or existing work into pull requests. Use when deciding what to ship together, splitting a large branch or PR, or arranging a PR stack.
---

# Split PRs

Divide work into changes a reviewer can accept, defer, or revert independently. Keep each behavior with its regression tests, separate unrelated cleanup, and flag unresolved product decisions.

## 1. Identify candidate slices

- **For planned work:** Break the goal into the smallest user-visible or contract-complete increments.
- **For an existing branch or diff:** Inventory the changed files and hunks against the target base, then group them by independent behavior and its tests—not by file type.

## 2. Separate three kinds of dependency

Trace callers and contracts against the intended base. For each plausible dependency, test whether either change can land first:

- **Code dependency (can each work on its own?):** If both can, branch them from their common base. Stack a consumer on a provider only when it needs the provider's code in its checkout, and name the dependency. Consumers of the same prerequisite can be siblings. If neither order leaves a working state, keep them together or introduce a small intermediate change that supports both versions.
- **Edit collision (will files conflict?):** Shared files can require merge coordination without creating a code dependency. For generated baselines, refresh from the new head after each landing and verify earlier fixes survive.
- **Rollout order (when does each reach users?):** A client and server can merge cleanly in either order while only one deployment order works. Check what deploys automatically, whether the old client handles the new response, and what must keep working during rollback. For irreversible data or schema migrations, specify pre-migration backup/recovery and post-deploy verification. A rollout constraint alone needn't dictate branch ancestry.

## 3. Present a checkable plan

For each proposed PR, list:
- **Outcome:** what it changes and why it stands alone.
- **Base & dependencies:** target branch, any stacked parent, and what can run in parallel.
- **Acceptance check:** concrete test, command, or manual verification proving *every* slice (including UI or asset PRs) works on its base.
- **Rollout / combined check** (when crossing a boundary): which versions to test together and when (e.g., exercise the candidate client against the deployed API before merging a change that auto-publishes the client).

Call out the **first useful landing point** and any unresolved product decisions.

## 4. When implementing the split

Isolate concurrent edits, try the proposed order locally, and review each diff against its actual parent. After a parent changes or lands, re-check the child's base, diff, CI, and approvals—a squash merge can leave the parent's changes in the child diff. Report any integration checks you could not run.

## Boundaries

- Planning stops at the plan: do not create branches, cherry-pick, or open PRs unless asked.
- Respect requested bases, draft status, and stopping points.
- Never rewrite or force-push a shared branch without explicit confirmation.

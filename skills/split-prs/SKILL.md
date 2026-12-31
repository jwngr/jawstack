---
name: split-prs
description: Plan how to divide work into pull requests. Use when deciding what to ship together, which changes can proceed independently, or how to arrange a PR stack.
---

# Split PRs

Start with changes a reviewer could accept, defer, or revert independently.
Keep each behavior with its regression tests. Separate unrelated cleanup and
flag unresolved product decisions. Respect requested bases, draft status,
and stopping point. A planning request ends with the plan.

## Try both orders

Trace callers and contracts against the intended base. For each plausible
dependency, try landing either change first. Ask three separate questions.

- **Can each change work on its own?** If both can, branch from their common
  base. Stack a consumer on a provider when the consumer needs the
  provider's changes in its checkout. Name the dependency. Consumers of
  the same prerequisite can be siblings.
  If neither order leaves a working version, keep the pieces together or
  find a useful intermediate change that supports both versions.
- **Will edits collide?** Shared files can require coordination without
  creating a code dependency. For a generated baseline, refresh it from
  the new head after each landing and check that earlier fixes survive.
- **When does each change reach users?** A client and server can merge
  cleanly in either order while only one rollout order works. Check what
  deploys automatically and whether the old client can use the new
  response. Exercise the actual contract before switching traffic.
  A rollout dependency alone needn't dictate branch ancestry. Explain
  what must keep working during rollback.

## Give a plan someone can check

For each PR, give the outcome, base and a concrete acceptance check. Identify
the first useful landing point and what can run in parallel. For changes
that cross a boundary, name the combined check and when to run it. For
example, exercise the candidate client against the deployed API before
merging a change that automatically publishes the client.

When implementing, isolate concurrent edits and review each diff against its
actual parent. Try the proposed order locally in isolation and exercise
the combined behavior. After a parent changes or lands, check the child's
base, diff, CI and approvals again. A squash merge can leave the parent's
changes in the child diff. Report any integration checks you couldn't run.

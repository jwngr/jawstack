---
name: full-send
description: Take a requested change through implementation, verification, review, a pull request, and merge once all required checks and approvals pass. Use when the user explicitly says full send or authorizes merging at the end.
---

# Full Send

Run `full-stop`, follow the PR through CI and review, and merge it once everything required is green.

## Workflow

1. Run `full-stop` to build, verify, review, and open a ready-for-review pull request.
2. Use `babysit-pr` to follow CI and review feedback. Fix valid issues and follow the review reply check below before resolving any thread.
3. Before merging, confirm the PR still matches the request, all required checks and approvals pass, and the review reply check below passes on the current head.
4. Merge using the repository's preferred method. Invoking `full-send` authorizes the merge once these checks pass.
5. Confirm the merge succeeded. If Simmer is installed, reconcile related kernels with what shipped. Mark completed work done and capture worthwhile follow-ups from review.
6. Report the PR link, check results, follow-up work, and review counts. Count each thread once per category and include zero counts. Use this format `Review comments: 3 received, 3 replied to, 3 resolved, 0 outstanding.`

## Review reply check

Invoking `full-send` explicitly authorizes replies to review comments on this PR.

1. Fetch every page of review threads and their replies, including resolved and outdated threads. Check for unanswered follow-ups.
2. For each addressed comment, reply in the original thread explaining what changed and citing the fix commit. If no code changed, explain the decision. Reuse an existing reply that covers the feedback. Add missing replies even on resolved threads.
3. Verify the reply is visible on GitHub before resolving the thread. Never resolve a thread before replying.
4. Immediately before merging, fetch all threads and replies again. Count a thread as outstanding if it is unresolved or lacks a required reply. Do not merge if any are outstanding or verification fails. If new feedback arrived, address it and repeat the check.

## Boundaries

- "Full send" means finish the workflow—it never means skipping project rules, ignoring failing checks, or merging over unresolved review feedback.
- Do not merge if the project requires a human approval that hasn't been given yet.
- If missing permissions, credentials, or an open decision block a safe merge, stop and say exactly what's needed.
- Keep unrelated work untouched and follow the repository's branch and PR rules.

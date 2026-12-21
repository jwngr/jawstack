---
name: full-send
description: Carry an authorized software change through implementation, verification, review, a pull request, and merge after all agreed gates pass. Use when the user explicitly says full send or authorizes end-to-end completion including merge.
---

# Full Send

Run the `full-stop` workflow, then merge the pull request after its gates pass.

## Workflow

1. Follow `full-stop` through a review-ready PR, including its verification and review steps.
2. Use `babysit-pr` to check CI and review feedback. Address valid findings and re-check.
3. Before merging, confirm the PR is still the intended change, required checks are green, and no unresolved material review findings remain.
4. Merge using the repository's preferred method. If merge authorization was not clearly included in the user's request, stop with the PR ready and ask for that authorization.
5. Confirm the merge result and report the PR, checks, and any follow-up required.

## Boundaries

- “Full send” authorizes completing the workflow, not bypassing project rules, failing checks, or unresolved findings.
- Do not merge when the project requires a human approval that has not been given.
- Stop and report a concrete blocker when credentials, permissions, or an unresolved decision prevent safe completion.
- Preserve unrelated work and follow the repository's branch and PR instructions.

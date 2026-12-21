---
name: review
description: Review a pinned code change for correctness, project standards, spec fit, and merge risk. Use when asked to review a branch, pull request, commit range, or work in progress.
---

# Review

Review the diff between the user's chosen base and the current change. If no base is clear, ask which branch, commit, or PR target to use.

## Workflow

1. Pin the comparison point and inspect the complete diff and relevant surrounding code.
2. Find the originating request, specification, and project instructions. If no spec exists, say so and review intended behavior from available context.
3. Look for concrete defects: incorrect behavior, edge cases, data loss, security or authorization gaps, compatibility issues, and missing verification.
4. Check project standards and the change's fit to its requested scope. Do not report issues already reliably caught by required tooling unless the underlying behavior is still concerning.
5. Assess merge risk: blast radius, reversibility, migration or rollout needs, and the areas a reviewer should inspect closely.
6. Report actionable findings first, ordered by severity. For each, give file and location, impact, and a concise reason. Separate findings from questions and lower-confidence concerns.
7. If there are no findings, state that plainly and mention the scope and limits of the review.

## Boundaries

- Review the code as evidence; do not edit it unless asked to fix findings.
- Avoid speculative findings. Explain the concrete scenario that makes each issue matter.
- Use fresh independent reviewers only when available and useful; do not require parallel agents for a sound review.
- Do not treat a clean review as proof that required CI or runtime verification passed.

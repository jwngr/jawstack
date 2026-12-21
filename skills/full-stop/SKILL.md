---
name: full-stop
description: Carry an authorized software change through implementation, verification, review, and a review-ready pull request, then stop before merge. Use when the user asks to finish a change or get it ready for review.
---

# Full Stop

Take the requested change to a review-ready pull request. Do not merge it.

## Workflow

1. **Confirm the outcome.** Identify the requested behavior and observable acceptance criteria from the conversation and project docs. Ask only for missing decisions that materially affect the result.
2. **Inspect the project.** Read its instructions, current branch and status, relevant code, and existing checks. Preserve unrelated user changes.
3. **Plan to the size of the work.** For meaningful design choices, settle affected interfaces and tradeoffs before broad implementation. Keep routine changes moving without unnecessary ceremony.
4. **Implement in small steps.** Follow local conventions and use the project's preferred testing or debugging approach.
5. **Verify.** Run checks required by the project and relevant to the change. Fix failures caused by the work; report unrelated failures clearly.
6. **Review.** Inspect the complete diff against the intended behavior and project standards. Consider regressions, blast radius, reversibility, and rollout concerns. Fix valid findings and repeat relevant checks.
7. **Prepare the PR.** Write a clear title and concise reviewer-focused description. Include motivation, behavior changed, verification, and material risk.
8. **Stop at ready.** Open or update a draft PR unless the user or project asks otherwise. Report its URL, checks, review state, remaining risks, and next step. Do not merge.

## Boundaries

- Follow the repository's instructions for branch names, checks, and PR format.
- Continue through reversible local work without pausing for routine choices.
- Stop before actions requiring authorization that has not been given, or when a consequential product or architecture decision is unresolved.
- Do not claim completion when acceptance criteria or required checks remain unmet. State the blocker and the smallest next action.
- Do not force unrelated scope into the PR.

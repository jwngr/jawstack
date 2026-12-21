---
name: write-pr
description: Write or refine a pull request title and description that explain motivation, behavior, verification, and reviewer risk. Use when opening or updating a PR or preparing its title and body.
---

# Write PR

Write for the reviewer. Explain why the change exists, what it does, and where careful review matters.

## Workflow

1. Read the repository's PR template and contribution guidance; preserve their structure.
2. Inspect the diff and gather the motivation from the request, issue, or spec. Do not invent context.
3. Write a title that names the user or system outcome, not a file list or vague activity.
4. Draft the shortest body that answers the reviewer's likely questions:
   - **Why:** the problem or need that prompted the change.
   - **What changed:** a few outcome-focused bullets grouped by theme.
   - **Verification:** concise checks actually performed, if the template asks for them.
   - **Risk / reviewer focus:** likely regressions, blast radius, reversibility, or rollout details.
5. Include breaking changes or rollout steps when relevant. Remove sections that add no useful information if the repository permits.
6. Check that title and body match the diff and make uncertainty explicit.

## Style

- Lead with the problem or impact, not “This PR adds…”.
- Prefer plain, specific language and usually 120–220 words for a normal PR.
- Group by behavior, not commit history or file inventory.
- Do not paste raw test logs or claim checks that were not run.
- If important motivation or rollout context is missing, ask for it or state the gap clearly.

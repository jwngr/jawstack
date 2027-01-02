---
name: write-pr
description: Write or refine a pull request title and description that clearly explain why the change exists, what it does, how it was verified, and what reviewers should watch for. Use when opening or updating a PR.
---

# Write PR

Write for the reviewer. Make it easy to see why this change exists, what it does, and where to focus attention.

When available, use `technical-writing` to write the PR title and description.

## Workflow

1. Check the repository's PR template and contribution guidelines, and follow their structure.
2. Read the diff and pull the motivation from the request, issue, or spec. Don't guess or invent context.
3. Write a title in the form `[Category] Describe the outcome`, using sentence case. Choose the area or subject of the work, not its change type. Starting points include `[Agents]`, `[Docs]`, `[CI]`, and `[Deps]`; for app features, use a descriptive name such as `[Search]`. Choose another concise category when it fits better. Keep established acronyms and product names capitalized.
4. Draft the shortest description that answers a reviewer's main questions:
   - **Why:** the problem or goal behind the change.
   - **What changed:** a few outcome-focused bullets grouped by theme.
   - **Verification:** Describe how you verified the change and what you observed. Focus on relevant scenarios, edge cases, measurements, and visual evidence. Mention meaningful gaps. Omit routine checks already covered by CI unless their results matter to this change.
   - **Risk / reviewer focus:** likely regressions, blast radius, reversibility, or rollout notes.
5. Call out breaking changes or rollout steps when they apply. Drop empty sections that add no value if the repo allows it.
6. Double-check that the title and body match the actual diff, and be upfront about anything you aren't sure about.

## Report after creating a PR

When responding to the user after creating a PR, include its link and:

- **Merge risk: High, Medium, Low, or None.** Explain the judgment in concrete terms: what could go wrong, the evidence from verification, and any meaningful uncertainty. High means a plausible serious regression, difficult rollback, or substantial uncertainty needs attention; Medium means meaningful risk or a verification gap; Low means limited risk supported by scope and verification; None means no meaningful merge risk identified. Judge risk from the change and evidence, not line count alone.
- **Lines changed:** Count additions and deletions across the entire PR diff against its base, assigning each file to one category. Always include `Source: +N -M`, even when both are zero. Include `Test`, `Docs`, and `Agents` only when they have changes; Agents covers agent instructions and skills. Include `Other` only when it has changes and briefly describe its contents, such as configuration. Add context where counts could mislead, such as generated files, renames, or large mechanical changes.
- **Blast radius:** Describe how widely the change can affect behavior or users, including shared code and any boundaries that limit impact.
- **Tradeoffs:** Call out hacky workarounds, duplication, shortcuts, or unusually broad changes and their implications. Say `None identified` if there are no noteworthy tradeoffs.

Keep this report distinct from the PR description; follow the repository's template and reviewer needs for the PR itself.

## GitHub screenshots

For UI changes, use a labeled before-and-after table with matching viewport and data when a meaningful before exists; otherwise show the result. Attach verification screenshots directly to the PR description with `gh pr create --attach` or `gh pr edit --attach`. Never commit them or use browser automation to upload them.

Place each screenshot where it best supports the explanation. For example, include `![Keyboard focus on Inbox](./focus.png)` in `body.md` and pass `--body-file body.md --attach ./focus.png`. Repeat `--attach` for each file. GitHub CLI replaces matching local paths with hosted URLs and appends any unreferenced images at the end.

## Style

- Lead with the problem or impact, not "This PR adds…".
- Use backticks for code references in titles and descriptions, including file paths, commands, identifiers, and configuration keys. Do not format ordinary product names as code.
- Use plain, specific language. Aim for roughly 120–220 words for a normal PR.
- Group changes by behavior, not by commit history or file list.
- Don't paste raw test logs, and never claim a check ran if it didn't.
- If important context is missing, ask for it or note the gap clearly.

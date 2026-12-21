---
name: handoff
description: Summarize active work so another agent or session can continue without repeating discovery. Use when the user asks for a handoff, context transfer, or session summary for continued work.
---

# Handoff

Leave the next session enough context to continue safely and efficiently.

## Include

- **Goal:** what outcome the user wants and why, in plain language.
- **Current state:** what is done and where the work lives (branch, PR, files, or artifacts).
- **Key decisions:** settled choices and constraints that would be costly to rediscover.
- **Verification:** checks run and observed results; distinguish unrun checks.
- **Next actions:** the smallest concrete steps, in priority order.
- **Blockers:** unresolved decisions, access needs, or failures that matter.
- **Suggested skills:** only those useful for the next steps.

Reference existing plans, specs, issues, commits, and diffs instead of copying them. Keep the summary compact and omit chat chronology. Preserve exact identifiers and paths needed to resume. Never imply an action succeeded unless it did.

If the user names a destination or focus, use it. Otherwise, provide the handoff in the requested location or a temporary file appropriate to the current environment and report its path.

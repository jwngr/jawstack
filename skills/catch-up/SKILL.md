---
name: catch-up
description: Reassess older or paused work and give the user a concise current status and recommended next step. Use when the user says catch up, catch me up, or asks to resume an old task.
---

# Catch Up

Reconstruct the state of older work, establish whether its goal still matters, and recommend a next action.

## Workflow

1. Find the relevant branch, PR, issue, plan, handoff, and recent conversation context. Inspect repository status before changing anything.
2. Check current facts: whether the work is merged or closed, whether the underlying need remains, whether the base code has changed, and whether someone else has superseded it.
3. Choose **CONTINUE**, **REWORK**, or **DROP**. Prefer continuing when evidence is incomplete or dropping would be a borderline judgment.
4. Summarize in plain language:
   - **What this is:** one sentence on the goal and why it matters.
   - **Where it stands:** branch or PR, completed work, current checks and review state.
   - **What remains:** up to three real blockers or tasks.
   - **Recommendation:** one concrete next action.
5. If asked to resume, continue with the recommended work while preserving user changes.

## Boundaries

- Catch-up alone does not authorize closing PRs or issues, posting comments, force-pushing, merging, or deleting branches and resources. Follow explicit user authorization and project rules for those actions.
- Do not clean up resources unless their ownership and task association are confirmed.
- If live GitHub or repository state cannot be checked, label the status as unverified.

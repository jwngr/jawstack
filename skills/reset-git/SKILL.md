---
name: reset-git
description: Account for local branches and worktrees, clean up completed work, and update the primary worktree to the integration branch. Use when asked to reset Git, clean up merged branches or worktrees, or bring the primary checkout up to date.
disable-model-invocation: true
---

# Reset Git

Account for the current repository, clean up completed work, and finish with the primary worktree clean on the latest integration branch. Do not clean up separate repositories. Follow the repository’s Git and agent guidance when present, and use the owning agent application’s cleanup mechanism when available.

## Inventory

1. Identify the primary and current worktrees, repository, integration branch, and its upstream remote. Use the repository’s documented conventions or remote default branch; if unclear, ask. Fetch the upstream remote and verify the integration branch. Inventory every local branch and worktree, including detached, locked, missing, and inaccessible worktrees.
2. Inspect each worktree's tracked, untracked, and ignored files, local commits, and evidence of actual use or reservation. A lingering conversation associated with a checkout does not by itself mean work is active or prevent cleanup. Do not disrupt an agent actually working in a checkout; investigate unresolved ownership or evidence of ongoing work. Never remove the current or primary worktree.
3. Find all relevant open, merged, and closed PRs by repository and head identity, not branch name alone. Check PR heads, closing comments where relevant, and local commits beyond the PR head. Account for squash and rebase merges. Preserve branches when the evidence is ambiguous.
4. Classify ignored files by what they actually are. Dependencies, generated builds, and caches are normally regenerable. Environment files, local databases, browser captures, unexplained files, and uncommitted work may need a decision. Check for changes to the repository’s agent papercut log if one exists; do not silently discard them.

## Report

Before deleting anything, give a concise, complete accounting in this order. Use numeric counts. Keep the visible text focused on decisions; put complete exact lists in collapsible `<details>` sections when helpful. Account for every local branch and standalone worktree, including those without PRs, even if the full retained list is collapsed.

### 🧹 Clean up — [count] branches with worktrees, [count] branches only, [count] standalone worktrees

Recommend completed work you have good reason to believe is unused: merged PRs or closed PRs clearly superseded or intentionally abandoned, with all commits accounted for, no open PR, no uncommitted work or papercuts, and only regenerable ignored files. Inspect evidence of actual activity or reservation; do not infer active use from a lingering chat. If ownership or availability cannot be established, put the item under Decide, not in the deletion list. A clean status or merged PR alone is insufficient.

In a collapsed exact deletion list, group **Branches with worktrees**, **Branches only**, and **Standalone worktrees**, omitting empty groups. Each paired entry names the branch and its exact worktree path; each other entry names the exact branch or path. Include links to relevant PRs in the list. State briefly that only regenerable local files will be removed. Show `None` if there are no candidates; do not imply the list is ready if checks are incomplete.

### 🟡 Decide — [count]

Use a numbered list grouped in the most useful order: 🗑️ **Delete local data**, 💾 **Save or review work**, then 🔍 **Resolve uncertainty**. Start each item with its branch name, or the path for a standalone worktree. Give a short, concrete reason and recommended next action. Use 📄 to flag changed AI papercuts, including cases where they are the only changes. Describe specific local data (for example `.env`, local database data, or captures) rather than saying only “ignored files.” Include extra commits, changed papercuts, uncommitted changes, unclear PR evidence, unknown availability, and locked or inaccessible worktrees. Never assume ignored files are disposable merely because they are ignored. Show `None` when empty.

### 📌 In progress and retained — [counts]

Summarize open PRs and actual ongoing work. Account for every other retained branch, including branches without PRs, in a concise list or collapsed details with reasons. Call out each standalone worktree with its path and useful context. Unknown ownership is a question to investigate under Decide, not evidence of active work. Do not report a lingering chat as a blocker or treat it as proof of use.

### [color] Integration branch

Always put this section last and name the actual integration branch. Use 🟢 only when the primary worktree is on that branch, clean, and at its latest fetched upstream; 🟡 when it needs a safe action or preservation decision; 🔴 when an actual conflict, divergence, active work, or other blocker prevents proceeding. State branch, ahead/behind, relevant changes or local commits, and the recommended action concisely. Do not mention a merely lingering chat.

For changes or commits that could be lost, propose a concrete backup and its location, such as a named backup branch and stash including untracked files, or a safe copy of ignored files. Ask before creating a backup or changing the checkout when preservation is needed. Do not disturb actual ongoing work.

End the report by asking for explicit approval of the exact Clean up list. Make clear that approval covers only those entries, not backups or Decide items. If there are no candidates, do not ask for approval of an empty list; proceed with other authorized non-destructive work or ask about the relevant decision.

## Clean up

After approval, recheck each candidate's PR state, branch tip, worktree status, ignored files, and actual availability immediately before acting. Skip changed or uncertain candidates and explain why. Remove approved worktrees first, then their branches; never force-remove dirty worktrees. If squash or rebase merging blocks safe branch deletion, force-delete only the exact approved branch when the evidence accounts for its tip. Report successes and failures.

Handle Decide items separately: propose preservation or verification, obtain explicit approval for each resulting deletion, and recheck before acting. Silence is not approval. A blank Enter counts only if the interface explicitly presents it as approval and submits it as a response.

## Update the integration branch

After initial cleanup, fetch the upstream remote again. Obtain approval for any needed backup or separate decision before preserving or changing the primary checkout. Switch to the integration branch only when safe and fast-forward to its fetched upstream when possible. Do not overwrite changes or local commits. If the branch diverged or another worktree holds it, explain the blocker and propose a safe resolution; ask before a destructive reset.

Verify the primary worktree is on the integration branch, clean, and at its latest fetched upstream. Report the commit, deletions, retained items, and blockers. Do not report completion if verification fails.

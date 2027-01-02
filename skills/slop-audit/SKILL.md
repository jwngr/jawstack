---
name: slop-audit
description: Audit a codebase or named area for removable complexity, duplication, and ineffective tests. Use for a slop audit or a systematic estimate of safe deletions. Keep the audit read-only unless changes are requested.
---

# Slop Audit

Systematically find removable code, duplication, and weak tests without overstating savings or breaking indirect callers.

## 1. Scope and inventory

1. Record the revision and local differences.
2. Inventory the source and test files in scope (including untracked work when relevant) and note generated or vendored exclusions.
3. If the inventory is too large to read in full, confirm a narrower scope or batch the audit rather than silently sampling.
4. Read each in-scope file in full and track coverage by file. If coverage is partial, name the gaps and limit totals to what was read.

## 2. Find candidates and challenge them

Look for wrappers that add no behavior, repeated logic, obsolete compatibility paths, impossible branches, restatement comments, and tests that still pass when the behavior breaks. Treat each as a lead: sketch the smallest replacement and note what behavior or protection could disappear.

When independent review is available and authorized, group related findings and have a fresh agent make the strongest case for keeping each piece. Otherwise run a separate challenge pass and disclose that it was self-review.

- **Indirect callers:** Trace beyond direct imports—check config, build scripts, dynamic entry points, published APIs, examples, and downstream users.
- **Hidden differences:** Compare error behavior, ordering, state, and resource ownership before merging similar code. A public function can keep its contract while sharing an implementation.
- **Tests:** Name the regression another test would catch before calling a test redundant. Preserve evidence of real bugs separately.
- **Resolution:** Resolve disagreements against the code and withdraw weak findings. Move cuts that depend on product decisions or unverified assumptions into a separate conditional group.

## 3. Count net savings and report

Assign overlapping lines once, pick one of mutually exclusive alternatives, subtract replacement lines (including any new tests), and count shared replacements once. Label estimates and ranges.

Classify surviving cuts by risk:
- **Low:** safe mechanical removal with no behavioral ambiguity.
- **Medium:** safe once a named verification check passes.
- **Conditional:** requires a product decision or unverified assumption (report separately from net removable totals).

Lead with a compact summary:
- **Net removable lines** by risk tier, with conditional lines listed separately.
- **Real bugs found** (separate from cleanup so bug fixes are not bundled with mechanical cuts).
- **Coverage** (files read, exclusions, and any gaps).
- **First patch:** one concrete, independent starting cut with its verification check (or "none recommended" when surviving net cuts are 0).

Keep the detailed ledger available for inspection with only surviving cuts (path and line ranges, reason, risk tier, counterevidence checked, net lines, and required verification). List withdrawn or checked-and-kept leads separately.

## Boundaries

- Read-only by default: stop before editing unless the user asks to apply changes.
- Never bundle bug fixes into mechanical cleanup patches.
- Use `simplify` instead when evaluating whether a specific abstraction or boundary should be redesigned.

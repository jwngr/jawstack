---
name: slop-audit
description: Audit a codebase or named area for removable complexity, duplication, and ineffective tests. Use for a slop audit or a systematic estimate of safe deletions. Keep the audit read-only unless changes are requested.
---

# Slop Audit

Record the revision and local differences. Inventory the source and tests in
scope, including untracked work when relevant. Identify generated or vendored
exclusions. Read each in-scope file in full and track coverage by file. If
coverage is partial, name the gaps and limit any totals accordingly.

## Find candidates and challenge them

Look for wrappers that add no behavior, repeated logic, obsolete compatibility
paths, impossible branches, restatement comments, and tests that still pass
when the behavior breaks. Treat these as leads. For each, sketch the smallest
replacement and identify the behavior or protection that could disappear.

When independent review is available and authorized, group related findings
and have a fresh agent make the strongest case for keeping each piece.
Otherwise do a separate challenge pass and disclose that it was self-review.

- Trace callers beyond imports through configuration, build scripts, dynamic
  entry points, published APIs, examples, and downstream users.
- Compare error behavior, ordering, state, and resource ownership before
  merging similar implementations. A useful public function can keep its
  contract while sharing its implementation.
- For tests, name the regression another test would catch before calling one
  redundant. Preserve evidence of real bugs separately.
- Resolve disagreements against the code. Withdraw weak findings. Put cuts
  that require product decisions or unverified assumptions in a separate group.

## Count what would actually disappear

Record path and line ranges, reason, risk, counterevidence, and the verification
needed for each surviving cut. Assign overlapping lines once, choose one of
mutually exclusive alternatives, and subtract replacement lines including any
new tests. Label estimates and ranges. Count a shared replacement only once.

Lead with net removable lines by risk, conditional lines separately, bugs,
and coverage. Suggest a first independent patch with a concrete check.
Separate bug fixes from mechanical cuts so they can be reviewed on their own.
Keep the detailed ledger available for inspection. Stop before editing when
the user asked for an audit alone.

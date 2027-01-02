---
name: set-up-project
description: Set up or refresh a project's README, agent instructions, documentation, and local skills. Use when the user explicitly adopts this workflow for a new or existing repo.
---

# Set up project

Run on explicit request to adopt or refresh this structure. The repo's own
instructions and documentation should remain useful without this skill installed.

## Learn the project

Read the existing agent instructions and README. Inspect the manifests, scripts,
CI configuration, and a representative product flow if one exists. Check for a
glossary, product specs, and architectural decisions. Use the repo's vocabulary,
document locations, and commands.

For an early project, use the product intent the user has already shared. If a
missing detail would change the guidance, ask about a concrete use case. A repo
can adopt these practices before it has a stack or a test suite.

## Give each location a clear purpose

- **`README.md` is the shared entry point for humans and agents.** Explain what
  the project does, what is possible, and how to get started. Orient readers and
  link to deeper documentation, development instructions, and local skills.
  Put code-level flow traces, internal identifiers, and detailed verification
  procedures in `docs/`; link to them from the README.
- **`AGENTS.md` is for agents working in the repo.** Include only instructions
  agents need that humans do not: task-specific context routing, agent workflow
  constraints, or when to use a local skill. If a human contributor also needs
  the information, put it in the README or `docs/` and link to it as needed.
- **`docs/` holds shared project knowledge.** Keep the glossary, product specs,
  architecture decisions, and development or operational documentation here.
- **`.agents/skills/` holds project-local skills.** Put reusable agent workflows
  in `.agents/skills/<skill-name>/SKILL.md`. Link to shared project knowledge
  instead of copying it into each skill. Create skills for useful recurring
  workflows already established in the project.

Keep one authoritative home for each piece of information. Preserve useful
existing content and incoming links when reorganizing it. Update references to
moved files, and report unrelated pre-existing broken links separately instead
of fixing them in the same pass. Surface conflicts with existing project
guidance before changing its meaning. On a refresh, reconcile existing content
rather than appending another copy. Leave correct, well-placed content
unchanged; a refresh may produce no edits. Each edit should fix a concrete gap,
stale fact, duplication, or misplaced content rather than merely restyling
existing prose.

If tooling, conventional entry points, or existing links require a shared document
outside `docs/`, preserve it for this pass. Report the exception, its dependency,
and what a complete migration would require. Do not silently call the requested
layout complete or change tooling just to move documentation.

## Capture the project's working practices

Ground guidance in actual product entry points, document paths, domain terms,
and check commands, including when to run them. Use the principles below to
identify useful project guidance; do not copy them wholesale into the repo.
Keep generated instructions short and prioritize information that changes how
someone works in this repository. Omit generic advice and link to details.

- **Start with the product.** Trace a real user flow through the code and read
  the relevant product docs before changing behavior. Surface a disagreement
  between the docs and code when it affects the task.
- **Write for the next reader.** Prefer a straightforward implementation. Use
  existing patterns that fit, make assumptions and failure behavior visible
  where they matter, and preserve behavior callers rely on.
- **Make an abstraction earn its place.** Ask what callers can stop knowing and
  which rules can live in one place. A small amount of duplication is fine while
  the use cases are still taking shape. An abstraction is worth considering
  when it can own an established rule or hide meaningful complexity behind a
  smaller interface. For example, a save operation that owns duplicate handling
  and retries can simplify each caller's job. A wrapper that requires callers
  to coordinate both adds another place to read.
- **Use shared domain language.** Read the glossary when working on the domain.
  Use its terms in discussion, docs, and code where they fit. When a term is
  overloaded, try a real scenario and agree on the distinction before naming
  APIs or data around it. Record settled terms as they come up.
- **Verify the actual behavior.** Record the project's real check commands and
  when to use them. For behavior changes, exercise the normal entry point when
  feasible and report what was verified. If an endpoint is the entry point,
  checking it with representative data can catch wiring errors a helper test
  alone would miss.

## Record shared project knowledge

- **Glossary.** Use `docs/GLOSSARY.md` for settled domain terms. Give each a
  short definition, clarify confusing synonyms, and link to relevant specs.
- **Product specs.** Use `docs/specs/` when behavior needs more explanation
  than a glossary entry or guidance section can provide. Capture what the user
  can do and the cases that matter. Preserve the project's convention for specs
  that define intended behavior ahead of implementation. Explain that convention
  in shared guidance and record material implementation gaps in the project's
  existing status or planning location; do not rewrite intended behavior as
  current limitations or add status annotations to every spec.
- **Architecture decision records (ADRs).** Use `docs/adrs/` for a settled
  choice that's costly to reverse, surprising without context, and based on a
  real trade-off. Capture why the choice was made.

Preserve established names within `docs/` where they fit these roles. Record
behavior confirmed by code, tests, or the user, and decisions that are actually
settled. Label uncertain interpretations as open questions; do not turn an
inferred design into a spec or ADR.

Create documents and skills as they become useful, without empty scaffolding.
Keep this setup scoped to documentation and agent workflows, using the current
stack and checks. For a repo without checks yet, document them once they exist.

## Finish

Review the diff for contradictions, duplication, and instructions that assume
tools or paths the repo lacks. Confirm that the README leads readers to the
right places, `AGENTS.md` contains only agent-specific guidance, and links you
added or updated resolve (report unrelated pre-existing broken links
separately).
Confirm commands against the repo and distinguish commands you found from checks
you actually ran. Summarize what you wrote, any layout exceptions and migration
requirements, and unresolved decisions. If no useful changes were needed, say so.

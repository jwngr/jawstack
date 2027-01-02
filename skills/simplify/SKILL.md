---
name: simplify
description: Evaluate or simplify an abstraction, boundary, or software design. Use when asked whether a layer earns its keep or how to make a system easier to understand and change.
---

# Simplify

Decide whether an abstraction, boundary, or design earns its keep by tracing what developers must know to use or change it.

## Workflow

1. **Ground in a real operation:** Start with a concrete caller task and what should become easier to do or change. Trace its callers, implementation, and failure paths.
2. **Evaluate the boundary:** Judge the design by the complexity it hides (John Ousterhout’s *A Philosophy of Software Design*):
   - **Deep modules:** Prefer substantial functionality behind a simple interface. Question pass-through layers that only forward calls or leak implementation details.
   - **Information hiding:** Keep design decisions inside the module that owns them. Watch for knowledge duplicated across callers or changes that force coordinated edits.
   - **Pull complexity down:** Handle complexity once in the module best placed to own it rather than pushing it onto every caller.
   - **Fewer special cases:** Prefer contracts that eliminate caller branching (e.g., ensuring an item is absent succeeds when already missing), while preserving failures callers must distinguish.
3. **Compare distinct alternatives:** Sketch two meaningfully different options—including a direct, flatter version when useful. Consider removing, splitting, combining, deepening, or keeping the module. Defer machinery justified only by hypothetical requirements. If the winner hinges on an unmeasured runtime property (e.g., latency or memory), name the measurement that decides it.
4. **Check for lost distinctions:** Verify that the proposed change does not collapse two cases that need different outcomes (e.g., suspension and pending deletion may both block sign-in, but only one authorizes deleting data). Confirm distinctions against actual callers, state, or tests.
5. **Recommend or implement:** Lead with the recommendation and the caller example that decides it. Recommend no change when alternatives do not improve things. If asked to implement, keep edits in scope, test both the ordinary path and the behavior most likely to be lost, and report any verification gaps.

## Output

For a design question, lead with:
- **Recommendation:** keep, remove, split, combine, or deepen—and why.
- **Deciding example:** the concrete caller or change that settles it.
- **Behavior to preserve:** any distinctions, failure modes, or contracts the change must not lose.

## Boundaries

- Read-only by default: give a recommendation unless the user asks to implement.
- Do not run a full design comparison for trivial local cleanups.
- Use `slop-audit` instead when sweeping a codebase or area for dead code, duplication, and ineffective tests.

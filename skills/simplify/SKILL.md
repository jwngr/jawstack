---
name: simplify
description: Evaluate or simplify an abstraction, dependency, or software design. Use when asked whether a layer earns its keep or how to make a system easier to understand and change.
---

# Simplify

Start with a real operation and what should become easier to do or change.
Trace its callers, implementation, and failure paths. Give a recommendation
for a design question. Implement when asked.

Reduce what developers must understand to use or change the system. Apply
these ideas from John Ousterhout’s *A Philosophy of Software Design*.

- Prefer deep modules that provide substantial functionality through simple
  interfaces. Judge a boundary by the complexity it hides from callers.
- Hide design decisions in the module that owns them. Look for knowledge
  duplicated across callers and changes that require coordinated edits.
- Pull complexity into the module best placed to handle it once. Each layer
  should provide a useful abstraction. Question layers that only forward
  calls or make callers manage implementation details.
- Look for contracts that eliminate special cases. For example, ensuring an
  item is absent can succeed when it is already missing. Preserve failures
  callers need to distinguish.

Sketch two meaningfully different designs, including a direct version when
useful. Compare what callers must know, where rules live, and how failures
are handled. Consider removing, combining, deepening, or keeping a module.
Defer machinery whose only justification is a hypothetical requirement.

Check whether the proposed change makes two cases indistinguishable that
need different outcomes. Suspension and pending deletion may both block
sign-in, but only one should authorize deleting data. Verify distinctions
against actual callers, state, or tests.

Lead with the recommendation and the example that decides it. Recommend no
change when alternatives offer no improvement. Keep edits within scope.
When implementing, test the behavior most likely to be lost and the ordinary
path. Report any verification gaps.

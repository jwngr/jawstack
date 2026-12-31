---
name: simplify
description: Evaluate or simplify a specific abstraction, dependency, or software design. Use when asked whether a layer earns its keep, two concepts can collapse into one, or a simpler implementation would preserve the required behavior.
---

# Simplify

Start with the user's example. What should become easier to do or change?
For a design question, give a recommendation. Edit when asked to implement.

## Try removing the layer

Trace a real operation from caller to effect. Sketch the direct version using
what the project or platform already provides. Where does each decision go?
Check who would now need to understand a rule, coordinate a change, or
recover from a failure.

Look for **two cases that would become indistinguishable but need different
outcomes**. For example, a suspended account and one awaiting deletion might
both block sign-in. Only one should lose its data. Check actual callers,
stored state, tests, or failure paths before relying on a distinction.

## Choose the smallest design that works

- **Remove** bookkeeping that can be derived from an authoritative source.
  If a value looks unused, check whether a caller hardcodes its own copy.
- **Narrow** a layer when only part of it earns its keep. A dependency can
  go while a helper that owns a shared rule stays.
- **Keep** a boundary if removing it spreads decisions or loses a guarantee.
  Even one caller can justify it. Two explicit entry points can share an
  implementation without making every caller choose a mode.
- **Defer** machinery for a hypothetical need. Name the concrete requirement
  that would change the decision.

Lead with the recommendation and the example that decides it. If a missing
fact could reverse the answer, check the project or state the assumption.
Recommend no change when the direct version offers no improvement.

Keep unrelated changes separate. Dropping an old compatibility path needn't
change the current format. Identify any behavior people would lose before
changing it. Give a concrete check for the distinction that matters. When
implementing, run that check and the ordinary path, then report any gaps.

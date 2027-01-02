---
name: benchmark
description: Compare alternatives through measured experiments when deciding whether a performance, cost, or size change is worth adopting. Use for benchmark requests and conditional changes such as opening a PR only if CI is faster.
---

# Benchmark

Start with the decision the measurements need to support. Record the current
baseline, the primary metric, what has to keep working, and any threshold the
user supplied. If the user picked an experiment, run that experiment. If the
choice is open, check what the environment already provides before adding a
dependency, service, or build step.

## Make the comparison fair

- Exercise the real path where the benefit should appear. For faster CI,
  compare whole jobs including image pulls, installs, and startup. Use step
  timings to explain the result. Label proxies when that's all you can measure.
- Check equivalent work first. Compare outputs, workload sizes, test counts,
  and relevant failure cases. A skipped suite can look very fast.
- Match inputs, revisions apart from the change, environment, and cache state.
  Alternate or pair runs when practical. Isolate competing workloads on shared
  hardware. Keep cold and warm results separate when they answer different questions.
- Repeat noisy measurements enough to see whether the direction holds. Keep
  failures and reversals visible. If additional trials require resources beyond
  the authorized scope, report what the available evidence supports.

## Make the call

Show the baseline and candidate in the same units. Give the sample count per
variant, a typical value, and the spread or individual observations. For paired
trials, inspect the per-pair differences. Distinguish a median of differences
from a difference of medians. Explain material tradeoffs and uncertainty.

Call the result a win, loss, or inconclusive for the stated goal. A faster
substep or one winning run cannot establish a noisy end-to-end improvement.
Apply any condition on proceeding before opening a PR or adopting the change.
Keep enough detail to reproduce the result and remove temporary instrumentation
you introduced unless it's part of the requested deliverable.

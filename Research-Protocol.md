The study separates magnitude range, precision of individual increments, and accuracy relative to a state-error budget. A transformation can improve representation and conditioning without guaranteeing solver-comparable accuracy.

## Quantities and targets

Let `d = y(t+h) - y(t)` and `w = atol + rtol * abs(y(t))`. In the synthetic audit, `w` is a diagnostic weight, not a guarantee on integration error.

Compare transformed-state increments, direct signed-power increments, budget-linear `d/w`, and budget-asinh `asinh(d/w)` targets. Retain signed values and exact zeros. Audit input dtype, target dtype, inverse-transform rounding and state reconstruction separately. Never infer label precision from the storage dtype alone.

The current audit decodes FP32 or FP64 target coordinates in FP64. It is not an end-to-end FP32 pipeline. Its naive endpoint Box-Cox path intentionally exposes cancellation; it is not the recommended stable implementation.

## Experiment sequence

1. Synthetic coordinate audit: complete, awaiting scientific review in [checkpoint 01](https://github.com/xiao312/DFODE-kit/issues/2).
2. Chemistry reference audit: the H2/CH4 pilot is complete. CVODES supplies parent states; direct Radau increments serve as working comparison labels, checked against tight CVODES and a second Radau setting. Both share FP64 chemistry.
3. Matched representation comparison: the first small run is complete. It compares budget-linear, signed-power and scaled-asinh targets in FP32/FP64. The asinh scale is the training-only 90th percentile of absolute changes, not the state budget used in the earlier synthetic audit. Six training, one validation and one test parent per mechanism remain separate.
4. Residual learning: compare frozen-base residual stages with an equal-budget single-model control.
5. Rollouts: evaluate conservation, positivity, thermal consistency and accumulated error.
6. Error-controlled use: evaluate error estimation, rejection and numerical-solver fallback.

Each stage has a review gate before a larger compute campaign. The first learning run did not meet the physical budget. Improve and verify the basic fit before residual stages. The H2/CH4 work remains a supporting audit. The existing Okafor 59-species/356-reaction mechanism is now identified by an exact checksum; redistribution rights remain unverified.

## Current application-aligned benchmark

Use a one-microsecond, fixed-temperature/fixed-volume species step. This is the
chemistry operation called by the installed CFD solver. CVODE supplies labels;
independent direct-increment Radau and tighter/step-limited CVODE check subsets.
This differs from the earlier adiabatic, constant-pressure reactor exercise.

Four source snapshots through 1.5 ms supply training states. Snapshots at 2.0
and 2.5 ms supply validation states. Split source snapshots before augmentation.
More perturbations of these four snapshots increase sample density, not time
coverage. A training/validation gap can therefore reflect coverage as well as fit.

Compare transformed-state, direct-power, budget-linear and scaled-asinh targets
at matched architecture, updates, batch size, split and seed. Historical trained
weights are separate controls: their compute differs, and overlap with this
domain is not excluded. Freeze new model identities before the reserved 2D test.
Keep uniform-cell and temperature-balanced test metrics separate.

The density comparison uses 10k, 50k, and a bounded 200k candidate pool. Keep
the source snapshots and validation states fixed. Refit normalization only on
each training set. This compares the full protocol at each size, not a
fixed-normalization ablation. Keep both fixed-seed conventional repeats; do not
select the best seed. Partial datasets do not enter completed model comparisons.

Before any 200k fit or reserved-test score was available, commit `f98f8ad`
extended the fixed second-seed check to 200k candidates. It adds one conventional
target fit with seed 20261010. All other training settings remain unchanged.
Require the completed dataset, prefix check, and reference audit first. Retain
both seeds even if their conclusions differ. Do not start this fit after 06:30
China time on 9 October. This is not a seed search.

Before test scoring, fix the main display to the largest completed primary run,
zero change, and historical source-formula controls. Retain all frozen model
scores in source data. The region tables show conventional, direct-power,
fixed-hybrid, and zero policies without selecting by score. Temperature bins use
the balanced diagnostic sample; magnitude bins use uniform random cells.
The former report budget-error p99 by initial temperature. The latter report
absolute increment-error p99 by reference magnitude and count species components,
not cells. Empty bins remain null. A small absolute error is not proof of many
correct relative digits. These rules were implemented in `36794ef` while the
reserved 2D source remained sealed.

Use the [flame module contract](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/benchmarks/flame_conditioning/README.md)
for exact configurations and verification. Keep the learned-CFD deployment gate
closed until physical and trajectory checks justify it. A copied CVODE-only run
checks runtime compatibility, not learned-model stability.

## Evidence requirements

Split by parent trajectory before constructing correlated pairs. Fit scales on training data only. Record mechanism checksum, species order, source revision, environment, seeds, solver settings and hardware. Measure reference uncertainty rather than treating tighter tolerances as proof of exact labels.

Report per-species and per-magnitude behavior, increment-relative error with an explicit floor or mask, state-budget error and exceedance, conservation, rollout stability and runtime. Show unresolved increments explicitly. A tiny absolute error can coexist with a large relative error.

The versioned [research plan](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/docs/agents/precision-conditioning-research.md) holds implementation detail. Accepted choices belong in checkpoint comments and reproducible configurations, not only in conversation history.

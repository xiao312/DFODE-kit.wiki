The study separates magnitude range, precision of individual increments, and accuracy relative to a state-error budget. A transformation can improve representation and conditioning without guaranteeing solver-comparable accuracy.

## Quantities and targets

Use the [canonical method catalogue](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/docs/research-method-catalogue.md)
for definitions and flowcharts. A representation is an output coordinate; a
recipe also includes inputs, approximator, loss and optimization. Historical IDs
remain unchanged. The current evaluation snapshots are development data, not
an untouched independent-case test.

### Required comparison: both error scales

The [canonical accuracy protocol](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/docs/agents/representation-accuracy-success-sources.md#required-dual-scaling-protocol-for-later-runs)
owns the definitions and run checklist. It records the distinction between fixed
`atol`/`rtol` parameters and the magnitude-dependent total allowance. It also
distinguishes the integrated state from the learned increment.

Later runs must score the same predictions with increment-reference and
state-endpoint budgets, then compare matched training objectives under both
scales. Every resulting model must be evaluated with both rules. The endpoint
convention uses the reference endpoint, never the model prediction. Keep data
growth, target-coordinate changes and custom magnitude-dependent tolerance
parameters as separate factors.

A custom policy may make both `a_i(m)` and `r_i(m)` depend on magnitude. That
policy is not standard CVODE behavior and its numerical curve is not yet fixed.
The historical acceptance rule and saved scores remain unchanged. Keep reference
qualification separate. The first paired comparison is now implemented and
verified in the [GBCT/GPU campaign](https://github.com/xiao312/DFODE-kit/tree/research/precision-conditioned-increments/benchmarks/offline_accuracy/paired).
It contains two targets, three objectives and two seeds. Every prediction is
scored under both named rules; the custom magnitude-dependent curve is not tested.

Use a project-local, version-recorded GPU environment for neural training.
CPU use requires a stated need, such as chemistry reference generation or small
checks. Record TF32/autocast settings, reconstruction precision and synchronized
GPU wall times. Keep earlier CPU results separate. Shared environments and solver
projects remain read-only. The current experiment uses one RTX 4090 sequentially.

### Acceptance-directed search — 9 October 2026

Keep the same 10k training selections, 1,023 development states and primary
`1e-15 + 0.1*abs(reference)` increment budget. Score all 58 non-AR species.
Run seven first-stage method variants and three later input/species-model
candidates with both original seeds. Use fixed final checkpoints and retain
every result. Two deterministic kinetics controls are separate non-learned tests.

The first stage tests continued coordinate fitting, physical/tail objectives,
base-relative asinh corrections with optional protection, and local RBF models.
The second stage uses inverse-temperature/log-partial-pressure inputs with
independent species heads: Adam/log loss, L-BFGS/species-RMS loss, and local RBF.
These candidates change multiple factors; do not attribute gains to inputs alone.
Actual CPU and inference costs matter more than nominal optimizer-step counts.

All 20 trials and both kinetics controls are verified. Corrections give only a
small acceptance gain; no complete state passes. Local models fit training rows
but generalize poorly. The new neural inputs reduce large errors without beating
the acceptance baseline. These are development findings, not saturation claims.
The full-state gate remains open. Only 16 evaluation states have independently
checked reference uncertainty; full-population rates remain nominal.

Next: test a training-only acceptance curriculum or species-wise optimization.
Keep a 50k data-size increase separate, and freeze the recipe before a fresh
independent-case test. Do not add more identical residual stages or deploy CFD.
Read the [full explanation](https://github.com/xiao312/DFODE-kit/issues/3#issuecomment-6075138411).

### Refinement implementation — 9 October 2026

Keep the primary criterion and the existing pressure-varied 10k dataset unchanged.
For both seeds, compare four original targets at 4,000 updates, budget signed-log
and asinh at 2,000 updates, each new target with a robust physical-error penalty,
one frozen-base residual correction, and an eight-layer single-model control.
Use fixed final checkpoints. Record actual CPU and full-batch inference cost;
residual cost includes the original base model. Capacity controls are approximate,
not exact measured-CPU matches.

For absolute floor `a=1e-15` and relative tolerance `r=0.1`, the new coordinates are
`sign(d)*log1p(r*abs(d)/a)/r` and `asinh(r*d/a)/r`. Both use a common fixed output
scale of 100 with zero offset. They do not use species-wise output standardization.
The added loss is `0.01 * mean(log1p(abs(error)/(a+r*abs(reference))))`, added to
coordinate L1. The first residual uses physical errors divided by their training
RMS, with floor `1e-30`, then reconstructs the sum in FP64. It is not a full MSNN
reproduction or an error guarantee.

All 20 fits completed and replayed. Extended verification rebuilds scales using
training rows only and audits perfect-residual FP64 reconstruction separately.
The longer conventional model reaches about 36% component acceptance. The new
budget targets remain near 5–6%; the first residual reaches about 23.6% and loses
accurate small increments. No complete state passes. Do not confuse implementation
completion or successful evidence checks with passing the scientific accuracy gate.

The next correction test should protect already-accurate small increments. Do not
add more identical residual stages based on these results. Dataset size and method
changes remain separate factors; CFD remains later. The repeated evaluation
snapshots are development data, not an untouched test.

### Current offline stage — 9 October 2026

Use `abs(prediction-reference) <= 1e-15 + 0.1*abs(reference)` as the primary
increment criterion. At `1e-12`, the allowed absolute error is `1.01e-13`.
The 1% relative level remains a stretch target. Keep the full grid of absolute
floors `1e-12 / 1e-15 / 1e-18` and relative tolerances `1 / 0.1 / 0.01 / 0.001`.
A complete state passes every non-argon species; the nominal research target
is 99% of evaluated states. This is not a CVODE error guarantee. Qualify audited
components only when reference uncertainty is at most 10% of the budget, and
include that uncertainty in the pass check. Unknown references are not passes.

Use explicit pressure support 0.95–1.05 atm and its physical input scale. Compare
transformed-state, signed-power, state-budget-linear, and scaled-asinh targets
with the same network, batch draws, initial weights and update budget. The linear
coordinate retains `1e-12 + 1e-6*abs(initial Y)` as its scale; do not confuse this
input-dependent coordinate with the new increment-based evaluation criterion.
The asinh scale remains the training-only 90th percentile of increment magnitude.

The first comparison has two nested sizes (2k/10k), two seeds, FP32, four 800-unit
GELU layers, L1 transformed loss and 2,000 updates. Use the final checkpoint, not
the best evaluation score. Report both seeds, zero-change, SSPI, magnitude bins,
component/state acceptance and measured training/inference costs. SSPI alone is
insufficient: zero change scores 100% when its small-increment denominator is nonempty.

The pressure-varied [first result](https://github.com/xiao312/DFODE-kit/issues/3#issuecomment-6073530073)
improves with data size, but no whole state passes. Increase data size as a
controlled factor; test update count separately. CFD transfer is not an early gate.
The current snapshots still belong to one flame realization, not independent cases.

### Earlier synthetic and reactor definitions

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
correct relative digits. These rules were implemented in `36794ef` before
reserved 2D test sampling and model scoring. Earlier discovery checked its column layout.

Use the [flame module contract](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/benchmarks/flame_conditioning/README.md)
for exact configurations and verification. Keep the learned-CFD deployment gate
closed until physical and trajectory checks justify it. A copied CVODE-only run
checks runtime compatibility, not learned-model stability.

## Evidence requirements

### Explicit reference amendment and completed test

The original strict positivity rule stopped evaluation before model scoring.
It rejected 789/1216 selected cells for negative endpoints of magnitude at most
2.084e-36. Other recorded constraints passed. A recorded amendment at `a0c8971`
rechecked every rejected cell with fresh CVODE, tighter CVODE, and two direct
Radau settings. It accepts only sub-1e-21 negative endpoint magnitudes, with the
existing constraints and agreement within 1% of the physical budget. This is
a numerical-noise screen, not rigorous positivity or accuracy certification.

All 789 cells passed; maximum disagreement was 6.35e-8 of the physical budget.
The original strict run, mask, and all raw signed labels remain unchanged.
No clipping, sample replacement, model fitting, or threshold tuning was used.
The independently verified new artifact and fresh subset audit then allowed the
unchanged evaluator to score all 55 frozen models/policies on both populations.
See the [pre-score decision log](https://github.com/xiao312/DFODE-kit/issues/3#issuecomment-6070161834).

The completed test shows poor transfer for the new fits. A later descriptive
input-support check finds pressure and cold-composition gaps. That diagnosis
does not change the frozen results or prove a sole cause. Any future repair
must use a fresh unused test; this snapshot is no longer unseen evidence.

### General requirements

Split by parent trajectory before constructing correlated pairs. Fit scales on training data only. Record mechanism checksum, species order, source revision, environment, seeds, solver settings and hardware. Measure reference uncertainty rather than treating tighter tolerances as proof of exact labels.

Report per-species and per-magnitude behavior, increment-relative error with an explicit floor or mask, state-budget error and exceedance, conservation, rollout stability and runtime. Show unresolved increments explicitly. A tiny absolute error can coexist with a large relative error.

The versioned [research plan](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/docs/agents/precision-conditioning-research.md) holds implementation detail. Accepted choices belong in checkpoint comments and reproducible configurations, not only in conversation history.

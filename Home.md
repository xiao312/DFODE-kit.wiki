DFODE-kit research investigates whether error-budget-aware coordinates, residual approximation, stable reconstruction and controlled integration improve chemistry surrogates. This Wiki holds the shared protocol and review workflow; measured results live in linked checkpoints.

## Start reviewing

Read in this order:

1. [Overall status and result plots](https://xiao312.github.io/DFODE-kit/flame-conditioning/).
2. [Methods, formulas and flowcharts](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/docs/research-method-catalogue.md).
3. [Accuracy definitions and the next-run comparison](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/docs/agents/representation-accuracy-success-sources.md#required-dual-scaling-protocol-for-later-runs).

The paired GBCT comparison is complete: 12 GPU fits, with both state-based and
increment-based scoring. The [report](https://xiao312.github.io/DFODE-kit/flame-conditioning/)
shows the new results first. Under the primary increment rule, coordinate-trained
GBCT reaches 22.28–22.56% species acceptance, versus 33.49–33.69% for transformed-state.
GBCT ranks higher under the separately declared tighter state budget. No complete
state passes the primary increment rule. Keep both targets; the error contract matters.

GPU training is now the project default. The project-local environment records
versions, disables TF32 and uses FP64 reconstruction. All 12 models passed exact
replay and independent score checks. Original environments remain unchanged.
Custom magnitude-dependent absolute/relative parameters are still a separate
untested factor; standard CVODE parameters do not automatically vary with magnitude.

Start with the [method catalogue and flowcharts](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/docs/research-method-catalogue.md)
for canonical names and artifact-ID mappings. The [report](https://xiao312.github.io/DFODE-kit/flame-conditioning/)
now has a train/development/test comparison at the top. Current independent-test
scores are not evaluated. The tolerance guide explains why passing a tiny
increment does not establish relative precision. No scores or pass rules changed.

### Previous CPU adaptation stage

The previous checkpoint is the [acceptance-directed search](https://github.com/xiao312/DFODE-kit/issues/3#issuecomment-6075138411).
Twenty model trials and two non-learned kinetics controls are verified. The best
correction reaches 36.04–36.26% component acceptance across two seeds, only a small
gain. No complete state passes. The better neural methods still have a median of
37 failing species per state. This is not the requested high-acceptance result.

The [interactive review](https://xiao312.github.io/DFODE-kit/flame-conditioning/)
shows tolerance/cost plots, gains and losses, training versus development scores,
and why lower tail errors do not necessarily produce more accepted predictions.
The data and pass rule are unchanged. All 21 new Python tests pass; the full suite
has 346 passes and the same seven known failures. No original assets changed.
PR #4 remains a draft. Next: acceptance-directed fitting, with dataset growth as
a separate factor. See [Research protocol](Research-Protocol).

### Previous refinement stage

The previous implementation is the [20-fit refinement comparison](https://github.com/xiao312/DFODE-kit/issues/3).
The [interactive report](https://xiao312.github.io/DFODE-kit/flame-conditioning/)
now separates more training, tolerance-derived coordinates, physical loss and
residual correction. Longer conventional training reaches about 36% component
acceptance. The first advanced recipes do not beat it, and no complete state
passes. The correction damages accuracy for small increments; the report shows
the base and corrected model side by side. All 20 models have replay and independent
metric checks. This does not establish solver-level accuracy. PR #4 stays in draft.

Next: improve correction scaling/loss before stacking more stages. A later 50k
data-size increase must remain a separate factor. See [Research protocol](Research-Protocol).

### Previous offline data-size stage

The latest stage is [offline representation accuracy](https://github.com/xiao312/DFODE-kit/issues/3#issuecomment-6073530073).
Open the [updated report](https://xiao312.github.io/DFODE-kit/flame-conditioning/)
for acceptance-versus-tolerance and training/inference-cost plots. All 16 fits
are verified. The 2k-to-10k increase helps all four targets, but no complete state
passes the primary increment tolerance. Both seeds and all prior results remain
visible. CFD transfer comes later. See [Research protocol](Research-Protocol)
for the current success criterion.

### Earlier stages

Open the [research report site](https://xiao312.github.io/DFODE-kit/) for the latest figures and HTML report. The first checkpoint is a synthetic representation audit, not a chemistry or model-training result. Across 1,169 pairs, 362 known increments disappear when added to the initial state in FP64.

The latest work is the [flame-based CFD chemistry checkpoint](https://xiao312.github.io/DFODE-kit/flame-conditioning/).
It uses the existing 59-species NH3/CH4 mechanism and flame states, with a fixed
temperature/volume chemistry step that matches the CFD interface. The report
explains reference checks, model comparisons, existing trained-model controls,
and the copied CVODE-only CFD run step by step.

The 10k, 50k, and 200k candidate datasets are complete. They retain 9,995, 49,979,
and 199,873 training states and the same 1,019 validation states and labels.
All 39 new fits and six historical controls are verified. All four targets
improve the 1D validation species-p99 and heat-error measures as density grows.
For the primary conventional model, heat error / reference RMS falls from 0.2428
to 0.1003 to 0.0827. The fixed second seed also improves; neither seed is selected
by test performance. Strict species budgets remain unmet.

The separate 2D test is now complete: 55 frozen models/policies on 1,024 uniform
random cells and 192 temperature-balanced diagnostic cells. All 110 population
score sets pass independent checks. The new 200k conventional model has uniform
heat error / reference RMS 652.8; its fixed hybrid has 4.42, versus 1 for zero
change. Improved validation therefore did not establish useful CFD transfer.

A separate 32-state pressure-only diagnosis gives a useful next lead. Changing
only pressure to the frozen training mean changes reference heat by 1.18%, but
some model responses are much larger. The fixed hybrid improves on this subset,
yet still fails the species budget. The report keeps this post-score diagnosis
separate from the unchanged frozen test. It is not a deployed fix.

Before model scoring, strict reference positivity rejected 789 tiny-negative
endpoints. An explicit amendment checked every rejected cell independently and
recovered them without changing raw signed labels, cells, or the frozen plan.
The original strict mask and failed run remain saved. This is a numerical-noise
policy, not proof of exact positivity. Read the
[complete checkpoint and limits](https://github.com/xiao312/DFODE-kit/issues/3#issuecomment-6070522207).

A post-score input check found all 2D pressures outside the training range,
at about 15 training-scale units. Many cold-mixture species values are also
outside coverage. This suggests a shared input problem; it does not prove the
only cause. Next, address input scales and genuine source coverage before another
large density increase. Any repaired model needs a fresh unused test.
No learned model has been installed in the CFD solver. The original solver,
environments, cases, and model files remain unchanged.

Two copied CVODE-only cases also completed the same 100-step restart with
different chemistry tolerances. Maximum final differences were 9.85e-6 K in
temperature and 1.97e-8 in species mass fraction. All 73 original file hashes
match. This is a short tolerance-sensitivity control, not neural CFD validation.
The report now includes checked NH3, CH4, NO, and OH diagnostics.
All 90 flame tests pass. The full server suite has 285 passes and the same seven
pre-existing failures. Published report bytes match the build; browser visual
checks were unavailable. The implementation remains in draft PR #4.

The [three-seed optimizer-polishing test](https://xiao312.github.io/DFODE-kit/checkpoint-03-polish/report.html)
remains a supporting numerical diagnosis, not the main CFD benchmark.
The [first learning report](https://xiao312.github.io/DFODE-kit/checkpoint-03/report.html)
and the [fit diagnosis](https://xiao312.github.io/DFODE-kit/checkpoint-03-fit/report.html)
explain why we ran this check. Review the next fitting/data-growth decision in
[Issue #3](https://github.com/xiao312/DFODE-kit/issues/3). Use
[Research direction](https://github.com/xiao312/DFODE-kit/discussions/5) for scientific alternatives.

| Destination | Purpose |
| --- | --- |
| [Pages report](https://xiao312.github.io/DFODE-kit/) | Figures, complete HTML reports and downloadable metrics |
| [Project](https://github.com/users/xiao312/projects/1) | Experiment status and review gates; account access required |
| [Discussions](https://github.com/xiao312/DFODE-kit/discussions/5) | Scientific questions and alternatives |
| [Checkpoint 01](https://github.com/xiao312/DFODE-kit/issues/2) | Evidence, interpretation and acceptance of the first result |
| [Draft PR](https://github.com/xiao312/DFODE-kit/pull/4) | Source changes and test evidence |
| [Research hub](https://github.com/xiao312/DFODE-kit/issues/1) | Milestones and overall progress |

## Working agreements

- [Research protocol](Research-Protocol): quantities, comparisons and evidence requirements.
- [Review workflow](Review-Workflow): how to steer experiments without reviewing scattered files.
- [Reproduction and publication](Reproduction-and-Publication): commands, artifact boundaries and publishing.

This repository, Wiki, Discussions and Pages site are public. Publish scientific evidence only; keep credentials, raw authentication logs, private session histories and machine-specific configuration out.

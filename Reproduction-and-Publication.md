The synthetic audit runs independently of the production chemistry and training stack. Use the research branch and a separate Python environment. Heavy chemistry or training work belongs on approved compute resources after scheduler discovery, not a login node.

## Reproduce checkpoint 01

```bash
git switch research/precision-conditioned-increments
python -m pip install -r benchmarks/precision_conditioning/requirements.txt
python benchmarks/precision_conditioning/audit.py --dry-run
python benchmarks/precision_conditioning/audit.py --output runs/precision-conditioning/audit.json
python benchmarks/precision_conditioning/build_report.py runs/precision-conditioning/audit.json
python benchmarks/precision_conditioning/plot.py runs/precision-conditioning/audit.json
python -m pytest tests/test_precision_conditioning_audit.py tests/test_precision_conditioning_pages.py -q
```

The original numerical audit has seven focused tests. The Pages publisher has separate smoke tests. Full repository verification also needs the production dependencies, including Torch and Cantera; focused tests do not replace it.

## Build the review site

To reproduce checkpoint 02, use the research branch and a separate Python 3.10–3.13
environment. The pilot's [module README](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/benchmarks/precision_conditioning/reference/README.md)
gives pinned dependencies, commands and the one-CPU limit.

The completed run is `checkpoint02-20261008` on lh40902, under
`/data2/kexiao/work/projects/DFODE-kit/runs/reference-pilot/`.
It used one CPU, 4 GB memory and an isolated container. Do not overwrite the run.
The manifest records pilot source `4a94c51`; analysis provenance records `35c2a01`.
The checks share FP64 thermochemistry and do not prove arbitrary-precision accuracy.

```bash
python benchmarks/precision_conditioning/publish_pages.py runs/precision-conditioning/audit.json --output runs/research-pages --dry-run
python benchmarks/precision_conditioning/publish_pages.py runs/precision-conditioning/audit.json --output runs/research-pages
```

The publisher consumes the audit JSON and adjacent figure. It generates the landing page, complete report, downloadable audit and publication metadata. It does not upload files, invoke Git or access credentials.

Add `--reference-run runs/reference-pilot/checkpoint02-20261008` to include the
completed chemistry report. Only its HTML, summary, two figures and small analysis
provenance file are copied. Raw intervals and environment details are excluded.

## Deployment boundary

The current research site is served from the root of the `research-pages` branch. Publish only the generated site files to that branch, then check the GitHub Pages build and the public URLs. Keep scientific code on the research branch and review it through the draft PR; publishing a report does not merge the research code into `main`.

The repository also has an existing documentation Pages workflow. Before changing the repository-wide docs deployment, reconcile that workflow with this research site so one deployment does not replace the other unexpectedly. The current research deployment does not modify `main`.

Wiki content has its own Git history at `DFODE-kit.wiki.git`. Keep it a concise guide; use links to versioned source and checkpoint evidence instead of duplicating every experiment log.

## Checkpoint 03

The bounded learning module has a [local README](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/benchmarks/precision_conditioning/learning/README.md)
with the preparation, dry-run, training, report and read-only verification commands.
The completed server run is `runs/representation/checkpoint03-20261008` inside the
DFODE-kit project. Data source is `fb2595a`; training source is `30deff3`.
There are 384 raw intervals and 12 saved models. Keep weights and arrays outside Git.
The Pages publisher accepts `--learning-review <run>/review` and copies only the
HTML, measured summary and three selected figures.

## Checkpoint 03 training-fit diagnosis

The completed run is `runs/representation/fit-diagnostic-20261008` inside the
server project. Run source: `a1cbce3`; verification/report source: `4812904`.
This reused the accepted training arrays, not validation/test rows or new chemistry
solves. Twelve Adam fits and four direct linear-head controls took 59.74 seconds.
The [module README](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/benchmarks/precision_conditioning/learning/README.md)
contains dry-run, execution, replay and report commands.

`verify_fit.py` independently checks final scores and replays all 16 final models.
Curve samples retain species p99/max, not intermediate temperature maxima or weights.
Only the fixed 200/5000 checkpoints have full scores. Do not treat an intermediate
species-only pass as a complete pass. Raw arrays and weights remain outside Git.
The publisher accepts `--fit-review <fit-run>/review`, with an allowlist of HTML,
summary JSON and two figures. This is not checkpoint 04 (residual learning).

## Three-seed optimizer polishing

Run: `runs/representation/polish-20261008`; source `f9da1fe`; report/replay `443a5e9`.
Fifty-four bounded fits took 157.71 seconds on one CPU. They reused training data
only. `polish.py --dry-run` prints the prescribed matrix and limits. A strict
all-component stop saves passing weights; unsuccessful fits retain their lowest
maximum-error training checkpoint, not an arbitrary final iterate.

`verify_polish.py <run>` replays all 54 selected models. Add `--require-narrow
linear-head` to enforce the passing 12-case control gate. The same gate for
`adam-decay` or `lbfgs` returns failure. Code verification and scientific acceptance
are separate. All 45 focused server tests pass.

`polish_review.py <run>` exports a step-by-step report, one PNG and a compact summary.
Use `publish_pages.py ... --polish-review <run>/review` to include it in Pages.
Complete per-update histories, model weights and raw arrays remain outside Git.

## Flame-based CFD chemistry checkpoint

The [flame module](https://github.com/xiao312/DFODE-kit/blob/research/precision-conditioned-increments/benchmarks/flame_conditioning/README.md)
owns source extraction, bounded labels, reference checks, matched fits, replay,
historical-weight controls, and the reserved 2D test. Runs remain in the existing
DFODE-kit project. Original solver cases and environments are read-only inputs.

Historical checkpoints are converted only in a separate patched Torch 2.10.0
environment, with pinned wheel hashes, no network, and read-only input mounts.
The unchanged research/CFD runtimes consume numerical arrays, not old pickle.
Never upgrade the working CFD environment for this conversion.

The report uses the shared Data app runtime and versioned authored content.
`review_snapshot.py` compiles sanitized measured evidence. Pages receives the
compiled HTML, content-addressed JSON sidecar and matching build manifest.
Raw states, mechanisms, model weights and machine paths are not published.
The current report passed build and HTTP checks. Browser rendering was not
verified because no browser was connected; do not describe it as visually tested.

The 9 October checkpoint, including pressure diagnosis, is recorded at source `c5731b5`. Completed experiment
artifacts stay beneath `runs/flame-conditioning/` in the dedicated server project:

- `density200k-20261009/continuation-04/dataset`: completed larger dataset. Earlier
  continuation directories remain unchanged; the final manifest links them.
- `training-backbone-longer200k-20261009/results`: four matched primary fits.
- `training-density-repeat200k-20261009/results`: the fixed second-seed control.
- `heldout-20261009`: original strict-reference test and its stopped evaluator.
- `test-reference-diagnosis-20261009`: read-only diagnosis of the rejected labels.
- `heldout-recovered-20261009/dataset`: explicit reference-policy amendment,
  with unchanged signed labels and preserved strict acceptance mask.
- `heldout-scored-20261009`: independent recovery verification, fresh reference
  audit, all frozen-model scores, and independent score reconciliation.
- `input-support-20261009`: descriptive post-score input coverage check.
- `pressure-diagnostic-20261009/results`: 32 paired states with fresh checked
  labels after changing only pressure to the frozen training mean. This is a
  post-score diagnosis, not new validation or a model repair.
- `pressure-review-checks-20261009`: independent saved-reference/score checks
  and final full-suite XML results.
- `final-preservation-20261009`: latest read-only check of all 73 original file
  hashes and both copied CFD controls. The first check used the wrong container
  mount path and stopped without writing results. The corrected `/work` mount
  passed; no case dictionary was changed to bypass the check.

Use the module README for exact dry-run and verification interfaces. Reproduce
into new output directories; do not overwrite these completed or failed runs.
Do not rerun training against this now-inspected test and call it a fresh test.

The final full suite has 288 passes and the same seven pre-existing failures;
all 93 flame tests pass. Report compilation is separate from experiment
verification. Publication preserves generated bytes with scoped Git attributes,
then compares the public HTML and JSON SHA256 values with the build manifest.

The final directory-only inventory also found CVODE setup folders named for
20%, 40%, and 60% NH3 mixtures. The inspected folders contain initial fields,
not completed time snapshots. Their state values were not opened in this check.
Do not label them independent held-out cases from names alone. Check provenance,
runtime compatibility, and case-level splits before generating new trajectories.

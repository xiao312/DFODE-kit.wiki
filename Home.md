DFODE-kit research investigates whether error-budget-aware coordinates, residual approximation, stable reconstruction and controlled integration improve chemistry surrogates. This Wiki holds the shared protocol and review workflow; measured results live in linked checkpoints.

## Start reviewing

Open the [research report site](https://xiao312.github.io/DFODE-kit/) for the latest figures and HTML report. The first checkpoint is a synthetic representation audit, not a chemistry or model-training result. Across 1,169 pairs, 362 known increments disappear when added to the initial state in FP64.

The latest work is the [flame-based CFD chemistry checkpoint](https://xiao312.github.io/DFODE-kit/flame-conditioning/).
It uses the existing 59-species NH3/CH4 mechanism and flame states, with a fixed
temperature/volume chemistry step that matches the CFD interface. The report
explains reference checks, model comparisons, existing trained-model controls,
and the copied CVODE-only CFD run step by step.

The 50,000-candidate dataset is complete: 49,979 accepted training states and
1,019 validation states. Its validation inputs and labels match the smaller run
exactly. Matched larger-data fits are complete and verified. The conventional
model's validation heat-release relative RMS fell from 0.243 to 0.100; species
p99 fell from 258,086 to 114,208. All four targets improved on both measures.
The 200k data set is also complete: 199,873 training labels are accepted, with
127 exclusions retained in the records. Its 50k prefix and validation set match
exactly, and its 32-state reference audit passes. The primary four-target fit is
still running. The separate 2D test is still sealed.
A fixed second-seed conventional repeat also improves: species p99 changes from
269,377 to 111,176, and heat relative RMS from 0.237 to 0.109, between 10k and 50k.
The same fixed second seed now has a verified 200k fit: species p99 is 95,068 and
heat relative RMS is 0.1027. This is a smaller further gain; the strict species
budget is still not met. Both seeds are kept. This is a sensitivity check, not
a best-seed selection or full statistical ranking. See the
[data gate and first 200k result](https://github.com/xiao312/DFODE-kit/issues/3#issuecomment-6069276016).
No learned model has been installed in the CFD solver. The original solver,
environments, cases, and model files remain unchanged.

Two copied CVODE-only cases also completed the same 100-step restart with
different chemistry tolerances. Maximum final differences were 9.85e-6 K in
temperature and 1.97e-8 in species mass fraction. All 73 original file hashes
match. This is a short tolerance-sensitivity control, not neural CFD validation.
The report now includes checked NH3, CH4, NO, and OH diagnostics.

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

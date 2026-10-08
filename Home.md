DFODE-kit research investigates whether error-budget-aware coordinates, residual approximation, stable reconstruction and controlled integration improve chemistry surrogates. This Wiki holds the shared protocol and review workflow; measured results live in linked checkpoints.

## Start reviewing

Open the [research report site](https://xiao312.github.io/DFODE-kit/) for the latest figures and HTML report. The first checkpoint is a synthetic representation audit, not a chemistry or model-training result. Across 1,169 pairs, 362 known increments disappear when added to the initial state in FP64.

The latest result is the [three-seed optimizer-polishing test](https://xiao312.github.io/DFODE-kit/checkpoint-03-polish/report.html).
All methods now save passing one-example fits. Direct final-layer solving also
passes the eight-example sets across seeds. Neither iterative method passes those
sets, and no method passes all existing training rows. This is a partial milestone,
not evidence of accurate predictions on unseen states. The report explains when
to propose a 1k -> 4k -> 16k dataset ladder and why a large launch is not justified yet.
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

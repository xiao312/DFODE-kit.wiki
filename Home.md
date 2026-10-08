DFODE-kit research investigates whether error-budget-aware coordinates, residual approximation, stable reconstruction and controlled integration improve chemistry surrogates. This Wiki holds the shared protocol and review workflow; measured results live in linked checkpoints.

## Start reviewing

Open the [research report site](https://xiao312.github.io/DFODE-kit/) for the latest figures and HTML report. The first checkpoint is a synthetic representation audit, not a chemistry or model-training result. Across 1,169 pairs, 362 known increments disappear when added to the initial state in FP64.

The [checkpoint 02 chemistry pilot](https://xiao312.github.io/DFODE-kit/checkpoint-02/report.html) is now ready for review. It ran on lh40902. Of 3,024 species components, 3,012 passed the reference-agreement budget check. No model training has run. Review the excluded labels and next independent parent trajectories in [Issue #3](https://github.com/xiao312/DFODE-kit/issues/3). Use [Research direction](https://github.com/xiao312/DFODE-kit/discussions/5) for scientific alternatives.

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

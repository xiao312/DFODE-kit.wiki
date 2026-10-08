Use the [Pages site](https://xiao312.github.io/DFODE-kit/) as the reading entry point and the [Project](https://github.com/users/xiao312/projects/1) as the work queue. You steer the scientific choices; the coding agent prepares implementations, bounded experiments and evidence.

## Where to respond

| Your action | Destination |
| --- | --- |
| Ask a scientific question or propose an alternative | [Research Discussion](https://github.com/xiao312/DFODE-kit/discussions/5) |
| Accept, challenge or reprioritize a result | The linked checkpoint issue |
| Comment on an implementation | A line comment or review on the draft PR |
| Find the shared method or reproduction commands | This Wiki |
| See what is ready for review or waiting on a decision | The Project Review gate field |

## Checkpoint contents

Every checkpoint should include one question, the hypothesis, a bounded configuration and compute budget, source revision, reproduction command, figures or short videos, quantitative results, limitations and a concrete next decision. Include links to the full HTML report and raw metrics.

Explain each checkpoint step by step in short, direct sentences:

1. What do we want to learn?
2. What did each method do, and why was it needed?
3. What did we measure? Define units, denominators and technical terms before using them.
4. What do the results mean? Separate measured facts from interpretations.
5. What do they not establish, and what decision comes next?

For chemistry labels, say whether CVODES or direct Radau supplied the answer being
compared. Distinguish solver tolerance, estimated reference agreement, physical
prediction error and relative accuracy. Do not call the fraction passing a check
an accuracy percentage. Use ASD-STE100-style plain language without claiming formal compliance.

Upload selected images and short videos into the issue or discussion for convenient inline review. Keep large datasets, restart files and model weights in organized experiment storage; publish small manifests and checksums. Never upload raw server or authentication logs.

## Decision loop

Read the evidence, then comment with acceptance, correction or a requested follow-up. The agent records the decision in the checkpoint and adjusts the Project. A completed run is not automatically an accepted scientific result. Draft PRs remain draft until required verification and review are complete.

The Project is private by default even though its linked repository items are public. Its Status tracks execution; Review gate distinguishes scientific review, pending choices and incomplete verification.

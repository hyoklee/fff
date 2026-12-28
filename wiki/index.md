# Wiki Index

## Overview

- [Overview](overview.md) — the dataset, what holds and what does not, clio-core and ALCF models in one page
- [Schema](CLAUDE.md) — how this wiki is kept
- [Log](log.md) — what was done, newest first

## Reports (../doc)

- [2026-12-07 verification](../doc/20261207_abts_fff_thermal_clio_cae_verify.md) — ingest, claim checks, follow-up experiments
- [2026-12-08 ALCF models](../doc/20261208_abts_clio_agent_all_models.md) — clio-agent on four models, and the issues they found

## Sources

- [Paper](source-paper.md) — *Scientific Data* 2026; methods and the claims used as checks
- [RDR record](source-rdr-record.md) — doi:10.48804/B0CMEN: 564 files, 395.6 GB; v1 against v2
- [OMNI](source-omni.md) — `omni/abts_2026.omni.yaml` → tag `abts`, and why the model-written manifest cannot run

## Concepts — data

- [Paper vs data](concept-paper-vs-data.md) — verdict on every checked claim
- [Data pitfalls](concept-data-pitfalls.md) — what to fix before using the data
- [Expert labels](concept-expert-labels.md) — κ, unanimity, the 46.3% puzzle, agreement with measurements
- [Blank and hot frames](concept-blank-and-hot-frames.md) — NaN frames in prints 010 and 226; readings above 250 °C
- [Emissivity calibration](concept-emissivity.md) — ε = 0.814, and the fit that gives R² = 0.9933
- [Prediction baselines](concept-prediction-baselines.md) — 80% from the settings alone; what thermal data adds

## Concepts — clio-core and agents

- [Remote scanning](concept-remote-scanning.md) — checking 360 GB with range requests; ingest numbers
- [ALCF models](concept-alcf-models.md) — scores, failures, and the harness

## Related wikis

- [sub](https://github.com/hyoklee/sub) — Marlinks-NS DAS; the layout this repo follows
- [golf](https://github.com/hyoklee/golf) — MultiSenseGolf; the first user of the CAE `dataverse://` source

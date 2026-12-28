# Concept: paper vs data

Recomputed by [abts_verify.py](../bench/abts/abts_verify.py) →
[verify_full.json](../bench/abts/results/verify_full.json). Rerun on 2026-12-28
with identical output.

## Reproduced

| claim | paper | data |
|---|---|---|
| prints, unique combinations | 256, 256 | 256, 256 |
| Failure / Transition / Success | 73 / 108 / 75 | 73 / 108 / 75 |
| 1-1-1 ties, labelled Transition | 7 | 7 |
| Fleiss' κ | 0.49 | 0.4872 |
| Failure unanimity | 82.3% | 82.2% |
| emissivity fit | −104.21x + 84.848, R² 0.9933, ε 0.814 | −104.215x + 84.848, R² 0.9933, ε 0.8142 |
| recording time | 6 h 45 min | 6 h 45 min 05 s |
| PNG sampling | 1 Hz | frames 1, 33, 65, … |
| size | 335 GB | 335.2 GiB (360.0 GB) |

## Not reproduced, or imprecise

| claim | paper | data | note |
|---|---|---|---|
| total frames | 778,065 | 777,775 | HDF5 and MP4 agree with each other, print by print |
| PNG images | 24,361 | 24,425 | consistent with the HDF5 frame counts |
| Success unanimity | 46.3% | 50.7% | [likely explanation](concept-expert-labels.md) |
| Transition unanimity | 30.7% | 28.7% | 30.7% if the 7 ties are left out |
| print 226's 74 white frames | removed | still there, as NaN | [details](concept-blank-and-hot-frames.md) |
| array layout | (x, y, n) | (n, 480, 640) | frame axis first |
| missing thickness | null | 0 | since RDR v2 |
| skirt loops (Table 1) | 2 | `skirts = 1` in every G-code | found by the agents |

Mistakes in the tables and G-code are listed in
[concept-data-pitfalls.md](concept-data-pitfalls.md).

Source: [verification report](../doc/20261207_abts_fff_thermal_clio_cae_verify.md).

Related: [source-paper.md](source-paper.md).

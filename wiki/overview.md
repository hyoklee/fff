# Overview

**The dataset** ([source-paper.md](source-paper.md),
[source-rdr-record.md](source-rdr-record.md)).
- 256 single-wall ABS prints, each filmed by an infrared camera at 32 Hz.
- Every print has its own mix of print speed, fan speed, layer thickness and
  wall length.
- Three experts labelled each print Failure, Transition or Success.

**The paper's main claims hold**
([concept-paper-vs-data.md](concept-paper-vs-data.md)).
- Reproduced: class counts 73/108/75, κ = 0.487, the 7 ties, ε = 0.814,
  335 GiB, 6 h 45 min.
- Not reproduced: 778,065 frames (777,775), 24,361 PNGs (24,425), Success
  unanimity 46.3% (50.7%), and "removed" white frames, which are NaN frames.

**Before using the data** ([concept-data-pitfalls.md](concept-data-pitfalls.md)).
- Missing thickness values are stored as 0 in RDR v2.
- Two prints have NaN frames, and most recordings exceed 250 °C.
- Print 64's length and print 216's fan speed are wrong in the tables.

**What the labels mean** ([concept-expert-labels.md](concept-expert-labels.md)).
- Failure is objective: wall thickness alone gives AUC 0.995.
- No measurement separates Transition from Success. The experts disagree there
  too.

**Prediction** ([concept-prediction-baselines.md](concept-prediction-baselines.md)).
- The four settings alone give 80% accuracy and failure AUC 0.96. The paper
  reports no such baseline.
- A crude thermal feature adds about one point, within noise.

**clio-core** ([concept-remote-scanning.md](concept-remote-scanning.md)).
- CAE ingested the tables, G-code and one full recording in 112 s.
- Range requests checked all 256 recordings for blank frames with 1.82 GB of
  traffic, 0.5% of the total.

**ALCF models** ([concept-alcf-models.md](concept-alcf-models.md)).
- mistral-large-4 14/14, muse-spark-bf16 13/14, nemotron-35-super-vl 11/14,
  beam-1.0-fp8 0/14.
- The agents found real issues that the first verification had missed.

**Open.**
- Where 778,065 and 24,361 come from.
- Whether wall-aligned, time-resolved thermal features beat the settings-only
  baseline.

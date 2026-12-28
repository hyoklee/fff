# Log (newest first)

## 2026-12-28 — repo turned into an LLM wiki
- Moved all ABTS files here from [aurora](https://github.com/hyoklee/aurora) (at
  8db709b), with the same relative paths: `bench/abts/`, `data/abts/`, two OMNI
  files, and the paper and two reports in `doc/`. The earlier git history stays
  in aurora.
- `cte_abts.py` now imports `cte_read` from this repo instead of `cte_golf` from
  golf. The two readers are the same apart from the default tag prefix.
- The agent harness takes its Stop hook from `~/aurora`, and also locks this
  wiki, the README, both reports, `agent_runs/` and the scorer.
- Reran `abts_verify.py` and `measure_vs_label.py` from here: output identical to
  the stored results.
- Wrote this wiki after [sub](https://github.com/hyoklee/sub).

## 2026-12-08 — ALCF models, blank-frame scan
- clio-agent on four models (aurora 6982422): mistral-large-4 14/14.
- Scanned all 256 recordings: NaN frames only in prints 010 and 226 (243e9b9).
- Compared RDR v1 and v2 (2c426ed).

## 2026-12-07 — ingest and verification
- Ingested the dataset with CAE and checked the paper's claims (aurora 9644458,
  dac16ef).
- Baseline from the settings alone (b830083); measurements against labels
  (6ebc643); MP4 frame counts (861c217).

## 2026-12-05 — start
- Added the paper, a model-written manifest and a round-trip test file (aurora
  b20c570).

# ABTS FFF Wiki — Schema

This wiki documents the ABTS infrared dataset of FFF prints (*Scientific Data*
2026, doi:10.1038/s41597-026-08207-x; data: KU Leuven RDR
doi:10.48804/B0CMEN). It covers three things:
- what the data shows against the paper;
- how the data is ingested into clio-core with CAE;
- how ALCF models check the paper through clio-agent.

The pattern is [../llm-wiki.md](../llm-wiki.md), as in
[sub](https://github.com/hyoklee/sub). The LLM maintains every file under
`wiki/`. Raw sources are never modified: the paper `../doc/abts.pdf`, the dated
reports in `../doc/`, and the RDR files, which are not stored in git.

## Directory layout

```
wiki/
  CLAUDE.md              ← this file (schema)
  index.md               ← catalog of all wiki pages
  log.md                 ← append-only event log, newest first
  overview.md            ← high-level synthesis
  source-*.md            ← one page per raw source (paper, RDR record, OMNI)
  concept-*.md           ← reusable concept pages
```

Long reports live in `../doc/`, with a `YYYYMMDD_` prefix. Code, results and
runs live in `../bench/abts/`, and OMNI files in `../omni/`.

## Page conventions

- GitHub-flavored markdown, linked with `[text](file.md)`.
- A source page lists: origin, size, structure, and the clio-core tags it
  becomes.
- A concept page lists: definition, numbers with their source, and related
  pages.
- Name the script and result file behind every number (`../bench/abts/`):
  - `abts_verify.py` → `results/verify_full.json`;
  - `param_baseline.py` → `results/param_baseline.json`;
  - `measure_vs_label.py` → `results/measure_vs_label.json`;
  - `h5_remote_scan.py`, `mp4_remote_scan.sh`, `h5_remote_nanscan.py` →
    `results/{h5,mp4,nan}_scan.csv`;
  - `score_agents.py` → `results/agents.json`.
- When a claim contradicts the paper, say so on the page and in
  [concept-paper-vs-data.md](concept-paper-vs-data.md).
- When a report is imprecise, leave it as it is and correct it here.

## Workflows

### Ingest a new source
1. Add or extend an OMNI file in `../omni/`.
2. Start the runtime (`clio_abts.yaml`, port 9713) and run `clio-cae`.
3. Check the manifest with `cte_read.manifest()`; the current OMNI gives 307
   rows.
4. Write `source-<name>.md`, update the affected concept pages and `index.md`,
   and add to `log.md`.

### Run the agent benchmark
1. Run `run_agent_abts.sh <model>`. It locks the results, reports, wiki, README
   and other runs with `chmod 000` while the agent works, and restores them on
   exit. Add any new file that holds answers to that list.
2. Score with `score_agents.py`, and read every answer too.
3. Write a dated report, then update
   [concept-alcf-models.md](concept-alcf-models.md) and `log.md`.

### Answer a query
1. Read `index.md`, then the pages it points to.
2. If the answer is new and durable, file it on a concept page and log it.

### Lint
- Pages with no inbound link.
- Numbers that disagree with the files in `results/`.
- A new RDR version (v2.0 was used here).

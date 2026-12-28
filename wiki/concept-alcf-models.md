# Concept: ALCF models on ABTS through clio-agent

**Task** ([prompt.txt](../bench/abts/prompt.txt)). Identify the paper's main
claims, check them against the data in clio-core, and report inconsistencies. No
hints are given. clio-agent 0.9.7, 2026-12-08.

**Scores** ([agents.json](../bench/abts/results/agents.json), 14 reference
findings):

| model | score | wall | note |
|---|---|---|---|
| mistral-large-4 | **14/14** | 26 min | most thorough; read all 257 G-code files |
| muse-spark-bf16 | 13/14 | 13 min | the miss is only the scorer's regex (50.67 for 50.7) |
| nemotron-35-super-vl | 11/14 | 4 min | really 12/14; one wrong verdict, on R² ([why](concept-emissivity.md)) |
| beam-1.0-fp8 | 0/14 | 8 and 6 min | two tries, no deliverables; wrote tool calls as text |

**What they found that the first check had missed.** All confirmed independently:
- print 216's fan speed, the 39 misnamed G-code files and the duplicate file;
- print 1's different slicing, and `skirts = 1` everywhere;
- print 226's 312 partly NaN frames;
- a likely origin for the 46.3%
  ([concept-expert-labels.md](concept-expert-labels.md)).

**Lessons.**
- An open "find what is wrong" task separates the models more than a fixed
  figure does.
- A regex score needs a human read: two of the four scores were too low.
- One run per model (two for beam), so small gaps mean little.

**Harness** ([run_agent_abts.sh](../bench/abts/run_agent_abts.sh)).
- Each run gets its own workspace outside the repo, a 75 min cap, and a Stop hook
  that sends the agent back at most 3 times while a deliverable is missing.
- Everything holding answers is locked with `chmod 000` during a run. On
  2026-12-28 this wiki, the README, both reports, `agent_runs/` and the scorer
  were added to the lock list. The new list has not been used in a run yet.
- The Stop hook script stays in `~/aurora/bench/icecube7`; `ABTS_STOP_HOOK_PY`
  overrides the path.
- **The repo is public.** The prompt forbids downloads, but nothing blocks an
  agent from finding the answers online.

Source: [model report](../doc/20261208_abts_clio_agent_all_models.md).

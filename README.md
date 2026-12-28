# fff

Fused filament fabrication (FFF): checking a thermal-image dataset of 3D prints
against its paper.

This is an LLM wiki for the **ABTS dataset**:
- the paper: Abts et al., "An infrared thermal image dataset for failure
  detection in fused filament fabrication", *Scientific Data* (2026),
  [doi:10.1038/s41597-026-08207-x](https://doi.org/10.1038/s41597-026-08207-x)
  ([doc/abts.pdf](doc/abts.pdf));
- the data: KU Leuven RDR
  [doi:10.48804/B0CMEN](https://doi.org/10.48804/B0CMEN) (CC-BY-4.0), 564
  files, 395.6 GB.

It follows the [LLM wiki pattern](llm-wiki.md) used by
[sub](https://github.com/hyoklee/sub), [golf](https://github.com/hyoklee/golf)
and [well](https://github.com/hyoklee/well). Start at
[wiki/index.md](wiki/index.md).

## Results

- **Paper vs data**
  ([report](doc/20261207_abts_fff_thermal_clio_cae_verify.md)). The main claims
  hold: 256 prints, labels 73/108/75, Fleiss' κ 0.487, emissivity 0.814, 335 GiB
  and 6 h 45 min. Several details do not:
  - 777,775 frames, not 778,065; 24,425 PNGs, not 24,361;
  - unanimity for Success is 50.7%, not 46.3%;
  - print 226's 74 "removed" frames are still there, as NaN. Print 010 has 8
    more that the paper does not mention;
  - print 216 was printed at 14% fan, not 71%.
- **Settings alone predict the label.** Four process parameters give 80%
  three-class accuracy and AUC 0.96 for failure. A thermal model has to beat
  that.
- **clio-core.** CAE and range requests checked all 256 recordings without
  downloading the 360 GB.
- **ALCF models through clio-agent**
  ([report](doc/20261208_abts_clio_agent_all_models.md)): mistral-large-4 14/14,
  muse-spark-bf16 13/14, nemotron-35-super-vl 11/14, beam-1.0-fp8 0/14. The
  agents also found real data issues that the first check had missed.

## Layout

| Path | What |
|---|---|
| `wiki/` | the LLM-maintained wiki ([schema](wiki/CLAUDE.md)) |
| `doc/` | the paper and dated reports |
| `omni/` | the CAE OMNI file, and the model-written manifest it replaced |
| `bench/abts/` | runtime config, analysis and scan scripts, agent harness, results, agent runs |
| `data/abts/` | a small HDF5 round-trip test file |

## Reproduce

```bash
source bench/abts/clio_env.sh
clio_run start &                              # private runtime, port 9713
clio-cae omni/abts_2026.omni.yaml             # ingest from KU Leuven RDR
python bench/abts/cte_abts.py export <dir>    # files back out of clio-core
R=bench/abts/results
python bench/abts/abts_verify.py <dir> $R/h5_scan.csv $R/png_names.txt
```

`bench/abts/run_agent_abts.sh <model>` also uses the Stop hook in
[aurora](https://github.com/hyoklee/aurora) (`~/aurora/bench/icecube7`).

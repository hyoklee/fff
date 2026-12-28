# Concept: prediction baselines

The paper offers the data for early failure prediction. How much do the settings
explain with no thermal data at all?

| inputs (random forest, 5-fold CV) | accuracy | Failure-vs-rest AUC |
|---|---|---|
| majority class | 0.422 | – |
| four settings + derived layer time | **0.801 ± 0.010** | **0.963** |
| centre-patch thermal features only | 0.689 ± 0.017 | 0.931 |
| settings + thermal features | 0.811 ± 0.017 | 0.966 |
| measurements only | 0.788 ± 0.007 | – |
| settings + measurements | 0.846 ± 0.007 | – |

Sources: [param_baseline.json](../bench/abts/results/param_baseline.json),
[thermal_patch_vs_params.json](../bench/abts/results/thermal_patch_vs_params.json),
[measure_vs_label.json](../bench/abts/results/measure_vs_label.json). The
measurements are taken after the print, so those rows are not predictions.

**What drives quality.**
- **Fan speed** dominates: Spearman ρ = +0.66. The mean label score (0 = Failure,
  2 = Success) rises from 0.09 at 0% fan to 1.59 at 100%.
- Slower printing (−0.26) and longer walls (+0.25) help as well. Each gives a
  layer more time to cool.
- Layer thickness is not monotonic: best at 0.05 mm, worst at 0.2 mm.

**Consequences.**
- A thermal model must beat about 80% accuracy and AUC 0.96 to show that the
  images add anything.
- The thermal features tried were crude: one fixed patch per recording. They
  carry signal but add only about one point to the settings, within noise.
- **Next step:** wall-aligned, time-resolved features, using only the early part
  of a print. Otherwise it is not *early* prediction.

**Gap.** The script behind `thermal_patch_vs_params.json` is not in the repo.

Source: [verification report](../doc/20261207_abts_fff_thermal_clio_cae_verify.md)
§6.1, §6.2 and §6.4b.

Related: [concept-expert-labels.md](concept-expert-labels.md),
[concept-data-pitfalls.md](concept-data-pitfalls.md).

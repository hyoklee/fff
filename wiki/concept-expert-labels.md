# Concept: the expert labels

**Agreement** ([verify_full.json](../bench/abts/results/verify_full.json)).
Fleiss' κ = 0.487, moderate. All 256 labels match the majority vote.

| class | prints | unanimous | share | paper |
|---|---|---|---|---|
| Failure | 73 | 60 | 82.2% | 82.3% |
| Transition | 108 | 31 | 28.7% | 30.7% |
| Success | 75 | 38 | 50.7% | 46.3% |

**The 46.3% puzzle.** The paper's figures equal 31/101 and 38/82. Those are the
class sizes if the 7 tied prints had still been labelled Success instead of
Transition. The arithmetic is exact, but it is a hypothesis: no deposited file
has such labels. mistral-large-4 found it
([concept-alcf-models.md](concept-alcf-models.md)).

**Do measurements agree with the labels?**
([measure_vs_label.json](../bench/abts/results/measure_vs_label.json), medians)

| measurement | Failure | Transition | Success | AUC, Failure vs rest |
|---|---|---|---|---|
| wall thickness (mm) | 1.263 | 0.548 | 0.529 | 0.995 |
| top length / nominal | 0.697 | 0.961 | 0.949 | 0.950 |
| weight (mg) | 90.0 | 99.8 | 106.3 | 0.678 |

- **Failure is objective.** A collapsed wall is about 2.4× thicker, and its top
  is about 30% short.
- **Transition against Success is a judgement.** Thickness and length are nearly
  the same for both, and the experts disagree most there.

**One expert's ratings** (RDR v1): F 65 / T 98 / S 93. They match the final
label on 83.6% of prints.

Source: [verification report](../doc/20261207_abts_fff_thermal_clio_cae_verify.md)
§3, §6.2, §6.6 and §7.

Related: [concept-prediction-baselines.md](concept-prediction-baselines.md).

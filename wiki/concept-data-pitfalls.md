# Concept: data pitfalls

Fix or allow for these before using the dataset.

| where | problem | what to do |
|---|---|---|
| `04_Res_Overview.xlsx` (v2) | 65 missing thickness points are stored as 0 | treat 0 as missing, or failed prints look thinner than they are |
| overview, print 64 | `Length` 12.5 mm; the DoE table and G-code say 10 | use 10 |
| DoE table, print 216 | fan 71%; the G-code sets 14% (`M106 S35.7`) | use 14% for what was printed |
| G-code, prints 65–103 | 39 files named `SW10_…`, but the wall is 12.5 mm | trust the DoE length, not the name |
| G-code, print 57 | `SW10_057_t1` is a byte-for-byte copy | ignore it: 257 files, 256 prints |
| G-code, print 1 | sliced with a 0.05 mm first layer and the fan off for 4 layers | an outlier in setup |
| recordings 010 and 226 | NaN frames | use NaN-aware statistics |
| most recordings | readings above the stated 250 °C | do not clip at 250 |
| `01_Doc_Cal_Result.xlsx` | a stale cell gives ε = 0.7937 | use 0.814 |
| HDF5 | the frame axis comes first | index as `[frame, row, column]` |

**Effect on our own results.** [param_baseline.py](../bench/abts/param_baseline.py)
corrects print 64 but still uses 71% fan for print 216. That is one print of
256.

Sources: [verification report](../doc/20261207_abts_fff_thermal_clio_cae_verify.md)
§3, §6 and §7; [model report](../doc/20261208_abts_clio_agent_all_models.md).

Related: [concept-blank-and-hot-frames.md](concept-blank-and-hot-frames.md),
[source-rdr-record.md](source-rdr-record.md).

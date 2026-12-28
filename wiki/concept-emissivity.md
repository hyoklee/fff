# Concept: emissivity calibration

**Procedure (paper).** Hold the nozzle at 25–250 °C in 25 °C steps, record about
3 s at each of four emissivity settings (0.7, 0.8, 0.9, 1.0), and find the
setting where the average error is zero.

**Reproduced** from the 40 raw `.dat` files
([verify_full.json](../bench/abts/results/verify_full.json)):

| ε setting | 0.7 | 0.8 | 0.9 | 1.0 |
|---|---|---|---|---|
| mean error (°C) | +12.80 | −0.12 | −8.46 | −19.16 |

The fit is −104.215x + 84.848, with R² = 0.9933 and ε = 0.8142.

**R² depends on what is fitted.** The paper fits the four mean errors. Fitting
all 40 points gives the same line but R² = 0.644, as nemotron-35-super-vl got.
It wrongly called the paper's value misreported
([concept-alcf-models.md](concept-alcf-models.md)). The high R² describes the
averages, not the spread of single readings.

**Per temperature.** The zero-error ε runs from 0.765 (125 °C) to 0.865 (100 °C)
with no clear trend, which supports the paper's single value. The 25 °C fit is
meaningless (−7.25).

**Smaller oddities.** The files use two sampling steps, 0.03125 and 0.05 s, with
60 to 96 frames each. mistral-large-4 reported `01_Doc_Cal_100_0.9.dat` as out
of order with its neighbours; that was not rechecked.

Source: [verification report](../doc/20261207_abts_fff_thermal_clio_cae_verify.md)
§3.

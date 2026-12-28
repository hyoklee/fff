# Concept: blank frames and readings above 250 °C

**Blank frames**, from one 15×20-pixel patch at the image centre in every frame
of all 256 recordings ([nan_scan.csv](../bench/abts/results/nan_scan.csv)):

| print | frames | all-NaN | which |
|---|---|---|---|
| 010 | 4,647 | 8 | 3739–3746, mid-recording |
| 226 | 3,489 | 74 | 3416–3489, the tail |

- The paper says print 226's frames were removed from the MP4 and the HDF5.
  They are blanked in the HDF5, and the MP4 still has all 3,489 frames.
- The paper does not mention print 010's.
- Read in full, print 226 also has 312 partly NaN frames (1–245 pixels each).
  The scan covers only the centre patch, so other prints could have such pixels
  elsewhere.

**Hot readings.**
- The centre patch exceeds 250 °C in 172 of 256 prints, up to 275.1 °C. The
  camera range was set to 0–250 °C and the nozzle to 250 °C.
- It is more common with little cooling: 91% of prints at 0–14% fan, 47% at
  85–100%.
- The likely cause is the nozzle or fresh strand seen at ε = 0.814. This was not
  tested.
- In print 226, 1,881 of 3,489 frames have a pixel above 250 °C.

Source: [verification report](../doc/20261207_abts_fff_thermal_clio_cae_verify.md)
§6.3, §6.4 and §7.

Related: [concept-remote-scanning.md](concept-remote-scanning.md),
[concept-emissivity.md](concept-emissivity.md).

# Source: the paper

**Origin.** Abts, Wu, Zhang, Danneels, Nair, Verbeke and Ferraris, "An infrared
thermal image dataset for failure detection in fused filament fabrication",
*Scientific Data* (2026),
[doi:10.1038/s41597-026-08207-x](https://doi.org/10.1038/s41597-026-08207-x).
Copy: [../doc/abts.pdf](../doc/abts.pdf), the "Article in Press" version,
CC BY-NC-ND 4.0. It is a data descriptor, so its claims are about the dataset.

**Setup.**
- Prusa i3 MK3 printer with ABS filament. Nozzle at 250 °C, bed at 100 °C.
- Optris PI640 infrared camera: 640×480 pixels, 32 Hz, range set to 0–250 °C,
  accuracy ±2 °C or ±2%.
- Single walls 0.4 mm deep, 12 mm high and 10–20 mm long.

**Design** (Table 2). A generalized subset design keeps a quarter of the 8×8×4×4
combinations:

| variable | levels |
|---|---|
| print speed (mm/s) | 20, 37, 54, 71, 88, 105, 122, 140 |
| fan speed (%) | 0, 14, 28, 42, 57, 71, 85, 100 |
| layer height (mm) | 0.05, 0.1, 0.2, 0.3 |
| wall length (mm) | 10, 12.5, 15, 20 |

**Labels.** Three experts vote, and the majority decides. Each print is also
weighed, and its thickness and length are measured at three points each.

## Claims checked

Verdicts are in [concept-paper-vs-data.md](concept-paper-vs-data.md).

| where | claim |
|---|---|
| Abstract | 335 GB, 256 HDF5 files, 778,065 frames, 24,361 PNGs, 6 h 45 min |
| Methods | 256 unique parameter combinations; missing thickness points set to null |
| Data Record | HDF5 dimensions x, y, n; PNGs at 1 Hz |
| Technical Validation | 73 Failure, 108 Transition, 75 Success; 7 ties; κ = 0.49 |
| Technical Validation | unanimity 82.3% / 30.7% / 46.3% (F/T/S) |
| Technical Validation | y = −104.21x + 84.848, R² = 0.9933, ε = 0.814 |
| Technical Validation | 74 white frames of print 226 removed from the MP4 and HDF5 |

**Limits the authors state.** Single walls only; no labels for specific defects
such as warping; no synchronized printer telemetry; some frames are out of
focus, and none were rejected.

**Not checked here.** The blur metric (Fig. 6).

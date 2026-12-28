# Source: the KU Leuven RDR record

**Origin.** [doi:10.48804/B0CMEN](https://doi.org/10.48804/B0CMEN), CC-BY-4.0.
RDR is a Dataverse. Version 2.0 was used: 564 files, 395.6 GB.

| path | what |
|---|---|
| `01_Documentation/` | DoE table, CAD files, 40 calibration `.dat` files, pictures |
| `02_G-code.zip` | 257 G-code files for 256 prints |
| `03_Raw_IR_Data/` | 256 HDF5 recordings, 360.0 GB (335.2 GiB) |
| `04_Results/04_Res_Overview.xlsx` | settings, votes, labels, measurements (sheet `Tabelle1`) |
| `04_Results/04_Res_Reduced_png.zip` | 24,425 print PNGs at 1 Hz, 3.56 GB |
| `04_Results/04_Res_Video/` | 256 MP4s, H.264, 640×480 at 32 fps |

**Recordings.** Each holds one dataset, `temperature`: float64, gzip, shape
(n, 480, 640) with the frame axis first. There are 693 to 11,318 frames per
print ([h5_scan.csv](../bench/abts/results/h5_scan.csv)). The MP4s have the same
frame counts ([mp4_scan.csv](../bench/abts/results/mp4_scan.csv)).

**Versions.** v1 (2026-07-16) and v2 (2026-08-17) differ only in
`04_Res_Overview.xlsx`:
- v2 added the vote columns.
- v2 turned 65 empty thickness cells into 0
  ([concept-data-pitfalls.md](concept-data-pitfalls.md)).
- v1 has an extra sheet with one expert's own ratings
  ([concept-expert-labels.md](concept-expert-labels.md)).

**Column names.** The DoE table's id column is `Sampel nr.`, and the overview's
is `Sample nr.`.

Related: [source-omni.md](source-omni.md).

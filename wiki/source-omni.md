# Source: the OMNI file (RDR → clio-core)

[abts_2026.omni.yaml](../omni/abts_2026.omni.yaml) reads
`dataverse://rdr.kuleuven.be/doi:10.48804/B0CMEN` into `iowarp::abts`. It takes:
- the README, DoE table, results overview, calibration and CAD files;
- the G-code, range-read out of its zip;
- one full recording, print 226, which has the "removed" frames.

**Tags.** 307 manifest rows:
- `abts/<path>`: 306 files as bytes, 18 MB;
- `abts/<path>.h5/temperature`: print 226 decoded, (3489, 480, 640) float64,
  8.57 GB;
- `abts`: the `manifest` blob.

**Reading back.** [cte_read.py](../bench/abts/cte_read.py) has `manifest()`,
`read_bytes(tag)`, `read_array(tag)` and `read_csv(tag)`.
[cte_abts.py](../bench/abts/cte_abts.py) exports the files and computes print
226's frame statistics.

**Runtime.** [clio_abts.yaml](../bench/abts/clio_abts.yaml): port 9713, RAM tier
only.

## The model-written manifest

[abts_2026_manifest.yaml](../omni/abts_2026_manifest.yaml) was generated from the
paper by gpt-oss-120b, and it **cannot run**. It guesses the sheet name
(`Sheet1`), wrong paths and a `.hdf5 file name` column that does not exist. It
omits the vote columns and gives the article's licence for the data. It also
lists `hdf5_structure: passed`, which the wrong paths make hard to believe.
Lesson: check a generated manifest against the repository listing.

Related: [concept-remote-scanning.md](concept-remote-scanning.md).

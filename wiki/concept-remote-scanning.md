# Concept: checking 360 GB without downloading it

**Idea.** Resolve each file's Dataverse link once, then read only the needed
bytes with HTTP range requests.

| question | read | cost |
|---|---|---|
| shape of every recording | HDF5 headers, 256 KiB each | 256 requests, about 25 min |
| frames in every MP4 | container headers, with ffprobe | about 2.5 s per file |
| members of three zips | zip directories | 13 requests, 3.3 MB, 6.8 s |
| NaN and hot frames in every recording | one chunk column, all frames | 27,724 requests, 1.82 GB (0.5%) |

Scripts: [h5_remote_scan.py](../bench/abts/h5_remote_scan.py),
[mp4_remote_scan.sh](../bench/abts/mp4_remote_scan.sh),
[h5_remote_nanscan.py](../bench/abts/h5_remote_nanscan.py).

**Why the patch scan is cheap.** Chunks are 15×20 pixels and many frames deep, so
one column of chunks follows a patch through the whole recording. The trade-off
is that it sees only that patch.

**CAE ingest** ([source-omni.md](source-omni.md)).
- `clio-cae` returned in 112 s ([log](../bench/abts/runs/clio_cae_omni.log)), and
  a later re-ingest in 73 s.
- Print 226's decoded array (8.57 GB) read back from clio-core in 10.6 s. The
  agents measured 9.0–9.9 s.
- The 306 exported files were byte-identical to the staged ones.
- The `dataverse://` source, written for
  [golf](https://github.com/hyoklee/golf), worked unchanged on this second
  Dataverse host.

Source: [verification report](../doc/20261207_abts_fff_thermal_clio_cae_verify.md)
§2, §5, §6.3 and §6.4.

Related: [concept-blank-and-hot-frames.md](concept-blank-and-hot-frames.md).

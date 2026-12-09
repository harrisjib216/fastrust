# arroyo (crash-resumable Parquet streaming to S3, Rust, PyPI: arroyo-python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [S3-compatible object storage](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT OR Apache-2.0` · 🟢 active

> Crash-resumable Parquet streaming to S3 that writes about 1.7-2x faster than pyarrow's S3FileSystem and reads slower than obstore.

| | |
|---|---|
| **Beats** | pyarrow ParquetWriter/ParquetFile over pyarrow's S3FileSystem (and obstore) |
| **Claimed result** | write 219 vs pyarrow 116 MiB/s (About 2×) and obstore 134; read 261 vs pyarrow 166, obstore 287 MiB/s |
| **Workload** | Write and read one 20,000,000-row (801 MiB) Parquet file to a local S3-compatible server |
| **Metric** | MiB/s, mean of three runs |
| **Hardware** | Apple M3 Pro, 12 cores |
| **OS** | macOS |
| **Toolchain** | Python 3.12.10, pyarrow 26.0.0, obstore 0.12.1, arroyo 0.1.0 |
| **Last commit** | 2026-11-01 |
| **Platforms** | CPython wheels |
| **Install** | pip install arroyo-python |
| **Links** | [repository](https://github.com/4thel00z/arroyo-python) · [documentation](https://pypi.org/project/arroyo-python/) · [benchmark](https://github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff030f852953421/benchmarks/results/throughput.json) |

## Verdict

The README table matches the means of the three runs in the committed benchmarks/results/throughput.json: writes 219 MiB/s for arroyo vs 116 for pyarrow and 134 for obstore; reads 261 vs 166 and 287. One 801 MiB Parquet file of synthetic columns was written to and read from a local RustFS S3 server, with every library at its defaults (all snappy). The write lead holds in each run, but the arroyo mean is lifted by one 260 MiB/s run (the other two are 202 and 197). Taking median runs, the lead is about 1.7x (derived from page data) rather than 2x. Reads use concurrency=8 and lose to obstore. The server is local Docker on the same laptop, so network latency to real S3 is not tested.

**Why tier A:** Public script, committed JSON with versions, stated hardware (Apple M3 Pro, 12 cores) and method; first-party.

## Use it when

- You stream Parquet to S3 and need uploads a different process can finish after a crash

## Skip it when

- You mainly read Parquet from S3 (obstore was faster)

## How it is fast

Encodes row groups in Rust and streams them as parts of one multipart upload, with concurrent ranged reads on the way back.

## What it costs

- One writer per upload state; abandoned uploads cost storage until aborted

## Problems with the evidence

- Local RustFS server, not real S3 latency
- 2x write is a mean lifted by one run
- Reads use 8 concurrent requests

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | **arroyo** | 219 | 261 | | pyarrow | 116 | 166 | | obstore | 134 | 287 |
>
> — [github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff0…](https://github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff030f852953421/README.md)

> Apple M3 Pro, 12 cores, 20,000,000 rows (801 MiB of Arrow data) per file, pyarrow 26.0.0, obstore 0.12.1, arroyo 0.1.0. arroyo reads with `concurrency=8`; the obstore baseline reads through pyarrow's own multithreaded decoder.
>
> — [github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff0…](https://github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff030f852953421/README.md)

> **About 2× pyarrow on writes** (219 vs 116 MiB/s), with parallel reads
>
> — [github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff0…](https://github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff030f852953421/README.md)

> against a local S3-compatible server (RustFS in Docker) with every library at its defaults. Numbers are the mean of three runs
>
> — [github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff0…](https://github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff030f852953421/README.md)

> "seconds": 3.0826672499533743
>
> — [github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff0…](https://github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff030f852953421/benchmarks/results/throughput.json)

> "python": "3.12.10"
>
> — [github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff0…](https://github.com/4thel00z/arroyo-python/blob/2a8c16d532c4aa64e522518f8ff030f852953421/benchmarks/results/throughput.json)

</details>

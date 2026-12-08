# Vortex (columnar file format)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Arrow and Parquet](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Columnar file format with cascading lightweight encodings; its own benchmarks show 19-35x faster random access and 7x faster decoding than Parquet, below its 100x and 10-20x headlines.

| | |
|---|---|
| **Beats** | Apache Parquet written by the parquet crate (parquet-rs 59) with zstd level 3 and a page index, scanned through the parquet crate directly and through DataFusion 55 and DuckDB 2.0 |
| **Claimed result** | Claimed: 100x faster random access reads (vs. modern Apache Parquet), 10-20x faster scans, 5x faster writes; earlier, random access up to 200x faster than Parquet. Measured (bench.vortex.dev, build ef7c363): write throughput 2070 vs 1094 MB/s and scan throughput 13.75 vs 3.45 GB/s aggregate, "encode 2.6× · decode 7.1× faster than Parquet" by geomean; random access from NVMe hot 1.63 vs 56.32 ms and cold 3.15 vs 56.73 ms ("hot 35× · cold 19×"); file size 3% smaller than Parquet (zstd); ClickBench DuckDB 1.6× and DataFusion 1.6× faster; TPC-H on S3 at SF=100 DuckDB 2.8× slower and DataFusion 1.1× faster, at SF=10 DuckDB 1.4× slower. Separate ClickBench post: DuckDB + Vortex about 2x faster than DuckDB + Parquet by geometric mean |
| **Workload** | Encode and scan of benchmark datasets; take (random row lookup) on several datasets from local NVMe and S3, with the file kept open (hot) or reopened per lookup (cold); ClickBench, TPC-H and TPC-DS at scale factors 1 to 100 through DataFusion and DuckDB, page cache dropped before each query, median of 3 to 10 runs. |
| **Metric** | throughput, latency (random access) and query time |
| **Hardware** | AWS c8gd.metal-24xl (Graviton4, arm64), local NVMe and S3 in us-east-1 |
| **Toolchain** | -C target-cpu=native; rustc version not stated (the crate's MSRV is 1.95) |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | portable Rust (MSRV 1.95); Python, Java and C bindings, DuckDB core extension, DataFusion and Spark integrations |
| **Install** | cargo add vortex (0.96.0; file format stable since 0.36.0, library API still changing) |
| **Links** | [repository](https://github.com/vortex-data/vortex) · [documentation](https://docs.rs/vortex) · [benchmark](https://bench.vortex.dev/) |

## Verdict

Vortex's own continuous benchmarks show real but smaller gains than its headline: random access 19x-35x faster than Parquet from local NVMe and less from S3 (the README says 100x, an older post up to 200x), decode 7.1x and encode 2.6x faster (claimed 10-20x scans and 5x writes), and files 3% smaller. Whole SQL queries are 1.6x faster on ClickBench and mostly 1.2x-1.8x faster on local TPC-H and TPC-DS, but from S3 DuckDB runs TPC-H at scale factors 10 and 100 1.4x and 2.8x slower with Vortex.

**Why tier A:** First-party, but the benchmark harness is in the public repository, runs on every push, and the methodology page states the machine (AWS c8gd.metal-24xl, Graviton4), target-cpu=native, engine versions and the Parquet writer settings.

## Use it when

- Point lookups and sampling by row (training data, feature stores), where the gap over Parquet is widest
- Scan-heavy analytics on local NVMe through DataFusion or DuckDB, where whole queries ran 1.2x-1.8x faster
- You control both writer and reader and can adopt a newer format

## Skip it when

- Data must be readable by tools that only speak Parquet, which is still most of the ecosystem
- Queries run through DuckDB against S3, where TPC-H at scale factors 10 and 100 ran 1.4x and 2.8x slower than with Parquet
- You need a library API that will not change: the file format is stable, the Rust API is not

## How it is fast

Instead of Parquet's general-purpose block compression (zstd or snappy over encoded pages), Vortex picks a cascade of lightweight encodings per chunk (FastLanes bit-packing, FSST for strings, ALP for floats, run-end and dictionary) that decode with SIMD and can be filtered and sliced without decompressing. Those encodings support reading a single value, and the footer is FlatBuffers that is used without parsing, so a lookup touches only the bytes for its rows; zone maps on fixed 8K-row chunks let scans skip data. Layouts are chosen to need one or two round trips to object storage where Parquet readers usually need three.

## What it costs

- A young format with far less tool support than Parquet
- The library API still changes between minor releases; files are only guaranteed readable from 0.36.0 on
- A large dependency tree and many unsafe blocks in the encoding kernels

## Problems with the evidence

- bench.vortex.dev is a live dashboard rebuilt on every push; the quoted numbers are from build ef7c363 and will drift
- S3 results are noisy: two fetches of the same build on the same day showed cold random access from S3 at 2.0x and then 2.4x faster than Parquet, so remote numbers are left out of the claim
- All numbers come from the Vortex project, whose company (Spiral) sells products built on it
- The headline multipliers are geometric means of per-dataset or per-query ratios, so a few large wins (random access, short ClickBench queries) can dominate
- Measured on Graviton4 with target-cpu=native; x86 results are not published on the dashboard
- Parquet was written with settings the project tuned (64 KiB dictionaries, 20,000-row pages, page index, row group size by storage), which helps Parquet but differs from most writers' defaults

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> - 100x faster random access reads (vs. modern Apache Parquet)   - 10-20x faster scans   - 5x faster writes   - Similar compression ratios
>
> — [github.com/vortex-data/vortex/blob/3ad2d6ebb14178ccd0d1c0c44c7ac941…](https://github.com/vortex-data/vortex/blob/3ad2d6ebb14178ccd0d1c0c44c7ac94132138e17/README.md)

> Vortex achieves random access performance from local disk up to 200x faster than Parquet.
>
> — [spiraldb.com/blog/towards-vortex-10](https://spiraldb.com/blog/towards-vortex-10)

> methodology · build ef7c363
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> encode 2.6× · decode 7.1× faster than Parquet
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Vortex 2.61 x 2070 MB/s
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Parquet 1.00 x 1094 MB/s
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Vortex 7.13 x 13.75 GB/s
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Parquet 1.00 x 3.45 GB/s
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> 3% smaller than Parquet (zstd)
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> hot 35× · cold 19× faster than Parquet
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Vortex 1.16 x 1.63 ms
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Parquet 40.37 x 56.32 ms
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Vortex 1.33 x 3.15 ms
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Parquet 25.45 x 56.73 ms
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> DuckDB 1.6× · DataFusion 1.6× faster than Parquet
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> DuckDB 2.8× slower · DataFusion 1.1× faster vs Parquet
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> DuckDB 1.4× slower · DataFusion ≈ same vs Parquet
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> The benchmarks run on dedicated AWS c8gd.metal-24xl instances (Graviton4, arm64) in us-east-1, with binaries built for the host CPU (-C target-cpu=native).
>
> — [bench.vortex.dev/methodology](https://bench.vortex.dev/methodology)

> Parquet is zstd at level 3, and it is the baseline of the throughput and file size scores.
>
> — [bench.vortex.dev/methodology](https://bench.vortex.dev/methodology)

> Both are written with parquet-rs 59
>
> — [bench.vortex.dev/methodology](https://bench.vortex.dev/methodology)

> Across all 43 queries, DuckDB + Vortex is about 2x faster than both by geometric mean.
>
> — [spiraldb.com/blog/duckdb-and-vortex](https://spiraldb.com/blog/duckdb-and-vortex)

</details>

# Lance (columnar format for random access)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Arrow and Parquet](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Columnar format built for point lookups; beats default Parquet by 100x-2000x, but tuned Parquet closes most of the gap and its files and SQL scans can be larger and slower.

| | |
|---|---|
| **Beats** | Apache Parquet: in the 2023 test, a file written with pyarrow's defaults and read with pyarrow's take; in the 2025 paper and the Vortex dashboard, files written and read with the parquet crate (parquet-rs), default or tuned |
| **Claimed result** | Claimed: 100x faster than Parquet or Iceberg for random access without sacrificing scan performance. LanceDB blog: mean time per key 0.0006225714343229975 s (Lance) vs 1.246656603929473 s (Parquet), "it's really more like 2000x". LanceDB paper: default parquet-rs 5,500 rows per second on small scalars vs 350,000 tuned (over 60x); the newer Lance encodings generally tie or beat tuned Parquet. Vortex dashboard, NVMe take: Lance 3.13 vs Parquet 56.32 ms hot and 4.52 vs 56.73 ms cold (about 18x and 13x) (derived from page data); scan 3.21 vs 3.45 GB/s; write 684 vs 1094 MB/s; total size 4,702.9 vs 1,940.7 MB (2.4x larger) (derived from page data); ClickBench through DataFusion 49.19 s vs 5.84 s |
| **Workload** | Random row lookups (take): 2023, 1000 queries of 20-50 random rows from 100 million 1000-character strings; 2025 paper, parallel takes of 256 random rows from a single column of up to a billion rows for scalars, strings, lists, vectors and images on NVMe; Vortex dashboard, takes on several datasets from NVMe with the file kept open (hot) or reopened (cold), plus scans, writes and SQL suites. |
| **Metric** | latency (random access), throughput (rows per second, scans) and file size |
| **Hardware** | 2023: ThinkPad P52, Intel Xeon E-2176M, Samsung SSD 980 PRO; 2025 paper: Intel i7-10700K, Samsung 970 EVO Plus NVMe; Vortex dashboard: AWS c8gd.metal-24xl (Graviton4) with local NVMe |
| **OS** | Ubuntu 22.04 (2023 test) |
| **Toolchain** | Vortex dashboard: -C target-cpu=native, Lance 13; otherwise not stated |
| **Measured** | 2025-04 |
| **Last commit** | 2026-12-08 |
| **Platforms** | portable Rust (MSRV 1.95); Python (pylance) and Java bindings; DuckDB, DataFusion, Spark and Ray integrations |
| **Install** | cargo add lance (15.0.0) |
| **Links** | [repository](https://github.com/lance-format/lance) · [documentation](https://docs.rs/lance) · [benchmark](https://arxiv.org/html/2504.15247v1) |

## Verdict

Lance's 100x random-access claim holds against Parquet as usually written: its 2023 test measured about 2000x over a default pyarrow file. But its own authors' 2025 paper found tuned Parquet reads 60x more rows per second than default parquet-rs, and Lance 2.1 then 'generally ties or beats' it rather than winning by orders of magnitude. A competitor's benchmark with tuned parquet-rs files still shows Lance 13x-18x faster at lookups from NVMe, but with files 2.4x larger and much slower SQL queries, so 'without sacrificing scan performance' does not hold everywhere.

**Why tier B:** The README's chart is first-party, as are the 2023 blog test and the 2025 paper (both with hardware stated and code available); the Vortex project's public, continuously run benchmark is independent of Lance's authors but run by a competing format.

## Use it when

- ML workloads that fetch scattered rows: feature lookup, search result hydration, shuffled training reads, especially of embeddings and images
- You would otherwise read Parquet with default settings and pyarrow's take

## Skip it when

- You can tune Parquet (small pages, page index, no dictionary on high-cardinality columns): the authors' own paper finds the gap mostly closes
- SQL analytics over the files through DataFusion, where the Vortex dashboard shows Lance far slower than Parquet
- Storage size matters and the data is mostly numeric or text: files were 2.4x larger than zstd Parquet in that benchmark

## How it is fast

Parquet, as usually written, has large pages, dictionary pages and compression that make one row cost a whole-page read and decode,. Lance 2.1 chooses a structural encoding per column: a full-zip layout for wide values (vectors, images, long text) that stores each value's repetition, validity and bytes together with a repetition index, so any value is at most two reads; and small, separately compressed mini-block chunks for narrow types, so a lookup reads and decodes one chunk. Metadata needed to find a value is kept in a small in-memory search cache.

## What it costs

- Smaller ecosystem than Parquet; most engines need a plugin or extension to read it
- Encodings that favour random access can cost file size: 2.4x larger than zstd Parquet on the Vortex compression datasets (derived from page data)
- Frequent major versions: about one a month in 2026 (13.0.0 in October, 15.0.0 in November)

## Problems with the evidence

- The 2000x figure compares against a pyarrow-written Parquet file read through pyarrow's take, a poor baseline that the authors' own paper later improved on by 60x
- The README's Oxford Pet comparison exists only as a chart image
- The paper is by LanceDB engineers and reports Lance 2.1, then experimental, mostly in charts
- The independent numbers come from Vortex, a competing format, on a live dashboard that changes with every build; it ran Lance 13 while the crate is now at 15
- The dashboard's ClickBench slowdown may reflect Lance's DataFusion integration rather than the file format

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-08</summary>

> 100x faster than Parquet or Iceberg for random access without sacrificing scan performance.
>
> — [github.com/lance-format/lance/blob/eb89b7900972b566deeff9ebc01d82e6…](https://github.com/lance-format/lance/blob/eb89b7900972b566deeff9ebc01d82e6c44a9ef0/README.md)

> For batched random access, Lance is 100x better than both parquet and raw files.
>
> — [github.com/lance-format/lance/blob/eb89b7900972b566deeff9ebc01d82e6…](https://github.com/lance-format/lance/blob/eb89b7900972b566deeff9ebc01d82e6c44a9ef0/README.md)

> We'll create 100 million records where each value is a 1000-character long randomly generated string.
>
> — [lancedb.com/blog/benchmarking-random-access-in-lance](https://www.lancedb.com/blog/benchmarking-random-access-in-lance)

> We then run a benchmark of 1000 queries that fetch a random set of 20-50 rows across the dataset.
>
> — [lancedb.com/blog/benchmarking-random-access-in-lance](https://www.lancedb.com/blog/benchmarking-random-access-in-lance)

> processor Intel(R) Xeon(R) E-2176M CPU @ 2.70GHz
>
> — [lancedb.com/blog/benchmarking-random-access-in-lance](https://www.lancedb.com/blog/benchmarking-random-access-in-lance)

> lance: mean time per key is 0.0006225714343229975
>
> — [lancedb.com/blog/benchmarking-random-access-in-lance](https://www.lancedb.com/blog/benchmarking-random-access-in-lance)

> parquet: mean time per key is 1.246656603929473
>
> — [lancedb.com/blog/benchmarking-random-access-in-lance](https://www.lancedb.com/blog/benchmarking-random-access-in-lance)

> We've been claiming 100x faster random access performance than Parquet, but as this benchmark shows, it's really more like 2000x.
>
> — [lancedb.com/blog/benchmarking-random-access-in-lance](https://www.lancedb.com/blog/benchmarking-random-access-in-lance)

> We show that Parquet, when configured correctly, can achieve over 60x better random access performance than default settings.
>
> — [arxiv.org/html/2504.15247v1](https://arxiv.org/html/2504.15247v1)

> For example, with the default configuration of parquet-rs, we achieve 5,500 rows per second on small scalars. With optimized configuration as described below, we are able to achieve 350,000 rows per second.
>
> — [arxiv.org/html/2504.15247v1](https://arxiv.org/html/2504.15247v1)

> We make up for our losses on string data and generally tie or beat Parquet; however, we slightly underperform the 2.0 format on simpler types.
>
> — [arxiv.org/html/2504.15247v1](https://arxiv.org/html/2504.15247v1)

> These experiments were run with a Samsung 970 EVO Plus 2TB NVMe drive and an Intel i7-10700K CPU with 8 cores (16 threads).
>
> — [arxiv.org/html/2504.15247v1](https://arxiv.org/html/2504.15247v1)

> Lance 1.81 x 3.13 ms
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Parquet 40.37 x 56.32 ms
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Lance 1.84 x 4.52 ms
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Parquet 25.45 x 56.73 ms
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Lance 1.49 x 3.21 GB/s
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Parquet 1.00 x 3.45 GB/s
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Lance 0.73 x 684 MB/s
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Parquet 1.00 x 1094 MB/s
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Lance total: 4,702.9 MB
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Parquet (zstd) total: 1,940.7 MB
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> datafusion:lance 16.37 x 49.19 s
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> datafusion:parquet 1.71 x 5.84 s
>
> — [bench.vortex.dev/](https://bench.vortex.dev/)

> Lance 13
>
> — [bench.vortex.dev/methodology](https://bench.vortex.dev/methodology)

</details>

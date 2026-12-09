# timeseries-table-format (Parquet time-series table format on DataFusion, against ClickHouse, PostgreSQL and Delta)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Apache Arrow, DataFusion) with Python bindings` · `MIT` · 🟢 active

> Rust table format managing time-indexed Parquet segments with DataFusion SQL; its 7.7x ingest win compares Parquet appends with CSV loads, and aggregations tie ClickHouse.

| | |
|---|---|
| **Beats** | ClickHouse, PostgreSQL 16, TimescaleDB and Delta Lake 3.1.0 on Spark 3.5.1, in Docker with default settings (DuckDB not compared) |
| **Claimed result** | 8 cores / 16 GB Docker limits, NYC FHVHV ~73 million rows: bulk ingest 1.7s vs ClickHouse 13.1s, Delta + Spark 24.2s, PostgreSQL 45.5s (7.7× and 27×); daily append mean 335ms vs 1,114ms (ClickHouse), 1,829ms (PostgreSQL); Q1 time-range 545 vs 1,371 ms (ClickHouse), 43,556 ms (PostgreSQL); Q2 317 vs 319; Q3 353 vs 312; Q4 323 vs 305; Q5 290 vs 308 ms |
| **Workload** | Loading three months of NYC for-hire-vehicle trips (24 columns, ~73M rows), appending 90 daily files, and five time-windowed SQL queries over a 7-day range |
| **Metric** | wall time per operation (cold cache) |
| **Hardware** | 8-core, 16 GB Docker resource limits on a local SSD (CPU model not stated) |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any Rust target (rust-version 1.94); Python package on PyPI |
| **Install** | cargo add timeseries-table-format |
| **Links** | [repository](https://github.com/mag1cfrog/timeseries-table-format) · [documentation](https://mag1cfrog.github.io/timeseries-table-format/) · [benchmark](https://github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c6dadd2b255de914a62b583b/docs/benchmarks/README.md) |

## Verdict

The headline 7.7x (vs ClickHouse) and 27x (vs PostgreSQL) bulk-ingest figures pit appending ready-made Parquet files against ClickHouse and PostgreSQL parsing the same data from CSV, which the benchmark page itself lists as a caveat. On queries over the ~73M-row table it is 2.5x faster than ClickHouse only on Q1, a SELECT * returning ~4.4M rows (545 vs 1,371 ms); on the four aggregations it is level with ClickHouse and slower on two (Q3 353 vs 312 ms, Q4 323 vs 305 ms), not 'within 3%' as the summary says. All systems ran cold with default configurations.

**Why tier C:** First-party; the Docker Compose harness and configuration are in the repository and resource limits are stated, but the CPU model is not named, ClickHouse and TimescaleDB are 'latest' images, and the system under test is a local build.

## Use it when

- Local or single-node time-series data that already arrives as Parquet or Arrow
- You want overlap-safe appends and coverage tracking without running a database server

## Skip it when

- Concurrent multi-writer or networked access, where ClickHouse or TimescaleDB fit better
- Ad-hoc analytics on files, where DuckDB is the usual default and was not compared

## How it is fast

Appends register immutable Parquet segments with per-segment time ranges, so ingest avoids re-encoding and time-window queries prune segments and columns before DataFusion scans them.

## Problems with the evidence

- Ingest compares Parquet input against CSV input for ClickHouse and PostgreSQL
- Only Q1 shows a clear query win over ClickHouse
- Early MVP with a changing on-disk layout

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> In the repository's 73 million row NYC taxi benchmark, bulk ingestion was 7.7x faster than ClickHouse and 27x faster than PostgreSQL on the tested hardware and configuration.
>
> — [github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c…](https://github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c6dadd2b255de914a62b583b/README.md)

> | **timeseries-table** | **1.7s** | **335ms** | **545ms** | **321ms** | | ClickHouse | 13.1s | 1.1s | 1.4s | 311ms | | Delta + Spark | 24.2s | 1.5s | 964ms | 507ms | | PostgreSQL | 45.5s | 1.8s | 43.6s | 2.4s |
>
> — [github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c…](https://github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c6dadd2b255de914a62b583b/docs/benchmarks/README.md)

> - **Bulk ingest**: 7.7× faster than ClickHouse, 27× faster than PostgreSQL
>
> — [github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c…](https://github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c6dadd2b255de914a62b583b/docs/benchmarks/README.md)

> - **Aggregations**: Competitive with ClickHouse (within 3%)
>
> — [github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c…](https://github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c6dadd2b255de914a62b583b/docs/benchmarks/README.md)

> | timeseries-table | 335ms | 309ms | 365ms | 12ms | | ClickHouse | 1,114ms | 918ms | 1,344ms | 89ms | | Delta + Spark | 1,454ms | 1,212ms | 2,237ms | 190ms | | PostgreSQL | 1,829ms | 1,468ms | 2,362ms | 197ms |
>
> — [github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c…](https://github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c6dadd2b255de914a62b583b/docs/benchmarks/README.md)

> | Q1 (time-range) | **545** | 1,371 | 964 | 43,556 | 43,923 | | Q2 (aggregation) | **317** | 319 | 552 | 3,565 | 529 | | Q3 (filter+agg) | **353** | 312 | 391 | 2,035 | 475 | | Q4 (group by) | **323** | 305 | 507 | 1,929 | 518 | | Q5 (date_trunc) | **290** | 308 | 579 | 2,040 | 555 |
>
> — [github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c…](https://github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c6dadd2b255de914a62b583b/docs/benchmarks/README.md)

> 4. **Parquet vs CSV**: `timeseries-table` and Delta use Parquet directly; PostgreSQL/TimescaleDB/ClickHouse ingest from CSV, adding parsing overhead.
>
> — [github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c…](https://github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c6dadd2b255de914a62b583b/docs/benchmarks/README.md)

> | CPU Limit | 8 cores | | Memory Limit | 16 GB | | Storage | Local SSD |
>
> — [github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c…](https://github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c6dadd2b255de914a62b583b/docs/benchmarks/README.md)

> Returns all columns for a 7-day window (~4.4M rows).
>
> — [github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c…](https://github.com/mag1cfrog/timeseries-table-format/blob/1afa448dacf6d063c6dadd2b255de914a62b583b/docs/benchmarks/README.md)

</details>

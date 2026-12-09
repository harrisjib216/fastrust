# datafusion-uwheel (µWheel index optimizer for DataFusion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> DataFusion optimizer rule that answers time-range aggregates from pre-built µWheel indexes; about 1,000x faster than a scan for COUNT and SUM at the median, but only for indexed aggregates.

| | |
|---|---|
| **Beats** | Apache DataFusion scanning the same Parquet data without the index |
| **Claimed result** | p50 / p99, DataFusion vs datafusion-uwheel (second ranges): COUNT(*) 49529µs / 53889µs vs 59µs / 99µs; SUM with predicate 72447µs / 76971µs vs 62µs / 74µs; MinMax pruning 242103µs / 246999µs vs 1272µs / 247511µs. About 840x and 1,170x faster at the median for COUNT and SUM, 190x for MinMax at the median and none at p99 (derived from page data) |
| **Workload** | 1,000 random time-range queries over the NYC Yellow Taxi Parquet data for January 2022 (COUNT(*), SUM(fare_amount) with a passenger_count predicate, and SELECT * with a fare filter), with wheel indexes built beforehand |
| **Metric** | query latency (p50, p99, p99.9) |
| **Hardware** | MacBook Pro M2 |
| **OS** | macOS |
| **Toolchain** | cargo run --release --features mimalloc (stable Rust); DataFusion version of the time (now 46) |
| **Measured** | 2024-08-14 |
| **Last commit** | 2025-04-04 |
| **Platforms** | Anywhere DataFusion runs |
| **Install** | datafusion-uwheel = { git = "https://github.com/uwheel/datafusion-uwheel" } (not on crates.io) |
| **Links** | [repository](https://github.com/uwheel/datafusion-uwheel) · [documentation](https://uwheel.rs/post/datafusion_uwheel/) · [benchmark](https://uwheel.rs/post/datafusion_uwheel/) |

## Verdict

For COUNT(*) and SUM over a time range the pre-built wheel index answers in about 60 µs against 50 to 72 ms for a DataFusion scan, roughly 840x to 1,170x at the median. But the index must be built ahead of time for that exact column and aggregate (build time is not reported), and for MinMax pruning only the median improved; the p99 was no better than a full scan.

**Why tier A:** First-party, but the nyc_taxi_bench harness and data script are in the repository and the README states the machine (MacBook Pro M2) and the release build command.

## Use it when

- Dashboards repeatedly run the same COUNT/SUM/MIN/MAX aggregates over arbitrary time ranges on DataFusion tables
- You can afford to build and store per-aggregate indexes (20.8 to 41.6 MiB in the benchmark)

## Skip it when

- Queries are ad hoc or aggregate columns you have not indexed, where the plan falls back to a normal scan
- You need production maturity: the post calls it early development and not production ready

## How it is fast

A logical-plan rewrite recognises time-filtered aggregates and replaces the Parquet scan with a lookup in a hierarchical time wheel of pre-aggregated values (prefix-enabled wheels make any range a constant-time query), so the query touches kilobytes of index instead of the data.

## What it costs

- Extra memory or storage per indexed aggregate and column
- Indexes must be kept in sync with new data

## Problems with the evidence

- Index build time is not part of the measurement
- MinMax pruning helped only at the median (p99 247511µs vs 246999µs for the scan)
- Run in 2024 on one laptop; the repository has had no commits since April 2025
- The README's p99.9 for DataFusion COUNT(*) reads 587295µs where the post has 58729µs, an apparent typo

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> we compare the performance of the optimizer against regular DataFusion using the NYC Taxi dataset (Parquet) across the dates 2022-01-01 and 2022-02-01.
>
> — [uwheel.rs/post/datafusion_uwheel/](https://uwheel.rs/post/datafusion_uwheel/)

> System p50 p99 p99.9
>
> — [uwheel.rs/post/datafusion_uwheel/](https://uwheel.rs/post/datafusion_uwheel/)

> datafusion (Second Ranges) 49529µs 53889µs 58729µs
>
> — [uwheel.rs/post/datafusion_uwheel/](https://uwheel.rs/post/datafusion_uwheel/)

> datafusion-uwheel (Second Ranges) 59µs 99µs 263µs
>
> — [uwheel.rs/post/datafusion_uwheel/](https://uwheel.rs/post/datafusion_uwheel/)

> datafusion (Second Ranges) 72447µs 76971µs 80787µs
>
> — [uwheel.rs/post/datafusion_uwheel/](https://uwheel.rs/post/datafusion_uwheel/)

> datafusion-uwheel (Second Ranges) 62µs 74µs 256µs
>
> — [uwheel.rs/post/datafusion_uwheel/](https://uwheel.rs/post/datafusion_uwheel/)

> datafusion (Second Ranges) 242103µs 246999µs 251527µs
>
> — [uwheel.rs/post/datafusion_uwheel/](https://uwheel.rs/post/datafusion_uwheel/)

> datafusion-uwheel (Second Ranges) 1272µs 247511µs 249471µs
>
> — [uwheel.rs/post/datafusion_uwheel/](https://uwheel.rs/post/datafusion_uwheel/)

> datafusion-uwheel is still in early development stages and not yet production ready.
>
> — [uwheel.rs/post/datafusion_uwheel/](https://uwheel.rs/post/datafusion_uwheel/)

> The following results are based on the nyc_taxi_bench and were executed on a Macbook Pro M2.
>
> — [github.com/uwheel/datafusion-uwheel/blob/2c88c5ea7629515ad551f96810…](https://github.com/uwheel/datafusion-uwheel/blob/2c88c5ea7629515ad551f968108e87de4133fe5f/README.md)

> cargo run --release --features "mimalloc" -- --queries 1000
>
> — [github.com/uwheel/datafusion-uwheel/blob/2c88c5ea7629515ad551f96810…](https://github.com/uwheel/datafusion-uwheel/blob/2c88c5ea7629515ad551f968108e87de4133fe5f/benchmarks/nyc_taxi_bench/README.md)

</details>

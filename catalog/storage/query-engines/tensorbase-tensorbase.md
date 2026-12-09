# TensorBase

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust and C` · `Apache-2.0` · 🔴 abandoned

> A ClickHouse-compatible OLAP server in Rust that beat ClickHouse 3.1x on one in-memory sum but was 6.7x slower on a group-by; abandoned in 2022.

| | |
|---|---|
| **Beats** | ClickHouse v21.2.5.5 on the same machine (the launch post compared against ClickHouse in 2020) |
| **Claimed result** | NYC Taxi trips_lite (1464781690 rows): select sum(trip_id) ClickHouse 0.248 sec vs TensorBase 0.079 sec (3.1, TB is faster); count group by year ClickHouse 0.514 sec vs TensorBase 3.375 sec (0.15, TB is slower). Launch post: 6x faster than ClickHouse for simple sum aggregations. README: 2x faster write throughput than ClickHouse |
| **Workload** | Two in-memory SQL queries over a two-column (trip_id, pickup_datetime) cut of the 1.46-billion-row NYC Taxi dataset: a full-column sum and a count grouped by pickup year; best of three runs. |
| **Metric** | query time |
| **Hardware** | 1 socket Intel Xeon Platinum 8260, 24 cores / 48 threads, 192 GB DDR4-2400 |
| **Measured** | 2021 |
| **Last commit** | 2022-05-10 |
| **Platforms** | Linux x86-64 (also demonstrated on RISC-V) |
| **Install** | Build from source (cargo build --release); speaks the ClickHouse native protocol |
| **Links** | [repository](https://github.com/tensorbase/tensorbase) · [benchmark](https://github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15eca9120b07a/quick.md) |

## Verdict

The 2020 launch claimed 6x faster than ClickHouse for simple sums; the project's own later benchmark page shows 3.1x on a single-column sum (0.079 vs 0.248 s) but 6.7x slower on a group-by-year count (3.375 vs 0.514 s, derived from page data), in memory only, on two queries. The project stopped in 2022, says it will add no new features, and recommends ClickHouse for production.

**Why tier C:** First-party, two queries, best of three runs in memory; hardware, dataset and ClickHouse version are stated, but build flags and configuration are not.

## Use it when

- Studying how a ClickHouse-compatible server can be built in Rust

## Skip it when

- Production analytics: the authors themselves recommend ClickHouse
- Any query beyond simple aggregations, where their own benchmark shows it slower than ClickHouse

## How it is fast

A columnar storage layer without an LSM tree, a server speaking ClickHouse's native protocol, and a critical path the authors describe as copy-free, lock-free, async-free and dyn-free; general SQL is handled by a vendored Apache Arrow DataFusion, whose dialect differences forced the group-by query to be rewritten.

## What it costs

- Incomplete SQL and ClickHouse dialect coverage (the group-by query had to be rewritten)
- No compression advantage from cold storage

## Problems with the evidence

- Only two queries, run in memory; the page notes ClickHouse wins from cold disk thanks to compression
- The quick benchmark table names ClickHouse v21.2.5.5 while the README says 2021.6
- The 6x launch figure is not backed by any table in the repository
- Unmaintained since May 2022; the team left the data-warehousing field

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> |Query |ClickHouse (v21.2.5.5) | TensorBase (main branch) | Speedup Ratio of TB |
>
> — [github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15…](https://github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15eca9120b07a/quick.md)

> | select sum(trip_id) from trips_lite | 0.248 sec | 0.079 sec | 3.1 (TB is faster) |
>
> — [github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15…](https://github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15eca9120b07a/quick.md)

> | 0.514 sec | 3.375 sec | 0.15 (TB is slower) |
>
> — [github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15…](https://github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15eca9120b07a/quick.md)

> * Hardware: 1 Socket, Intel Xeon Platinum 8260, 24 cores / 48 hyperthreads, 6-channel DDR4-2400 ECC REG 192GB DRAMs
>
> — [github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15…](https://github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15eca9120b07a/quick.md)

> * trips_lite Dataset: column-stripped NYC TAXI Dataset, 1464781690 rows, two columns(trip_id, pickup_datetime)
>
> — [github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15…](https://github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15eca9120b07a/quick.md)

> * Measurement rules: run 3 times, pick up the best run time. This is an in-memory test. If runs from the cold disk, ClickHouse wins for compression.
>
> — [github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15…](https://github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15eca9120b07a/quick.md)

> * The adoption to ClickHouse has not been completed in that DataFusion supports a different dialect.
>
> — [github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15…](https://github.com/tensorbase/benchmarks/blob/ea6d75150a3ba6a551fb00d37fd15eca9120b07a/quick.md)

> the highest performance in the open-source OLAP world for simple sum aggregations (such as, 6x faster than ClickHouse)
>
> — [users.rust-lang.org/t/announcing-tensorbase-a-modern-big-data-analy…](https://users.rust-lang.org/t/announcing-tensorbase-a-modern-big-data-analytics-infrastructure-in-rust/46952)

> 2x faster write throughput than that of ClickHouse
>
> — [github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710…](https://github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710940fe9b75ab/README.md)

> than that of ClickHouse(benchmarked against ClickHouse 2021.6).
>
> — [github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710…](https://github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710940fe9b75ab/README.md)

> TensorBase hasn't been updated for a while.
>
> — [github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710…](https://github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710940fe9b75ab/README.md)

> For people looking for production level data warehouse solution, we still recommend [ClickHouse](https://clickhouse.com/).
>
> — [github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710…](https://github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710940fe9b75ab/README.md)

> although no new feature will be added in the near future.
>
> — [github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710…](https://github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710940fe9b75ab/README.md)

> First make ["copy-free, lock-free, async-free, dyn-free"](https://tensorbase.io/2021/05/01/base_series_1.html) happened in an open-source DBMS's critical path.
>
> — [github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710…](https://github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710940fe9b75ab/README.md)

> "crates/datafusion",
>
> — [github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710…](https://github.com/tensorbase/tensorbase/blob/7b071a88a175da64e5c8cca7f1710940fe9b75ab/Cargo.toml)

</details>

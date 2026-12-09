# Amadeus (Parquet reader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Arrow and Parquet](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (nightly at the time)` · `Apache-2.0` · 🔴 abandoned

> Distributed data-processing library whose forked Parquet reader claimed 1.5-17x faster reads than the 2020 parquet crate.

| | |
|---|---|
| **Beats** | The official Apache Arrow parquet crate (its 2019-2020 row reader) |
| **Claimed result** | "A 1.5x to 17x speedup reading Parquet data compared to the official Apache Arrow `parquet` crate" |
| **Workload** | Read rows from Parquet files |
| **Metric** | Read time |
| **Measured** | 2020 |
| **Last commit** | 2021-05-20 |
| **Platforms** | Linux and macOS; distributed mode through Constellation |
| **Install** | cargo add amadeus |
| **Links** | [repository](https://github.com/constellation-rs/amadeus) · [documentation](https://docs.rs/amadeus) · [benchmark](https://github.com/constellation-rs/amadeus/blob/35e68690a2f4c97b04208c29ec5779aa5e4ac0be/README.md) |

## Verdict

The README claims a 1.5x to 17x speedup reading Parquet against the parquet crate, backed only by a linked benchmark file with no results table. The project stopped in May 2021, and the parquet crate has since been rebuilt around Arrow record batches, async readers and predicate pushdown, so the comparison no longer describes the default.

**Why tier C:** First-party range with benchmark code linked at a pinned commit; no per-file results, hardware or toolchain.

## Use it when

- You are studying typed Parquet decoding approaches; for new work the current arrow-rs parquet reader is the default

## Skip it when

- You need a maintained Parquet reader: current arrow-rs parquet, polars or DataFusion

## How it is fast

Amadeus decodes Parquet rows straight into typed Rust structs derived from the schema, instead of the parquet crate's dynamically typed Row values, and reads partitions in parallel.

## What it costs

- Required nightly Rust and a large dependency tree

## Problems with the evidence

- Only a range is published; the linked benchmarks have no results
- Baseline is the 2019-2020 parquet row API, which has since been superseded by the Arrow reader
- Project inactive since 2021

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> Amadeus is routinely benchmarked and provisional results are very promising:
>
> — [github.com/constellation-rs/amadeus/blob/35e68690a2f4c97b04208c29ec…](https://github.com/constellation-rs/amadeus/blob/35e68690a2f4c97b04208c29ec5779aa5e4ac0be/README.md)

> A 1.5x to 17x speedup reading Parquet data compared to the official Apache Arrow [`parquet`](https://crates.io/crates/parquet) crate
>
> — [github.com/constellation-rs/amadeus/blob/35e68690a2f4c97b04208c29ec…](https://github.com/constellation-rs/amadeus/blob/35e68690a2f4c97b04208c29ec5779aa5e4ac0be/README.md)

</details>

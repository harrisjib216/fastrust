# zw-fast-quantile (Zhang-Wang epsilon-approximate quantiles, against GK01 in the quantiles crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Zhang-Wang streaming quantile summaries: 5x faster inserts than Greenwald-Khanna from the quantiles crate, same query speed.

| | |
|---|---|
| **Beats** | Greenwald-Khanna (GK01) from the quantiles crate 0.7 |
| **Claimed result** | Insert 5,000 values: ZW fixed 21.05 µs, ZW unbounded 31.32 µs, GK01 104.48 µs. Query 10 quantiles (warm cache): 96.7 ns, 135.3 ns vs 130.4 ns |
| **Workload** | Insert integers 1..5000 (epsilon 0.01) into each summary, then query 10 quantiles |
| **Metric** | Criterion median |
| **Measured** | 2026-09 |
| **Last commit** | 2026-09-06 |
| **Platforms** | Any |
| **Install** | cargo add zw-fast-quantile |
| **Links** | [repository](https://github.com/MnO2/zw-fast-quantile) · [documentation](https://docs.rs/zw-fast-quantile) · [benchmark](https://github.com/MnO2/zw-fast-quantile/blob/e66151b2a6ee775e50469b0e16d0a8914c891051/README.md) |

## Verdict

Inserting 5,000 values is 5.0x faster with the fixed-size Zhang-Wang summary than with GK01 (21.05 vs 104.48 us) and 3.3x with the unbounded one (ratios derived from page data); warm-cache queries are at parity (96.7 vs 130.4 ns). The claim holds for this setup, but the inputs are 1..n in increasing order, one stream size and one epsilon, and the quantiles crate itself has not been released since 2019.

**Why tier C:** First-party Criterion medians with the bench in the repo and a stated date and version, but no hardware or toolchain.

## Use it when

- Streaming percentiles with a known error bound where insert throughput matters

## Skip it when

- You need mergeable sketches across machines or relative-error tails: DDSketch or t-digest fit better
- Very long streams of unknown size where the unbounded variant's cold queries (15.16 µs) matter

## How it is fast

Zhang-Wang buffers values into fixed-size blocks and merges sorted summaries level by level, so most inserts are appends; GK maintains and compresses a tuple list on every insert.

## What it costs

- The fixed-size variant panics if more than the declared n values are inserted

## Problems with the evidence

- Monotonically increasing input only; random-order input not benchmarked
- Hardware not stated

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> | Insert 5,000 values | 21.05 µs | 31.32 µs | 104.48 µs | | Query 10 quantiles, warm cache | 96.7 ns | 135.3 ns | 130.4 ns |
>
> — [github.com/MnO2/zw-fast-quantile/blob/e66151b2a6ee775e50469b0e16d0a…](https://github.com/MnO2/zw-fast-quantile/blob/e66151b2a6ee775e50469b0e16d0a8914c891051/README.md)

> Benchmarked against GK01 from the [quantiles](https://github.com/postmates/quantiles) crate with 5,000 values and `epsilon = 0.01`. Representative Criterion medians from September 2026 (version 1.0.1) are:
>
> — [github.com/MnO2/zw-fast-quantile/blob/e66151b2a6ee775e50469b0e16d0a…](https://github.com/MnO2/zw-fast-quantile/blob/e66151b2a6ee775e50469b0e16d0a8914c891051/README.md)

> let mut stream = greenwald_khanna::Stream::new(epsilon);     for i in 1..n {         stream.insert(i);     }
>
> — [github.com/MnO2/zw-fast-quantile/blob/e66151b2a6ee775e50469b0e16d0a…](https://github.com/MnO2/zw-fast-quantile/blob/e66151b2a6ee775e50469b0e16d0a8914c891051/benches/zw_benchmark.rs)

</details>

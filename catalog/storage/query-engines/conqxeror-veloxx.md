# Veloxx (Rust DataFrame library, against pandas)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (with Python and WebAssembly bindings)` · `MIT` · 🟡 stale

> Young Rust DataFrame library whose "254x faster than pandas" filter claim fails its own second benchmark, where pandas won 10 of 15 operations and all large-data ones but creation.

| | |
|---|---|
| **Beats** | pandas 2.3.1 on Python 3.13.6 (Polars 1.32.3 also in the table), same operations and synthetic datasets |
| **Claimed result** | Claimed: "254x faster than Pandas for filtering (1K rows: 574.8μs vs 120.3ms)" and "25x faster than Pandas for groupby sum (1K rows: 4.1ms vs 103.3ms)". Second report, pandas vs Veloxx at 100,000 rows: Filter 1.9ms vs 8.5ms; Groupby 3.9ms vs 20.2ms; Sort 7.6ms vs 110.7ms; Arithmetic 108.0μs vs 33.1ms; Creation 124.5ms vs 19.2ms (6.5x); 1,000-row Filter 242.4μs vs 65.7μs; overall Python wins 10 out of 15 operations |
| **Workload** | Synthetic DataFrames of 1,000 to 100,000 rows: creation, filter, groupby sum, sort, column arithmetic and join |
| **Metric** | Wall time per operation (Criterion.rs for Rust, time.perf_counter for Python) |
| **Hardware** | Unnamed multi-core Windows machine |
| **OS** | Windows 11 (10.0.26100) |
| **Toolchain** | Veloxx 0.3.1, Rust stable release build (version not stated); Python 3.13.6, pandas 2.3.1, Polars 1.32.3 |
| **Measured** | 2025 |
| **Last commit** | 2025-11-27 |
| **Platforms** | Rust crate; PyPI and npm packages |
| **Install** | cargo add veloxx (or pip install veloxx) |
| **Links** | [repository](https://github.com/Conqxeror/veloxx) · [documentation](https://docs.rs/veloxx) · [benchmark](https://github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6fc37d0/docs-site/docs/performance/competitive-benchmarks.md) |

## Verdict

The headline "254x faster than Pandas for filtering" rests on a 1,000-row pandas filter timed at 120.3 ms, which is several hundred times what the project's own second report measured for the same operation (242.4 us) and slower than the 10,000-row pandas filter in the same table (751.7 us), so it looks like a first-call or warm-up artifact. In that second report, a like-for-like Criterion vs perf_counter run, pandas won 10 of 15 operations: at 100,000 rows Veloxx was about 4x slower at filter, 5x at groupby, 15x at sort and 300x at arithmetic, and won only DataFrame creation (6.5-8.8x).

**Why tier C:** First-party documentation pages with versions and OS but no CPU model, no published Python harness, and two reports that disagree with each other by two orders of magnitude on the same pandas operation.

## Use it when

- You are in Rust and build many tiny DataFrames, where construction was 6.5-8.8x faster than pandas

## Skip it when

- You want a faster pandas: at 10,000 and 100,000 rows pandas beat it at filter, groupby, sort and arithmetic, and Polars is the mature Rust option
- Joins: 6.88 s against 250.5 ms for pandas and 48.2 ms for Polars at 10,000 rows in its own table

## How it is fast

Columnar Rust storage with SIMD aggregations and Rayon parallelism; DataFrame creation avoids pandas' per-column Python object handling, which is the one operation it consistently won.

## What it costs

- Far smaller API and ecosystem than pandas or Polars

## Problems with the evidence

- The 254x and 25x figures compare against pandas timings (120.3 ms and 103.3 ms at 1,000 rows) that are far slower than the same project's other pandas measurements and its own 10,000-row pandas timings
- No CPU model; Rust version given only as latest stable
- Measured on Veloxx 0.3.1; 0.4 claims a performance overhaul but publishes no new pandas comparison
- No commits since November 2025

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> - **254x faster** than Pandas for filtering (1K rows: 574.8μs vs 120.3ms) - **25x faster** than Pandas for groupby sum (1K rows: 4.1ms vs 103.3ms)
>
> — [github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6…](https://github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6fc37d0/docs-site/docs/performance/competitive-benchmarks.md)

> - **Platform**: Windows-11-10.0.26100-SP0 - **Python**: 3.13.6 - **Pandas**: 2.3.1 - **Polars**: 1.32.3 - **Veloxx**: 0.3.1
>
> — [github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6…](https://github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6fc37d0/docs-site/docs/performance/competitive-benchmarks.md)

> | Filter | 751.7μs | **512.0μs** | 5.0ms | **Polars** | Close competition |
>
> — [github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6…](https://github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6fc37d0/docs-site/docs/performance/competitive-benchmarks.md)

> | Join | 250.5ms | **48.2ms** | 6.88s | **Polars** | - |
>
> — [github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6…](https://github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6fc37d0/docs-site/docs/performance/competitive-benchmarks.md)

> - **Rust wins:** 5 out of 15 operations - **Python wins:** 10 out of 15 operations
>
> — [github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6…](https://github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6fc37d0/docs-site/docs/performance/cross-language-analysis.md)

> ### Small Dataset (1,000 rows)
>
> — [github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6…](https://github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6fc37d0/docs-site/docs/performance/cross-language-analysis.md)

> | **Filter** | 242.4μs | **65.7μs** | **3.7x** | 🦀 **Rust** |
>
> — [github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6…](https://github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6fc37d0/docs-site/docs/performance/cross-language-analysis.md)

> ### Large Dataset (100,000 rows)
>
> — [github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6…](https://github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6fc37d0/docs-site/docs/performance/cross-language-analysis.md)

> | **Creation** | 124.5ms | **19.2ms** | **6.5x** | 🦀 **Rust** | | Filter | **1.9ms** | 8.5ms | 0.2x slower | 🐍 **Python** | | Groupby | **3.9ms** | 20.2ms | 0.2x slower | 🐍 **Python** | | Sort | **7.6ms** | 110.7ms | 0.07x slower | 🐍 **Python** | | Arithmetic | **108.0μs** | 33.1ms | 0.003x slower | 🐍 **Python** |
>
> — [github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6…](https://github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6fc37d0/docs-site/docs/performance/cross-language-analysis.md)

> - **Consistent dominance**: 6.5x - 8.8x faster across all data sizes
>
> — [github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6…](https://github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6fc37d0/docs-site/docs/performance/cross-language-analysis.md)

> - **Platform:** Windows 11 - **Python:** 3.13.6 + Pandas 2.3.1 - **Rust:** Latest stable (release build with optimizations) - **Hardware:** Multi-core Windows system - **Methodology:** Criterion.rs (Rust) + time.perf_counter() (Python)
>
> — [github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6…](https://github.com/Conqxeror/veloxx/blob/17b586a55b82563a7bd338844265e2d0c6fc37d0/docs-site/docs/performance/cross-language-analysis.md)

</details>

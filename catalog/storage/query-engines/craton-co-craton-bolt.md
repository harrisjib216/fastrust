# Craton Bolt (JIT-compiled GPU SQL engine, against DuckDB and PostgreSQL)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (runtime-generated NVIDIA PTX)` · `AGPL-3.0-only` · 🟢 active

> Rust SQL engine that JIT-compiles each query to a PTX kernel: big wins on VRAM-resident scalar math, parity or worse than DuckDB on scans and multi-column OLAP.

| | |
|---|---|
| **Beats** | DuckDB 1.5.6 on 12 threads (the README's speedup column is against PostgreSQL 18.7) |
| **Claimed result** | NVIDIA L40S, 10M rows resident in VRAM: c2_poly4_sum 0.127 ms vs DuckDB 28.90 ms vs PostgreSQL 326.88 ms (README: 2,577× vs PG); c1_fma_sum 0.414 vs 20.04 vs 266.58 ms (644× vs PG). 100M-row filter + projection 1,010.90 vs DuckDB 1,046.58 ms; 50M-row proj 691.74 vs 392.45 ms; Sales q1 at 100M through the SQL path 2,016.44 vs DuckDB 140.26 ms. About 228x and 48x faster than DuckDB on the two kernels, 1.04x on the 100M scan and 14x slower on Sales q1 (derived from page data) |
| **Workload** | Scalar aggregates of arithmetic expressions over 10M Float64 rows, the h2o.ai group-by subset on 10M rows, 50M-row arithmetic and filtering, a 1M-100M scaling sweep, and a 14-column Sales OLAP suite (Q1-Q7) at 1M-100M rows |
| **Metric** | median query time (Criterion), plus load time for the Sales suite |
| **Hardware** | NVIDIA L40S (49,140 MiB VRAM) with a 12-vCPU AMD EPYC 9224 |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | craton-bolt 0.13.1 (dd1f497), CUDA 12.6, driver 595.91.07; DuckDB 1.5.6 (12 threads), PostgreSQL 18.7, HeavyDB |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux and Windows with an NVIDIA GPU of compute capability 7.0 or newer |
| **Install** | cargo add craton-bolt |
| **Links** | [repository](https://github.com/craton-co/craton-bolt) · [documentation](https://docs.rs/craton-bolt) · [benchmark](https://github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d2e5ebad22b9/benchmark.md) |

## Verdict

The headline 509x-2,577x speedups are against PostgreSQL, a row-store OLTP database, on scalar aggregates over 10M Float64 rows already resident in VRAM. Against DuckDB on the same tables the GPU wins those kernels by about 48-335x, but the gap collapses on realistic work: a 100M-row filter plus projection is 1,010.90 vs 1,046.58 ms (parity), a plain projection loses (691.74 vs 392.45 ms), and on the 14-column Sales suite through the SQL path Bolt was slower than DuckDB on all seven queries at 100M rows, 2,016.44 vs 140.26 ms on q1 (ratios derived from page data).

**Why tier C:** First-party; Criterion benches and the GPU, CPU, CUDA and engine versions are stated, but the headline ratio is chosen against PostgreSQL, the compute suite times only GPU-resident data, and HeavyDB figures are rounded to whole milliseconds.

## Use it when

- Compute-heavy scalar aggregates or filters over large tables you can keep resident in GPU memory
- You are experimenting with GPU query compilation in Rust

## Skip it when

- Ordinary multi-column analytical SQL: DuckDB was about 2-15x faster on every Sales query at 100M rows
- Your data has to be loaded or copied to the GPU per query
- AGPL-3.0 licensing is a problem

## How it is fast

Each query is lowered to a single fused PTX kernel generated at run time and loaded through the CUDA driver, so a whole arithmetic expression stays in registers instead of bouncing intermediates through memory; on dense scalar reductions over data already in VRAM the GPU's memory bandwidth and FP64 lanes dominate.

## What it costs

- Needs an NVIDIA GPU and the CUDA driver
- Data has to be registered into VRAM first (781 ms for the 100M-row Sales table)

## Problems with the evidence

- The speedup column divides by PostgreSQL, not by DuckDB, the engine actually competing for this work
- The compute suite is described in its source as a 'GPU-favorable' scan over GPU-resident data, so transfers are not timed
- The Sales suite goes through a DataFusion-backed path, not the PTX path, and grouped Decimal128 overflows the GPU hash table
- HeavyDB, the other GPU engine measured, was faster than Bolt on the high-cardinality group-bys and every Sales query

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> All GPU numbers below were measured on an **NVIDIA L40S** (49,140 MiB VRAM, CUDA 12.6, driver 595.91.07, 12-vCPU AMD EPYC 9224) at `craton-bolt` `0.13.1` (`dd1f497`) on an idle host.
>
> — [github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d…](https://github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d2e5ebad22b9/README.md)

> | `c1_fma_sum` | **0.414 ms** | 12.00 ms | 20.04 ms | 266.58 ms | **644×** | | `c2_poly4_sum` | **0.127 ms** | 12.00 ms | 28.90 ms | 326.88 ms | **2,577×** |
>
> — [github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d…](https://github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d2e5ebad22b9/README.md)

> ## 3. 50M-Row Arithmetic & Filtering (`query_benchmarks`)
>
> — [github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d…](https://github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d2e5ebad22b9/benchmark.md)

> | `proj` | 691.74 ms | **392.45 ms** | 4,712.45 ms | 4,994.19 ms |
>
> — [github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d…](https://github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d2e5ebad22b9/benchmark.md)

> | 100M rows | **1,010.90 ms** | 1,046.58 ms | 11,175.06 ms | 11,432.95 ms |
>
> — [github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d…](https://github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d2e5ebad22b9/benchmark.md)

> | `q1_article_region_net` | 2,016.44 ms | **14.00 ms** | 140.26 ms | 2,030.28 ms | 14,942.81 ms |
>
> — [github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d…](https://github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d2e5ebad22b9/benchmark.md)

> which hits the DataFusion-backed execution path (`2,016 ms` for `q1` at 100M) rather than the resident-VRAM PTX path used by `compute_benchmarks` above
>
> — [github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d…](https://github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d2e5ebad22b9/benchmark.md)

> - **CPU:** 12 vCPU AMD EPYC 9224, Ubuntu 24.04
>
> — [github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d…](https://github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d2e5ebad22b9/benchmark.md)

> the //! kernel is a dense, fully-coalesced scan over GPU-resident data.
>
> — [github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d…](https://github.com/craton-co/craton-bolt/blob/c6d458ace9dfd0026414e57f43a1d2e5ebad22b9/benches/compute_benchmarks.rs)

</details>

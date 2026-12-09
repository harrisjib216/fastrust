# polars-xsum (correctly rounded floating-point sums as a Polars plugin)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (Polars plugin via pyo3-polars)` · `MIT` · 🟢 active

> Correctly rounded sums for Polars at roughly the cost of Polars' own inexact sum, and 13-270x faster than math.fsum.

| | |
|---|---|
| **Beats** | math.fsum (the standard library's correctly rounded sum); Polars' own inexact sum and np.sum for cost |
| **Claimed result** | math.fsum is 13× (10^4 values) to 270× (10^7 values) slower than xsum; 10^7 Float64 values: pl.sum 0.93 ms, xsum 1.03 ms, np.sum 1.31 ms, math.fsum 281 ms. Single core ~2.3 G values/s, ~20% faster than naive sequential f64 summation |
| **Workload** | Summing Float64 Polars columns of normally distributed values (10^3 to 10^8) exactly |
| **Metric** | median wall time of 7 runs (Python); criterion throughput (Rust core) |
| **Hardware** | AMD Ryzen 9 7900X, 12 cores / 24 threads, 32 GB |
| **OS** | Linux 7.2.3 (Manjaro) |
| **Toolchain** | Rust 1.99.1 stable, lto=fat, codegen-units=1, x86-64-v1; Python 3.13.18, polars 2.1.0, numpy 2.5.4 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Python 3.11+ with Polars |
| **Install** | pip install polars-xsum |
| **Links** | [repository](https://github.com/miraisolutions/polars-xsum) · [documentation](https://pypi.org/project/polars-xsum/) · [benchmark](https://github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e0f92c9e377ce8b56/BENCHMARKS.md) |

## Verdict

An exact superaccumulator sum that costs about the same as Polars' inexact sum on large columns (1.03 ms vs 0.93 ms at 10^7 values) and is 13x to 270x faster than math.fsum. The 270x at 10^7 values compares 24 threads with single-threaded fsum; on one core the large accumulator sums about 2.3 G values/s, roughly 65x fsum's rate at that size (derived from page data), so the single-core gain is still large. Small columns pay ~9 us of plugin overhead, and columns in many chunks are copied first.

**Why tier A:** First-party, with criterion benchmarks and a Python timing script in the repository, stated CPU, OS, Rust version, profile flags and Python/Polars/NumPy versions.

## Use it when

- You need exact (correctly rounded) column sums or group sums in Polars at scale
- You currently call math.fsum on large arrays

## Skip it when

- Columns are small (under ~10^4 values): fixed plugin overhead makes it ~2x Polars' sum
- Columns arrive in many chunks: they are copied into one buffer first (6.58 ms vs 1.39 ms in 100 chunks)

## How it is fast

A Neal-style superaccumulator: each value is added into a chunk chosen by its exponent with about eight instructions, four lanes per chunk break store-to-load dependency chains, accumulators are reused per thread, and partial accumulators merge exactly so long columns are summed on all cores with rayon.

## What it costs

- Large accumulator state of ~160 KiB per thread

## Problems with the evidence

- The 270x figure uses all 24 threads against single-threaded math.fsum
- group_by/over with random keys is dominated by Polars' gather of the groups

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> `math.fsum` is also correctly rounded, but it is 13× (10^4 values) to 270× (10^7 values) slower than `xsum` (see below).
>
> — [github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e…](https://github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e0f92c9e377ce8b56/BENCHMARKS.md)

> | 10^7 | 0.93 ms | 1.03 ms | 1.31 ms | 281 ms | 0.10 | 78.0 |
>
> — [github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e…](https://github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e0f92c9e377ce8b56/BENCHMARKS.md)

> * **Single core:** the large superaccumulator sums **~2.3 G values/s** (0.44 ns/value). That is ~20% faster than naive sequential `f64` summation
>
> — [github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e…](https://github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e0f92c9e377ce8b56/BENCHMARKS.md)

> | CPU | AMD Ryzen 9 7900X, 12 cores / 24 threads, AVX2 + AVX-512 (L2 1 MiB/core, L3 2 × 32 MiB) |
>
> — [github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e…](https://github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e0f92c9e377ce8b56/BENCHMARKS.md)

> | Rust | 1.99.1 stable, `--release` with `lto = "fat"`, `codegen-units = 1`, default target (x86-64-v1) | | Python | 3.13.18, polars 2.1.0, numpy 2.5.4 |
>
> — [github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e…](https://github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e0f92c9e377ce8b56/BENCHMARKS.md)

> `par_sum_f64` = multi-threaded (24 threads)
>
> — [github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e…](https://github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e0f92c9e377ce8b56/BENCHMARKS.md)

> | Float64 in 100 chunks, 10^7 | 1.39 ms | 6.58 ms |
>
> — [github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e…](https://github.com/miraisolutions/polars-xsum/blob/714eb51de1f2431c0185382e0f92c9e377ce8b56/BENCHMARKS.md)

</details>

# rfastlowess (R binding of the lowess-project LOWESS crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> LOWESS for R in Rust: up to 7.8x faster than stats::lowess on large exact fits with parallelism on, but level with it single-threaded on typical inputs.

| | |
|---|---|
| **Beats** | Base R's stats::lowess |
| **Claimed result** | README: 'up to **7.8× faster than base R's `stats::lowess`** on a tested large, wide-window workload'. Mean ms, stats::lowess vs rfastlowess serial vs parallel: large_high_fraction (fraction 0.67, delta = 0) 1.9× serial, 7.8× parallel; large_delta_0 1.9×, 7.0×; same workload with default delta 11.90 vs 12.68 (0.9×) vs 5.05 ms (2.4×); genomic_100000 32.71 vs 25.84 (1.3×) vs 8.76 ms (3.7×); scientific_1000 0.42 vs 0.60 (0.7×) vs 0.50 ms (0.8×). 'Allowing default `delta` reduces the reference workload from approximately 10.07 s to 11.90 ms.' |
| **Workload** | LOWESS smoothing of synthetic sine, financial, damped-oscillator, step-function and pathological series from 500 to 100,000 points, varying fraction (0.05-0.67) and robustness iterations (0-10); large-scale cases at 20,000-50,000 points with delta = 0; mean of 10 runs. |
| **Metric** | time |
| **Toolchain** | rfastlowess 5.x (R binding of the lowess-project Rust crates) |
| **Measured** | 2026-10-06 |
| **Last commit** | 2026-11-18 |
| **Platforms** | R package from r-universe (also Python, Julia, Node.js, WebAssembly and C++ bindings of the same core) |
| **Install** | install.packages("rfastlowess", repos = "https://thisisamirv.r-universe.dev") |
| **Links** | [repository](https://github.com/thisisamirv/lowess-project) · [documentation](https://thisisamirv.github.io/lowess-project/r/) · [benchmark](https://github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb3880979c60cfc18a/benchmarks/README.md) |

## Verdict

The claim is scoped and its own table bears it out: on large exact fits with interpolation turned off (delta = 0) the parallel build is 7.0-7.8x faster than stats::lowess and the serial build 1.9-2.2x. Across the 32 scenarios, though, serial rfastlowess is between 0.7x and 1.6x of stats::lowess and mostly level, and parallel is 1.1-3.7x on typical sizes, slower on a few small inputs. With stats::lowess's default delta the 50,000-point fit takes 11.90 ms rather than about 10 s, and the parallel gain there is 2.4x. The figures are means of 10 runs on an unstated machine.

**Why tier C:** First-party; benchmark scripts, raw JSON results and a Makefile are in the repository, but the hardware, R version and thread count are not stated.

## Use it when

- Smoothing tens of thousands of points or more with exact fits (delta = 0) or many robustness iterations
- You need features stats::lowess lacks (intervals, diagnostics, streaming or GPU smoothing)

## Skip it when

- Series of a few thousand points or fewer, where stats::lowess was as fast or faster
- You already use stats::lowess's default delta interpolation, which cut the large fit from about 10 s to 12 ms

## How it is fast

stats::lowess runs the classic single-threaded Fortran-derived C routine. rfastlowess computes the local weighted regressions in Rust and, by default, spreads the fitted points across cores, so the gain grows with the number of points and the window width; per-call overhead makes it no faster on small series.

## What it costs

- Not on CRAN; installed from r-universe
- Parallel by default, competing with other parallel work in the session

## Problems with the evidence

- No hardware, R version or core count stated for the benchmark run
- The 7.8x needs parallel execution and delta = 0; serial gains top out at 2.2x

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> up to **7.8× faster than base R's `stats::lowess`** on a tested large, wide-window workload
>
> — [github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb…](https://github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb3880979c60cfc18a/bindings/r/README.md)

> | large_delta_0 | 10 067.77 ms | 5 279.61 ms (1.9×) | 1 434.48 ms (7.0×) |
>
> — [github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb…](https://github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb3880979c60cfc18a/benchmarks/README.md)

> | large_delta_0.1 | 11.90 ms | 12.68 ms (0.9×) | 5.05 ms (2.4×) |
>
> — [github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb…](https://github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb3880979c60cfc18a/benchmarks/README.md)

> | large_high_fraction | 9 434.85 ms | 4 940.71 ms (1.9×) | 1 216.33 ms (7.8×) |
>
> — [github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb…](https://github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb3880979c60cfc18a/benchmarks/README.md)

> | genomic_100000 | 32.71 ms | 25.84 ms (1.3×) | 8.76 ms (3.7×) |
>
> — [github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb…](https://github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb3880979c60cfc18a/benchmarks/README.md)

> | scientific_1000 | 0.42 ms | 0.60 ms (0.7×) | 0.50 ms (0.8×) |
>
> — [github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb…](https://github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb3880979c60cfc18a/benchmarks/README.md)

> | `large_high_fraction` | 20 000 | Fraction 0.67, 3 iterations, `delta = 0` |
>
> — [github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb…](https://github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb3880979c60cfc18a/benchmarks/README.md)

> Allowing default `delta` reduces the reference workload from approximately 10.07 s to 11.90 ms.
>
> — [github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb…](https://github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb3880979c60cfc18a/benchmarks/README.md)

> The plot and table use **mean** timings from `make compare`.
>
> — [github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb…](https://github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb3880979c60cfc18a/benchmarks/README.md)

> #' @param parallel Logical; enable parallel processing. Default: \code{TRUE}.
>
> — [github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb…](https://github.com/thisisamirv/lowess-project/blob/5feba871ffd532f21c5500bb3880979c60cfc18a/bindings/r/R/Lowess.R)

</details>

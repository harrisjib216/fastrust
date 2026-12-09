# rfastloess (R binding of the loess-project LOESS crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust with an extendr R binding (also Python, Node, WASM, Go, Java and C++ bindings)` · `MIT OR Apache-2.0` · 🟢 active

> A Rust LOESS for R whose 47-236x headline compares a local-linear fit against stats::loess's default local-quadratic one; on a large exact fit it was 2x slower serially.

| | |
|---|---|
| **Beats** | Base R's stats::loess |
| **Claimed result** | README: '**47.3× faster than R's `stats::loess` in serial mode** and **236.4× faster in parallel**'. Mean time, stats::loess vs rfastloess serial vs parallel: large_interp 1 274.90 ms vs 26.95 ms (47.3×) vs 18.88 ms (67.5×); large_high_fraction 14 587.37 ms vs 24.95 ms (584.7×) vs 61.71 ms (236.4×); large_direct 10 066.93 ms vs 20 179.44 ms (0.5×) vs 9 135.54 ms (1.1×); scale_5000 13.27 ms vs 3.06 ms (4.3×) vs 4.74 ms (2.8×); scale_1000 parallel 0.3× |
| **Workload** | LOESS smoothing of synthetic sine, financial, damped-oscillator, step-function and pathological series from 500 to 100,000 points, varying span, robustness iterations and surface mode |
| **Metric** | mean time (10 runs) |
| **Toolchain** | rfastloess 3.x (extendr); R version not stated |
| **Last commit** | 2026-11-18 |
| **Platforms** | R via r-universe and conda-forge |
| **Install** | install.packages("rfastloess", repos = "https://thisisamirv.r-universe.dev") |
| **Links** | [repository](https://github.com/thisisamirv/loess-project) · [documentation](https://thisisamirv.r-universe.dev/rfastloess) · [benchmark](https://github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c939e5bc3d63d4e88b/benchmarks/README.md) |

## Verdict

The headline 47.3x serial and 236.4x parallel come from two of 31 scenarios, and the two sides do not fit the same model: the benchmark calls rfastloess with degree = "linear" while stats::loess runs its default quadratic local fit, and the default gaussian family skips the robustness iterations rfastloess performs. On the large exact-fit case (surface = "direct") serial rfastloess was 2x slower than R (0.5x) and parallel only 1.1x faster. Typical 5,000-point scenarios show about 4-14x, on an unstated machine.

**Why tier C:** First-party; the benchmark scripts, Makefile and raw JSON output are in the repository, but no hardware, R version or thread count is given, and the settings differ between the two implementations.

## Use it when

- Smoothing tens of thousands of points where local-linear LOESS is acceptable
- You want the same LOESS implementation across R, Python and other bindings

## Skip it when

- You need results matching stats::loess's default quadratic fit
- Inputs of about 1,000 points or fewer, where parallel mode was slower than R (0.3x)

## How it is fast

Local regressions are computed in Rust with an optional parallel backend and its own interpolation surface; part of the gap is that the benchmark asks it for cheaper local-linear fits than stats::loess's default quadratic.

## What it costs

- Different defaults (degree, boundary handling, scaling) from stats::loess
- Needs Rust to build from source

## Problems with the evidence

- rfastloess is benchmarked with degree = "linear"; stats::loess uses degree 2 by default
- stats::loess's default gaussian family ignores the iteration count, so the two sides do different robustness work
- No hardware, R version or thread count stated

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> `fastLoess` beats the competition by being **47.3× faster than R's `stats::loess` in serial mode** and **236.4× faster in parallel compared to R's `stats::loess`**
>
> — [github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c93…](https://github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c939e5bc3d63d4e88b/README.md)

> | large_direct | 10 066.93 ms | 20 179.44 ms (0.5×) | 9 135.54 ms (1.1×) | | large_high_fraction | 14 587.37 ms | 24.95 ms (584.7×) | 61.71 ms (236.4×) |
>
> — [github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c93…](https://github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c939e5bc3d63d4e88b/benchmarks/README.md)

> | large_interp | 1 274.90 ms | 26.95 ms (47.3×) | 18.88 ms (67.5×) | | scale_1000 | 1.41 ms | 0.80 ms (1.8×) | 4.21 ms (0.3×) |
>
> — [github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c93…](https://github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c939e5bc3d63d4e88b/benchmarks/README.md)

> | scale_5000 | 13.27 ms | 3.06 ms (4.3×) | 4.74 ms (2.8×) |
>
> — [github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c93…](https://github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c939e5bc3d63d4e88b/benchmarks/README.md)

> In this run, `large_direct` is the large exact-fit case where `stats::loess` is faster than serial rfastloess; parallel rfastloess is 1.1× faster than R.
>
> — [github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c93…](https://github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c939e5bc3d63d4e88b/benchmarks/README.md)

> parallel = isTRUE(getOption("rfastloess.parallel")),         degree = "linear",         boundary_policy = "noboundary",         scaling_method = "mar",         surface_mode = "interpolation"
>
> — [github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c93…](https://github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c939e5bc3d63d4e88b/benchmarks/rfastloess.R)

> family = "symmetric" is required for stats::loess to     # actually perform robustness reweighting passes; the default     # family = "gaussian" ignores loess.control's iterations entirely.
>
> — [github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c93…](https://github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c939e5bc3d63d4e88b/benchmarks/stats_loess.R)

> loess(             data$y ~ data$x,             span = 0.1,             control = loess.control(iterations = 3, surface = "interpolate")         )
>
> — [github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c93…](https://github.com/thisisamirv/loess-project/blob/b2ad22e01b206a49eee743c939e5bc3d63d4e88b/benchmarks/stats_loess.R)

</details>

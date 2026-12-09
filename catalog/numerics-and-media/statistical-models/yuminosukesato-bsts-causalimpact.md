# bsts-causalimpact (CausalImpact for Python with a Rust Gibbs sampler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3) sampler with a Python API` · `MIT` · 🟡 stale

> A Python CausalImpact whose Rust Gibbs sampler runs the R bsts model 11-31x faster than R's CausalImpact.

| | |
|---|---|
| **Beats** | R's CausalImpact package on bsts (C++ sampler under R), called via Rscript with timing inside R |
| **Claimed result** | 1,000 MCMC iterations: T=5000 0.330s vs 10.264s (31x); T=1000 0.069s vs 2.108s (31x); T=1000 with 5 covariates 0.197s vs 2.171s (11x); T=100 0.008s vs 0.213s (26x) |
| **Workload** | CausalImpact analysis (local-level BSTS, optional regression covariates) on synthetic series of 100-5000 points |
| **Metric** | median of 3 runs of the full CausalImpact call |
| **Last commit** | 2026-03-26 |
| **Platforms** | CPython wheels |
| **Install** | pip install bsts-causalimpact |
| **Links** | [repository](https://github.com/yuminosukesato/bsts-causalimpact) · [documentation](https://pypi.org/project/bsts-causalimpact/) · [benchmark](https://github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f7526eaefab52af8a652430b7/benchmarks/results.md) |

## Verdict

The harness is fair on start-up costs: the R side is timed with proc.time() inside the script after library() and data loading, so Rscript start-up is excluded. With no covariates the Rust sampler is 26-31x faster than R CausalImpact for 1,000 iterations (5000 points: 0.330s vs 10.264s); with five covariates (spike-and-slab) it is 11x. The README matches the committed results file. The machine is given only as 'see CI environment', the runs are medians of three, and the TensorFlow Probability column was not measured (N/A). Statistical agreement with R is claimed but not part of this timing table.

**Why tier C:** First-party, with a public harness and a committed results file, but no hardware, R/bsts versions or date.

## Use it when

- You run many CausalImpact analyses (placebo tests, many markets) and want R-compatible results in Python

## Skip it when

- You need R bsts features beyond local level + regression (seasonality and other state components may differ)

## How it is fast

The Kalman filter, simulation smoother and Gibbs updates run in compiled Rust in one call, without R's per-iteration interpreter and object overhead.

## What it costs

- Reimplementation: results match R statistically, not draw for draw

## Problems with the evidence

- Machine not stated ('see CI environment')
- The Python side runs niter plus niter/2 warm-up draws; R's niter includes burn-in

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | 5000 | 0 | 1000 | 0.330s | 10.264s | N/A | 31.1x | - |
>
> — [github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f75…](https://github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f7526eaefab52af8a652430b7/benchmarks/results.md)

> | 1000 | 5 | 1000 | 0.197s | 2.171s | N/A | 11.0x | - |
>
> — [github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f75…](https://github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f7526eaefab52af8a652430b7/benchmarks/results.md)

> Median of 3 runs. Machine: see CI environment.
>
> — [github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f75…](https://github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f7526eaefab52af8a652430b7/benchmarks/results.md)

> | 1000 | 0 | 1000 | 0.069s | 2.108s | 31x |
>
> — [github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f75…](https://github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f7526eaefab52af8a652430b7/README.md)

> | 100 | 0 | 1000 | 0.008s | 0.213s | 26x |
>
> — [github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f75…](https://github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f7526eaefab52af8a652430b7/README.md)

> | 5000 | 0 | 1000 | 0.330s | 10.264s | 31x |
>
> — [github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f75…](https://github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f7526eaefab52af8a652430b7/README.md)

> | 1000 | 5 | 1000 | 0.197s | 2.171s | 11x |
>
> — [github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f75…](https://github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f7526eaefab52af8a652430b7/README.md)

> t1 <- proc.time() ci <- CausalImpact(df, c(1, {pre[1] + 1}), c({post[0] + 1}, {post[1] + 1}),                    model.args=list(niter={niter})) t2 <- proc.time()
>
> — [github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f75…](https://github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f7526eaefab52af8a652430b7/benchmarks/benchmark.py)

> model_args={"niter": niter, "nwarmup": niter // 2, "seed": 42},
>
> — [github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f75…](https://github.com/yuminosukesato/bsts-causalimpact/blob/d82b9f34e375ab5f7526eaefab52af8a652430b7/benchmarks/benchmark.py)

</details>

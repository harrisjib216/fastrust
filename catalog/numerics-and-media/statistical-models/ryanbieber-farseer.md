# Farseer (Prophet-style forecasting with a Rust core, against Prophet)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (PyO3) calling CmdStan` · `GPL-3.0-or-later` · 🟡 stale

> Prophet look-alike with a Rust core that runs Prophet's own Stan model through the same CmdStan L-BFGS; its 5-10x speedup has no benchmark behind it.

| | |
|---|---|
| **Beats** | Prophet (Python), which fits its Stan model with CmdStan's L-BFGS through cmdstanpy |
| **Claimed result** | 1,000 daily observations: Prophet ~15-20s vs Farseer ~8-10s single thread, ~2-3s on 8 cores ('5-8x faster'). Second table: 1000 obs ~20s vs ~8s vs ~3s (6.7x); 2000 obs ~40s vs ~15s vs ~5s (8x). Headline: 5-10x faster |
| **Workload** | Fitting a forecasting model to 100-2,000 daily observations (no script or dataset in the repository) |
| **Metric** | fit time |
| **Last commit** | 2025-11-01 |
| **Platforms** | CPython via PyPI; needs a CmdStan-compiled model |
| **Install** | pip install farseer |
| **Links** | [repository](https://github.com/ryanbieber/farseer) · [documentation](https://ryanbieber.github.io/farseer/) · [benchmark](https://github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9a31286a2/README.md) |

## Verdict

The 5-10x claim has no benchmark script, hardware or versions behind it, and the README's two tables disagree with each other (Prophet ~15-20s vs ~20s for 1,000 observations; '5-8x' vs '6.7x'). Farseer compiles Prophet's own prophet.stan and fits it with CmdStan's L-BFGS, the same optimizer Prophet calls for series of 100 or more points, so a 5-8x gap in fitting would need explaining; the multi-core figures compare 8 cores against Prophet's single-threaded default.

**Why tier D:** Approximate, rounded first-party figures ('~8-10s') with no code, hardware or versions; directional at best.

## Skip it when

- You want a faster Prophet: profile your Prophet fit first; the optimizer is the same
- GPL-3.0 is a problem for your codebase

## How it is fast

Data preparation and Fourier features are computed in Rust, and fitting can run CmdStan with several threads; the optimization itself is Prophet's model under CmdStan, as in Prophet.

## What it costs

- GPL-3.0-or-later license, unlike Prophet's MIT

## Problems with the evidence

- No benchmark code, hardware or library versions
- README tables contradict each other
- Multi-core numbers against a single-threaded default
- No activity since November 2025

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | **🚀 Performance** | Rust-powered, 5-10x faster | Python/Stan |
>
> — [github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9…](https://github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9a31286a2/README.md)

> **Benchmark: 1000 observations, daily data**
>
> — [github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9…](https://github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9a31286a2/README.md)

> | **Prophet** | ~15-20s | N/A (not supported) | ~200MB | | **Farseer** | ~8-10s | **~2-3s (8 cores)** ⚡ | ~50MB |
>
> — [github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9…](https://github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9a31286a2/README.md)

> **Speedup: 5-8x faster** with multithreading!
>
> — [github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9…](https://github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9a31286a2/README.md)

> | 1000 obs | ~20s | ~8s | ~3s | 6.7x | | 2000 obs | ~40s | ~15s | ~5s | 8x |
>
> — [github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9…](https://github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9a31286a2/README.md)

> We fit models using **Rust-optimized algorithms** and **CmdStan's L-BFGS optimizer**
>
> — [github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9…](https://github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9a31286a2/README.md)

> model_source="${repo_root}/stan/prophet.stan"
>
> — [github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9…](https://github.com/ryanbieber/farseer/blob/dab612945c67b39426cd5ea2d5897ae9a31286a2/build_prophet_model.sh)

> algorithm='Newton' if cast(float, data_list['T']) < 100 else 'LBFGS',
>
> — [github.com/facebook/prophet/blob/bc14ac2f7a14b70e4f3755b108acb5ccd6…](https://github.com/facebook/prophet/blob/bc14ac2f7a14b70e4f3755b108acb5ccd6b2265e/python/prophet/models.py)

</details>

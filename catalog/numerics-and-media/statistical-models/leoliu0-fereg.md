# fixreg / fereg (high-dimensional fixed-effects regression for R, Python and Stata on one Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core with R (extendr), Python and Stata plugin front ends` · `MIT` · 🟢 active

> A Rust fixed-effects regression engine with fixest-compatible R syntax that ran 5x faster than fixest on plain OLS and 16-100x faster on Poisson and hard fixed-effect graphs at 10M rows.

| | |
|---|---|
| **Beats** | fixest 0.14.2 in R, pyfixest 0.60.0 in Python, and reghdfe / ivreghdfe / ppmlhdfe in Stata 19.5 MP |
| **Claimed result** | Seconds per call, 10 million observations, 16 threads, fixreg R vs fixest vs pyfixest vs Stata incumbent: OLS y ~ x1, 3 FEs 0.25 vs 1.27 vs 2.61 vs 31.4; OLS 3 FEs difficult 0.34 vs 35.8 vs 5.93 vs >900; Poisson PML 2.60 vs 43.1 vs 202.8 vs 235.6; Logit 3 FEs 2.04 vs 8.84 vs 26.7; R gate summary 273 PASS, 0 FAIL |
| **Workload** | OLS, IV/2SLS, Poisson PML and logit with 2-3 high-dimensional fixed effects on the fixest/pyfixest benchmark DGPs (individual x year panels with randomly or cyclically assigned firms), 10^4 to 10^7 observations, plus AKM worker-firm designs |
| **Metric** | seconds per estimation call (median of 3 timed runs after a warm-up) |
| **Hardware** | AMD Ryzen 9 9950X (16 cores / 32 threads, AVX-512), 186 GB RAM; machine shared with compile jobs |
| **OS** | Arch Linux, kernel 7.2.9 |
| **Toolchain** | fixreg 0.2.1 built with fat LTO, codegen-units = 1, target-cpu=x86-64-v2; R 4.6.1, fixest 0.14.2, Python 3.14.3, pyfixest 0.60.0, Stata 19.5 MP |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-04 |
| **Platforms** | R 4.2+ (CRAN as fereg), Python 3.10+, Stata 16+ |
| **Install** | install.packages("fereg") |
| **Links** | [repository](https://github.com/leoliu0/fereg) · [documentation](https://cran.r-project.org/package=fereg) · [benchmark](https://github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f7e0/README.md) |

## Verdict

At 10 million observations and 16 threads the R front end ran OLS with 3 fixed effects in 0.25 s against fixest's 1.27 s, Poisson PML in 2.60 s against 43.1 s, and the 'difficult' fixed-effect graph in 0.34 s against 35.8 s, while Stata's reghdfe, ivreghdfe and ppmlhdfe took 67-108x as long as fixreg's own Stata front end. The project's own 273-row grid (10^4-10^7 rows, 16 and 1 threads) reports the R package faster than fixest and pyfixest in every row. Most of the gain is algorithmic: one fixed effect is eliminated exactly and the rest solved by preconditioned conjugate gradients rather than alternating projections.

**Why tier A:** First-party, but the harness, data generators and every raw timing are in the repository, with the CPU, OS, thread settings, solver tolerances and every incumbent's version recorded; the release profile and target-cpu are stated.

## Use it when

- Large panel regressions with several high-dimensional fixed effects in R, Python or Stata
- Poisson or logit models with fixed effects, where fixest and ppmlhdfe are slowest

## Skip it when

- Small models where fixest already returns in milliseconds
- You rely on fixest features fereg does not mirror

## How it is fast

The largest fixed effect is eliminated exactly and the remaining system is solved with preconditioned conjugate gradients on cell-compressed sufficient statistics, multithreaded in Rust; fixest and reghdfe iterate alternating projections, which converge slowly on poorly connected fixed-effect graphs.

## What it costs

- Results match fixest to numerical precision, not bit for bit, and the convergence criterion differs
- Source builds need a Rust toolchain (rustc >= 1.85)

## Problems with the evidence

- First-party gate built to show fixreg winning; timings with system.time() at 1 ms resolution on a machine shared with compile jobs
- The README table is from fixreg 0.2.1; the current R package is newer
- Synthetic DGPs only

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Seconds per estimation call at 10 million observations and 16 threads, data in memory: the median of 3 timed runs after a warm-up (1 run when the warm-up takes over 60 s); `>900` = the job did not finish within its 900 s limit
>
> — [github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f…](https://github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f7e0/README.md)

> | OLS `y ~ x1`, 3 FEs | 0.29 | 0.24 | 0.25 | 31.4 | 1.93 | 2.61 | 1.27 |
>
> — [github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f…](https://github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f7e0/README.md)

> | OLS `y ~ x1`, 3 FEs, difficult | 0.38 | 0.32 | 0.34 | >900 | 73.5 | 5.93 | 35.8 |
>
> — [github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f…](https://github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f7e0/README.md)

> | Poisson PML, 3 FEs, robust | 3.15 | 2.68 | 2.60 | 235.6 | — | 202.8 | 43.1 | | Logit, 3 FEs | 2.27 | 2.25 | 2.04 | — | — | 26.7 | 8.84 |
>
> — [github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f…](https://github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f7e0/README.md)

> The solver eliminates the largest fixed effect exactly and solves the remaining system with a preconditioned conjugate-gradient method on cell-compressed sufficient statistics.
>
> — [github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f…](https://github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f7e0/README.md)

> **fixreg_r gate summary:** 273 PASS, 0 FAIL.
>
> — [github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f…](https://github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f7e0/bench/RESULTS.md)

> - AMD Ryzen 9 9950X: 16 cores / 32 threads, AVX-512. - 186 GB RAM. - Arch Linux, kernel 7.2.9-arch1-1. - The machine is shared with compile jobs.
>
> — [github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f…](https://github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f7e0/bench/ENVIRONMENT.md)

> built by maturin with the workspace `release` profile (fat LTO, 1 codegen unit) and the repository `.cargo/config.toml` (`target-cpu=x86-64-v2`)
>
> — [github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f…](https://github.com/leoliu0/fereg/blob/0a69299fbd14381980a8d64889798312fda2f7e0/bench/ENVIRONMENT.md)

</details>

# dml-rs (double/debiased machine learning in Rust, for Python and R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core with Python (PyO3) and R bindings` · `MIT OR Apache-2.0` · 🟢 active

> A Rust reimplementation of DoubleML that returns the same estimates 1.7-11x faster, and runs 15-93x faster than causal-inference R packages written in plain R.

| | |
|---|---|
| **Beats** | DoubleML 0.11.4 with scikit-learn 1.9.1 learners in Python; grf, policytree, synthdid, causalweight and contdid in R |
| **Claimed result** | Wall-clock, 5-fold cross-fitting, Intel Core i5-1240P: PLR Lasso CV n=10 000 0.05 s vs 0.47 s (9.3×); PLR gradient boosting n=50 000 23.08 s vs 195.83 s (8.5×); PLR histogram boosting n=1 000 000 18.37 s vs 30.69 s (1.7×); R: causal forest n=50 000 76 s vs 104 s (1.4×); synthdid placebo SE 0.45 s vs 29.0 s (65×); continuous DiD n=20 000 0.125 s vs 11.7 s (93×) |
| **Workload** | Partially linear (PLR) and interactive (IRM) DML models with Lasso, random forest and boosting learners on simulated data with 20 covariates (10,000-1,000,000 rows), plus causal forests, policy trees, synthetic DiD, mediation and continuous DiD against the R packages |
| **Metric** | wall-clock seconds for one complete fit |
| **Hardware** | Laptop, Intel Core i5-1240P (12 cores, 16 threads), 8 GB |
| **OS** | Windows 11 |
| **Toolchain** | dml-rs 1.x, Python 3.13, DoubleML 0.11.4, scikit-learn 1.9.1; rustc not stated (rust-version 1.80) |
| **Last commit** | 2026-11-21 |
| **Platforms** | Python (PyPI) and R (r-universe) |
| **Install** | pip install dml-rs  (R: install.packages("dmlrs", repos = c("https://asadgudzevic94.r-universe.dev", "https://cloud.r-project.org"))) |
| **Links** | [repository](https://github.com/AsadGudzevic94/dml-rs) · [documentation](https://asadgudzevic94.github.io/dml-rs/) · [benchmark](https://asadgudzevic94.github.io/dml-rs/benchmarks/) |

## Verdict

With identical estimates, dml-rs fit the same DoubleML models 1.7-10.9x faster across 16 configurations, the gain shrinking as learners dominate (histogram boosting at 1M rows: 18.37 s vs 30.69 s). Against R, it is only 1.4-2.8x faster than grf's C++ causal forest and 1.6-2.1x faster than policytree, but 15-93x faster than packages written in R itself (synthdid, causalweight, contdid), which the author attributes mostly to R.

**Why tier C:** First-party; scripts and the laptop's CPU, memory, OS and library versions are published, but timings are the best (Python) or less favourable (R) of two runs on a Windows laptop, and no rustc version is stated.

## Use it when

- DoubleML-style causal estimates with gradient boosting or cross-validated Lasso nuisances
- Replacing synthdid, causalweight or contdid in R, where the R code itself is the bottleneck

## Skip it when

- Large data with multi-threaded learners, where the gain falls to about 1.7-2x
- Causal forests in R, where grf's C++ is within 1.4-1.7x

## How it is fast

Cross-fitting folds run in parallel on one Rust thread pool with built-in learners that reproduce scikit-learn's arithmetic, so there is no Python between folds; most of the gain is on single-threaded learners such as gradient boosting and cross-validated Lasso.

## What it costs

- Only the built-in learners run in Rust; arbitrary scikit-learn estimators are not supported the same way

## Problems with the evidence

- One Windows laptop with 8 GB; best or worst of two runs rather than a distribution
- dml-rs's built-in learners replace scikit-learn's, so learner speed is part of the comparison

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Machine: a laptop with an Intel Core i5-1240P (12 cores, 16 threads) and 8 GB of memory, Windows 11, Python 3.13. Times are wall-clock seconds for one complete fit (the faster of two runs; one run for DoubleML at 1 000 000 observations).
>
> — [asadgudzevic94.github.io/dml-rs/benchmarks/](https://asadgudzevic94.github.io/dml-rs/benchmarks/)

> PLR Lasso, CV penalty 10 000 0.05 s 0.47 s 9.3×
>
> — [asadgudzevic94.github.io/dml-rs/benchmarks/](https://asadgudzevic94.github.io/dml-rs/benchmarks/)

> PLR Gradient boosting (100 trees) 50 000 23.08 s 195.83 s 8.5×
>
> — [asadgudzevic94.github.io/dml-rs/benchmarks/](https://asadgudzevic94.github.io/dml-rs/benchmarks/)

> PLR Histogram gradient boosting (100 trees) 1 000 000 18.37 s 30.69 s 1.7×
>
> — [asadgudzevic94.github.io/dml-rs/benchmarks/](https://asadgudzevic94.github.io/dml-rs/benchmarks/)

> Causal forest, 2000 trees 50 000 76 s 104 s 1.4×
>
> — [asadgudzevic94.github.io/dml-rs/benchmarks/](https://asadgudzevic94.github.io/dml-rs/benchmarks/)

> Synthetic DiD, placebo standard error (200 replications) 39 × 31 0.45 s 29.0 s 65×
>
> — [asadgudzevic94.github.io/dml-rs/benchmarks/](https://asadgudzevic94.github.io/dml-rs/benchmarks/)

> Continuous DiD 20 000 0.125 s 11.7 s 93×
>
> — [asadgudzevic94.github.io/dml-rs/benchmarks/](https://asadgudzevic94.github.io/dml-rs/benchmarks/)

> synthdid, causalweight and contdid are written in R itself, which explains most of their gap.
>
> — [asadgudzevic94.github.io/dml-rs/benchmarks/](https://asadgudzevic94.github.io/dml-rs/benchmarks/)

> Same models, same data, 5-fold cross-fitting: dml-rs with its built-in learners against DoubleML with the matching scikit-learn learners, on a 16-thread laptop (Intel i5-1240P).
>
> — [github.com/AsadGudzevic94/dml-rs/blob/cb5c819e7d64916a87e6c6a96fc74…](https://github.com/AsadGudzevic94/dml-rs/blob/cb5c819e7d64916a87e6c6a96fc74287f78a68be/README.md)

</details>

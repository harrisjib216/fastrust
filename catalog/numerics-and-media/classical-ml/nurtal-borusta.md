# boruta-rs (Rust Boruta feature selection with Python bindings, against BorutaPy and R Boruta)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (rayon) with optional PyO3 Python bindings` · `MIT` · 🟡 stale

> Rust Boruta feature selector claiming 2.4x over BorutaPy on one synthetic dataset, using a different importance measure that selects different features, with no published harness.

| | |
|---|---|
| **Beats** | BorutaPy (scikit-learn-contrib, random forest with n_jobs=-1), the usual Python Boruta, and the original R Boruta package |
| **Claimed result** | Synthetic, 500 observations, 10 features: boruta-rs ~1.4s vs BorutaPy ~3.2s vs R ~8.4s (2.4× faster than Python, 6.2× faster than R). Iris: ~0.13s vs ~1.3s vs ~2.2s. Wine: ~1.7s vs ~2.2s vs R ~0.9s |
| **Workload** | Boruta all-relevant feature selection with 100-tree random forests, max_iter 100, alpha 0.01 with Bonferroni: a synthetic 500 x 10 dataset (5 informative), Iris and Wine |
| **Metric** | approximate wall time of one fit |
| **Hardware** | unnamed 16-core machine |
| **Last commit** | 2026-03-17 |
| **Platforms** | Rust crate (crates.io); Python bindings built with maturin |
| **Install** | cargo add boruta-rs; for Python, build python/ with maturin |
| **Links** | [repository](https://github.com/Nurtal/borusta) · [documentation](https://docs.rs/boruta-rs) · [benchmark](https://github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167411f/README.md) |

## Verdict

The 2.4x-over-Python and 6.2x-over-R headline is one synthetic 500-row dataset; no benchmark code, machine model or library versions are published and the times are approximate (~1.4 s vs ~3.2 s). boruta-rs uses out-of-bag permutation importance where BorutaPy and R use impurity (MDI) importance, so the runs do different work and stop at different points (18 iterations against R's 273), and on Iris and Wine they reach different answers: boruta-rs keeps 2 of 4 and 4 of 13 features where both baselines confirm all of them. On Wine, R was faster (~0.9 s vs ~1.7 s).

**Why tier D:** First-party README table with approximate times on an unnamed 16-core machine; no harness, versions or raw data published.

## Use it when

- You run Boruta-style all-relevant selection from Rust, or many times from Python, and accept OOB permutation importance instead of MDI

## Skip it when

- You need results that match BorutaPy or R Boruta: on Iris and Wine it confirmed far fewer features
- Small datasets where R Boruta was already faster

## How it is fast

Random forests are trained in parallel Rust with rayon and features rejected early are dropped from later iterations; out-of-bag permutation importance separates shadow features sharply, so the binomial test decides in fewer iterations than R's impurity-based runs.

## What it costs

- More conservative selections than MDI-based Boruta on small datasets
- Early 0.1.0 release with a single maintainer

## Problems with the evidence

- No benchmark code, library versions or CPU model; times are approximate
- Different importance measure and iteration counts from both baselines, so speed and selections are not like for like
- BorutaPy's iteration count is listed only as 'auto'

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | **boruta-rs** (Rust) | f0–f4 ✅ | f5–f9 ✅ | 18 | **~1.4s** | | BorutaPy (Python, `n_jobs=-1`) | f0–f4 ✅ | f5–f9 ✅ | auto | ~3.2s | | Boruta (R) | f0–f4 ✅ | f5–f9 ✅ | 273 | ~8.4s |
>
> — [github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167…](https://github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167411f/README.md)

> boruta-rs is **2.4× faster than Python** and **6.2× faster than R**.
>
> — [github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167…](https://github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167411f/README.md)

> Conditions: 500 observations, `max_iter = 100`, `n_estimators = 100`, `alpha = 0.01` (Bonferroni), 16-core machine.
>
> — [github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167…](https://github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167411f/README.md)

> | **boruta-rs** | petal_length, petal_width | sepal_length, sepal_width | **~0.13s** | | BorutaPy | all 4 | — | ~1.3s | | Boruta (R) | all 4 | — | ~2.2s |
>
> — [github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167…](https://github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167411f/README.md)

> | **boruta-rs** | 4 | 8 | magnesium | **~1.7s** | | BorutaPy | all 13 | — | — | ~2.2s | | Boruta (R) | all 13 | — | — | ~0.9s |
>
> — [github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167…](https://github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167411f/README.md)

> This makes boruta-rs more conservative than R/Python (which use MDI).
>
> — [github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167…](https://github.com/Nurtal/borusta/blob/5cc007e5ceeca457d5b6573e14b54af4e167411f/README.md)

</details>

# polars-ols (least-squares regression as a Polars plugin, in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (pyo3-polars plugin)` · `MIT` · 🟡 stale

> Polars expressions for OLS, ridge, WLS, elastic net, rolling and recursive least squares, several times faster than the NumPy, scikit-learn and statsmodels round trip on small and wide problems.

| | |
|---|---|
| **Beats** | NumPy lstsq/QR, scikit-learn Ridge and ElasticNet, and statsmodels WLS, RecursiveLS and RollingOLS, each fed from a Polars DataFrame |
| **Claimed result** | n_samples=2_000, n_features=5: Least Squares (QR) 195 µs vs 466 µs NumPy (2.4x); Ridge (Cholesky) 171 µs vs 1.02 ms sklearn (5.9x); WLS 334 µs vs 2.04 ms statsmodels (6.1x). n_samples=10_000, n_features=100: Least Squares (SVD) 23.8 ms vs 26.6 ms (1.1x); Ridge (Cholesky) 5.36 ms vs 475 ms (88.7x); Elastic Net 22.7 ms vs 138 ms (6.1x); Recursive Least Squares 270 ms vs 57.8 sec (1017.0x) |
| **Workload** | Fitting and predicting OLS (QR, SVD), ridge, weighted least squares, elastic net, recursive and rolling least squares on random data of 2,000 x 5 and 10,000 x 100, from and back into a Polars DataFrame |
| **Metric** | pyperf mean ± std dev |
| **Hardware** | Apple M2 Max, 32 GB RAM |
| **OS** | macOS Sonoma 14.2.1 |
| **Toolchain** | Rust nightly (rust-toolchain.toml); faer and ndarray |
| **Last commit** | 2025-11-03 |
| **Platforms** | CPython 3.8+ with Polars |
| **Install** | pip install polars-ols |
| **Links** | [repository](https://github.com/azmyrajab/polars_ols) · [documentation](https://pypi.org/project/polars-ols/) · [benchmark](https://github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd88e5febc5d/README.md#benchmark) |

## Verdict

On 2,000 x 5 data the plugin is 1.6-6.1x faster than the NumPy, scikit-learn and statsmodels equivalents, and on 10,000 x 100 ridge (Cholesky) is 88.7x faster than scikit-learn; plain least squares gains little (1.1x vs NumPy SVD) as the README itself says. The largest figure, 1017x for recursive least squares, compares a different model (exponential forgetting with half_life=252) against statsmodels' Kalman-filter RecursiveLS with a ±43.7 s spread.

**Why tier C:** First-party; pyperf on a named machine and OS with the harness in tests/benchmark.py, but no library versions, Rust is a nightly toolchain and there is no date (macOS Sonoma 14.2.1 places it around early 2024).

## Use it when

- Fitting many small regressions inside Polars pipelines, for example per group or rolling over time
- Rolling or recursive least squares on long series

## Skip it when

- A single large least-squares solve, where NumPy's LAPACK lstsq is within 1.1-1.6x
- You need statsmodels' inference output (standard errors, tests, diagnostics)

## How it is fast

Models are solved in Rust with faer and ndarray directly on the Polars columns, so there is no conversion to NumPy, no Python object overhead per fit, and rolling and recursive fits update incrementally in a native loop instead of statsmodels' general-purpose Python and Kalman-filter machinery.

## What it costs

- Built on a Rust nightly toolchain
- Tied to Polars plugin ABI compatibility

## Problems with the evidence

- The recursive least squares row compares different models: polars-ols uses exponential forgetting (half_life=252) and statsmodels' RecursiveLS runs a full Kalman filter
- The statsmodels WLS baseline goes through a formula (patsy) interface, which adds parsing time
- No library versions and no date; the repository has had no commits since November 2025

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> This benchmark was run on randomly generated data with [pyperf](https://github.com/psf/pyperf) on my Apple M2 Max macbook (32GB RAM, MacOS Sonoma 14.2.1).
>
> — [github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd…](https://github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd88e5febc5d/README.md)

> ### n_samples=2_000, n_features=5
>
> — [github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd…](https://github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd88e5febc5d/README.md)

> | Least Squares (QR)      | 195 µs ± 6 µs      | 466 µs ± 104 µs    | Numpy (QR)         | 2.4x                         |
>
> — [github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd…](https://github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd88e5febc5d/README.md)

> | Ridge (Cholesky)        | 171 µs ± 8 µs      | 1.02 ms ± 0.29 ms  | Sklearn (Cholesky) | 5.9x                         |
>
> — [github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd…](https://github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd88e5febc5d/README.md)

> | Weighted Least Squares  | 334 µs ± 13 µs     | 2.04 ms ± 0.22 ms  | Statsmodels        | 6.1x                         |
>
> — [github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd…](https://github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd88e5febc5d/README.md)

> ### n_samples=10_000, n_features=100
>
> — [github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd…](https://github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd88e5febc5d/README.md)

> | Least Squares (SVD)     | 23.8 ms ± 0.2 ms  | 26.6 ms ± 5.5 ms          | Numpy (SVD)           | 1.1x                         | | Ridge (Cholesky)        | 5.36 ms ± 0.16 ms | 475 ms ± 71 ms            | Sklearn (Cholesky)    | 88.7x                        |
>
> — [github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd…](https://github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd88e5febc5d/README.md)

> | Elastic Net (CD)        | 22.7 ms ± 0.2 ms | 138 ms ± 27 ms            | Sklearn               | 6.1x                         | | Recursive Least Squares | 270 ms ± 53 ms   | 57.8 sec ± 43.7 sec       | Statsmodels           | 1017.0x                      |
>
> — [github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd…](https://github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd88e5febc5d/README.md)

> Numpy's `lstsq` (uses divide-and-conquer SVD) is already a highly optimized call into LAPACK and so the scope for speed-up is relatively limited
>
> — [github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd…](https://github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd88e5febc5d/README.md)

> pl.col("y").least_squares.rls(                 *[pl.col(c) for c in data.columns if c != "y"],                 half_life=252,             )
>
> — [github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd…](https://github.com/azmyrajab/polars_ols/blob/c647fd297b75e099bac921fd4f27cd88e5febc5d/tests/benchmark.py)

</details>

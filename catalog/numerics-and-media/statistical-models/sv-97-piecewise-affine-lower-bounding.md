# PALB (exact least-absolute-deviations line fitting, Rust with Python API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Python bindings palb-py)` · `MIT OR Apache-2.0` · 🟢 active

> Exact L1 line fitting in Rust: half the real-data problems within 1.8x of the best time, where CPLEX needs 15.89x and R's L1pack 66.35x, with identical objectives.

| | |
|---|---|
| **Beats** | The usual exact L1-regression routes: the Barrodale-Roberts simplex in R's L1pack (Fortran/C), LP formulations solved by CPLEX, HiGHS and Clarabel (via good_lp), and statsmodels' IRLS quantile regression (inexact); scikit-learn's QuantileRegressor (HiGHS) checked as well |
| **Claimed result** | Runtime performance profiles, real ISD data: PALB reaches 50% of problems solved at τ ≈ 1.8, CPLEX at τ = 15.89 and L1pack at τ = 66.35; synthetic data: second-best L1pack solves about 50% within 6.5 times the best time; Clarabel failed on 617 out of 645 real series |
| **Workload** | Exact LAD (L1) straight-line fits on 32,100 synthetic datasets (linear, nonlinear and Cauchy-outlier ground truths, N = 10 to 10,000,000) and on 645 NOAA Integrated Surface Database temperature series (10 to about 2 million samples). |
| **Metric** | time (performance profiles and median runtime) |
| **Hardware** | AMD Ryzen 9 5900X at 4.6 GHz, 64 GiB DDR4-3200 |
| **Toolchain** | Rust 1.88.0 (-Ctarget-cpu=native, lto=true, mimalloc), Python 3.13.7, R 4.3.3; palb 0.1.2, good_lp with Clarabel 0.11.1, CPLEX 22.1.2.0, HiGHS 1.12.0; l1pack 0.60; statsmodels 0.14.5 |
| **Measured** | 2025-12 |
| **Last commit** | 2026-09-29 |
| **Platforms** | Any Rust target; Python wheels on PyPI |
| **Install** | cargo add palb (Python: pip install palb-py) |
| **Links** | [repository](https://github.com/SV-97/piecewise-affine-lower-bounding) · [documentation](https://docs.rs/palb) · [benchmark](https://arxiv.org/html/2512.20682v1) |

## Verdict

The arXiv preprint times PALB 0.1.2 against five solvers on 32,100 synthetic datasets (10 to 10 million points) and 645 NOAA temperature series, all on one Ryzen 9 5900X. All exact methods reach the same objective values. On the real data PALB solves half the problems within 1.8x of the best time, while CPLEX needs a factor of 15.89 and L1pack 66.35 to do the same. On synthetic data even L1pack, the runner-up, solves only about 50% of problems within 6.5 times the best method's time. Clarabel failed to converge on 617 of 645 real series at default settings, and statsmodels' inexact IRLS failed on 119 synthetic inputs, though it is faster than PALB on some easy problems. The gain is algorithmic: PALB uses subgradient lower bounds plus median selection instead of solving a general LP. The claim holds; the main caveats are that the benchmark is the authors' own and its harness is not published.

**Why tier C:** First-party preprint; hardware, Rust flags, allocator and solver versions are stated and the library is public, but the benchmark harness is not in the repository.

## Use it when

- Robust straight-line (one-predictor) L1 regression on large or many series
- Embedded or real-time use, given its small static memory footprint

## Skip it when

- Multiple predictors: PALB fits a single line only
- Quantiles other than the median, which it does not cover

## How it is fast

It minimizes the convex, piecewise-affine marginal objective over the slope, builds lower bounds from subgradients, and subdivides at their minima. Each step needs only a linear-time median selection (introselect) of residuals, so empirically the iteration count grows logarithmically and the runtime log-linearly.

## What it costs

- Specialized to the two-parameter LAD line problem

## Problems with the evidence

- First-party preprint, still under review
- LP solvers were driven through good_lp from Rust rather than their native front ends

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> It is consistently faster than publicly available implementations of LP based and IRLS based solvers.
>
> — [arxiv.org/html/2512.20682v1](https://arxiv.org/html/2512.20682v1)

> and L1pack reach a value of
>
> — [arxiv.org/html/2512.20682v1](https://arxiv.org/html/2512.20682v1)

> 15.89 \tau=15.89 and τ = 66.35 \tau=66.35 respectively, while ours does so at τ ≈ 1.8
>
> — [arxiv.org/html/2512.20682v1](https://arxiv.org/html/2512.20682v1)

> with even the second best method, L1pack, only managing to solve approximately 50 % 50\% of problems within approximately 6.5 6.5 times the time of the best method on those problems
>
> — [arxiv.org/html/2512.20682v1](https://arxiv.org/html/2512.20682v1)

> It shows that our method has identical results to Clarabel and HiGHS, and that the various methods are effecively equivalent in this case.
>
> — [arxiv.org/html/2512.20682v1](https://arxiv.org/html/2512.20682v1)

> Finally, Clarabel struggled significantly with this dataset, failing to produce a solution in 617 out of 645 cases
>
> — [arxiv.org/html/2512.20682v1](https://arxiv.org/html/2512.20682v1)

> In the runtime profile the IRLS method can be seen to be faster than our method on a subset of the problems
>
> — [arxiv.org/html/2512.20682v1](https://arxiv.org/html/2512.20682v1)

> aside from being slightly slower than bare HiGHS (likely due to the overhead incurred by the Python API) we observed similar results for this method.
>
> — [arxiv.org/html/2512.20682v1](https://arxiv.org/html/2512.20682v1)

> All benchmark data was obtained on a recent desktop computer with an AMD Ryzen 9 5900X processor clocked at 4.6
>
> — [arxiv.org/html/2512.20682v1](https://arxiv.org/html/2512.20682v1)

> Processor-specific optimizations (i.e. -Ctarget-cpu=native ) like autovectorization, as well as link-time optimizations ( lto=true ) were enabled for all our Rust compilations.
>
> — [arxiv.org/html/2512.20682v1](https://arxiv.org/html/2512.20682v1)

> We used Python 3.13.7 , Rust 1.88.0 and R 4.3.3 when running our experiments.
>
> — [arxiv.org/html/2512.20682v1](https://arxiv.org/html/2512.20682v1)

> Clarabel Rust Rust good_lp 0.11.1 CPLEX C Rust good_lp 22.1.2.0 HiGHS C++ Rust good_lp 1.12.0 L1pack Fortran, C R l1pack 0.60 Statsmodels Python (w/ Numpy) Python statsmodels 0.14.5 PALB (Ours) Rust Rust palb 0.1.2
>
> — [arxiv.org/html/2512.20682v1](https://arxiv.org/html/2512.20682v1)

> The core (`palb`) is implemented in Rust, but it also comes with a Python API (`palb_py`).
>
> — [github.com/SV-97/piecewise-affine-lower-bounding/blob/79a9f531cb22e…](https://github.com/SV-97/piecewise-affine-lower-bounding/blob/79a9f531cb22e6874b1f5e70e39939ba4d681dd5/README.md)

</details>

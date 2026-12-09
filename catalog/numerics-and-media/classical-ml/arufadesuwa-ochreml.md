# OchreML (scikit-learn-compatible estimators in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (rayon, wgpu, CUDA) with PyO3 bindings` · `MIT OR Apache-2.0` · 🟢 active

> Rust reimplementation of 63 scikit-learn estimators; its 103x-over-sklearn headline is measured on datasets of a few hundred rows, where sklearn's Python overhead dominates.

| | |
|---|---|
| **Beats** | scikit-learn 1.6.1 estimators (and PyTorch for the nn module), called from Python 3.13 |
| **Claimed result** | Classical ML suite (62 estimators, CPU 4c): 4.03x median, 103.05x max; OPTICS (350, 8) 3.67 ms vs 378.55 ms (103.05x); GammaRegressor (1200, 12) 0.87 ms vs 71.16 ms (82.04x; README: 0.79 ms vs 70.71 ms, 89.0x); LinearRegression (3200, 20) 3.23 ms vs 26.65 ms (8.26x); MLPClassifier 1.22x; import 0.61 ms vs 987.5 ms (1,618x) |
| **Workload** | fit + predict of 62 scikit-learn-compatible estimators on synthetic datasets of 128-3,200 rows and 8-20 features |
| **Metric** | Total fit + predict time |
| **Hardware** | 4-core x86_64 CPU (model not stated); 2x NVIDIA T4 for the GPU profile |
| **OS** | Linux |
| **Toolchain** | Python 3.13.18, scikit-learn 1.6.1, OchreML v0.3.7a1 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Python wheels (CPU, wgpu and CUDA backends) |
| **Install** | pip install ochreml |
| **Links** | [repository](https://github.com/arufadesuwa/ochreml) · [documentation](https://pypi.org/project/ochreml/) · [benchmark](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/docs/content/docs/core/explanation/benchmarks.mdx) |

## Verdict

The '62 / 62 wins' suite times fit plus predict on toy datasets of 128 to 3,200 rows, where scikit-learn's per-call input validation and Python orchestration dominate; the 103x OPTICS case is 350 rows by 8 features, and the README labels it .fit(X) while the benchmark page says fit plus predict. The README and benchmark page disagree on the same rows (GammaRegressor 0.79 vs 70.71 ms, 89.0x, against 0.87 vs 71.16 ms, 82.04x), the 'exact numerical parity' line is unsupported for the clustering and anomaly rows, which show no score comparison, and the 1,618x import figure compares a lazy PEP 562 import with scikit-learn's full import.

**Why tier C:** First-party; the machine is described only as a 4-core x86_64 Linux box and the benchmark harness is not in the repository.

## Use it when

- Many fits on small datasets (hyperparameter sweeps, per-group models) where per-call overhead matters

## Skip it when

- Large datasets, where the suite gives no evidence
- Code that needs scikit-learn's exact numerical behaviour for clustering or anomaly detection (no parity reported)

## How it is fast

Estimators are implemented natively in Rust with rayon and optional GPU backends, so a fit is one call into compiled code without scikit-learn's per-call parameter and input validation or Python-level loops (OPTICS in scikit-learn iterates in Python).

## What it costs

- Reimplementation: results can differ from scikit-learn (score_diff up to 0.01 on MLPClassifier)
- Young project with a large API surface

## Problems with the evidence

- Toy dataset sizes (128-3,200 rows)
- README and benchmark page give different numbers for the same estimators
- Import-time comparison is lazy import vs full import
- Benchmark harness not published

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> All numbers below come directly from OchreML `v0.3.7a1` benchmark runs against **scikit-learn `1.6.1`** on Linux (`x86_64`, 4 CPU cores)
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/docs/content/docs/core/explanation/benchmarks.mdx)

> Python `3.13.18`
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/docs/content/docs/core/explanation/benchmarks.mdx)

> | **Classical ML** | CPU 4c | 62 / 63 | 62 | 62 | **100.0%** | **4.03x** | **9.89x** | **103.05x** |
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/docs/content/docs/core/explanation/benchmarks.mdx)

> ## Classical ML — CPU 4c Highlights (Total Fit + Predict Time)
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/docs/content/docs/core/explanation/benchmarks.mdx)

> | `OPTICS` | Cluster | `(350, 8)` | 3.67 ms | 378.55 ms | **103.05x** | — |
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/docs/content/docs/core/explanation/benchmarks.mdx)

> | `GammaRegressor` | GLM | `(1200, 12)` | 0.87 ms | 71.16 ms | **82.04x** | 0.0001 |
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/docs/content/docs/core/explanation/benchmarks.mdx)

> | `LinearRegression` | Linear | `(3200, 20)` | 3.23 ms | 26.65 ms | **8.26x** | 0.0000 |
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/docs/content/docs/core/explanation/benchmarks.mdx)

> | `MLPClassifier` | Neural Net | `(1200, 12)` | 359.32 ms | 439.01 ms | **1.22x** | 0.0100 |
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/docs/content/docs/core/explanation/benchmarks.mdx)

> | **`GammaRegressor().fit(X, y)` (CPU 4c)** | **0.79 ms** | 70.71 ms (`scikit-learn`) | **89.0x faster** |
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/README.md)

> | **`OPTICS().fit(X)` (CPU 4c)** | **3.67 ms** | 378.55 ms (`scikit-learn`) | **103.0x faster** |
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/README.md)

> | **Cold Import (`import ochreml`)** | **0.61 ms** | 987.5 ms (`sklearn`) / 1,497.9 ms (`torch`) | **1,618x faster** |
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/README.md)

> **Instant Startup (PEP 562 Lazy Imports):**
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/README.md)

> Measured on CPU 4-core and 2x NVIDIA T4 GPU (`cuda:all`) with exact numerical parity:
>
> — [github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d…](https://github.com/arufadesuwa/ochreml/blob/cff1aa6e650d3b73a537afab3d82e9d595248961/README.md)

</details>

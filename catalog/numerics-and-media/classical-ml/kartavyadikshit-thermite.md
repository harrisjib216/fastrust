# Thermite (thermite-ml, Rust scikit-learn drop-in, against scikit-learn)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Python bindings via PyO3; optional wgpu GPU backend)` · `MIT` · 🟢 active

> Young Rust reimplementation of scikit-learn estimators whose 2-18x speedup claims come from selected single-shot rows; its own full results include slower models and mismatched tolerances.

| | |
|---|---|
| **Beats** | scikit-learn estimators with matching hyperparameters (LinearRegression, LogisticRegression, RandomForest, GradientBoosting, HistGradientBoosting, KMeans, LinearSVC, GaussianNB) |
| **Claimed result** | README, 100000 samples, train time sklearn vs Thermite: LinearRegression 0.015 vs 0.003 s (4.65x); LogisticRegression 1.63x; RandomForestClassifier 7.532 vs 2.368 s (3.18x); GradientBoostingRegressor 28.437 vs 11.798 s (2.41x); KMeans 2.41x. Same run, omitted from README: HistGradientBoostingClassifier 0.421 vs 0.750 s (0.56x); at 10000 samples LogisticRegression 0.003 vs 0.208 s (0.01x). BENCHMARKS.md: LogisticRegression (Sparse) 0.1119s vs 0.0061s (18.43x); LinearSVC (Sparse) 10.78x; LogisticRegression (Dense) 1.12x |
| **Workload** | Fitting and predicting common scikit-learn estimators on synthetic make_classification/make_regression/make_blobs data (10,000 and 100,000 samples, 20 features), plus sparse (1,000 features, 5% density) and categorical datasets of 20,000 rows |
| **Metric** | Single wall-clock fit (and predict) time per model, time.time(); speedup = scikit-learn time / Thermite time |
| **Hardware** | M2 Apple Silicon |
| **OS** | macOS |
| **Toolchain** | Not stated (thermite-ml 0.2.0 era; scikit-learn version not recorded) |
| **Last commit** | 2026-07-25 |
| **Platforms** | Python wheels (PyPI thermite-ml) |
| **Install** | pip install thermite-ml |
| **Links** | [repository](https://github.com/KartavyaDikshit/Thermite) · [benchmark](https://github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f0ccc5edf74e54e/benchmarks/benchmark_results.md) |

## Verdict

The README's 1.6-4.65x training table is a selection from the repository's full results, which at 100,000 samples also show HistGradientBoostingClassifier 0.56x (slower) and, at 10,000 samples, LogisticRegression at 0.01x (0.208 s vs 0.003 s); prediction was slower than scikit-learn for most models. Each cell is one time.time() call on millisecond-scale fits, the random forest compares Thermite's Rayon-parallel trees with scikit-learn's default single-job fit, and the headline 18.43x sparse LogisticRegression runs Thermite at tol=1e-2 against scikit-learn's saga at its default 1e-4.

**Why tier C:** First-party; both benchmark scripts and their output are in the repository and the README names an M2 Apple Silicon machine, but there are no library or toolchain versions, single unrepeated timings, and mismatched solver settings in some rows.

## Use it when

- Tree ensembles on categorical data where avoiding one-hot encoding matters, after checking accuracy against scikit-learn
- Experiments where you can verify results on your own data and are comfortable with a young library that falls back to scikit-learn for unported functions

## Skip it when

- Small fits measured in milliseconds, where its own table shows LogisticRegression 70x slower at 10,000 samples
- HistGradientBoosting or prediction-heavy workloads, which were slower than scikit-learn in its results
- You can already set n_jobs=-1 in scikit-learn's random forest, which removes most of the measured tree speedup

## How it is fast

Estimators are written in Rust over ndarray and sprs, release the GIL, and parallelize tree ensembles with Rayon; sparse linear models iterate CSR rows directly, and categorical splits avoid one-hot encoding.

## What it costs

- Partial API coverage with silent fallback to scikit-learn for unported functions

## Problems with the evidence

- One unrepeated time.time() measurement per cell, mostly on fits under 20 ms
- Sparse LogisticRegression compares tol=1e-2 with scikit-learn saga at its default tolerance; dense LogisticRegression uses tol=1e-3 vs 1e-4
- RandomForest compares parallel Thermite with single-job scikit-learn
- The README and BENCHMARKS.md report different speedups for the same models (LinearRegression 4.65x vs 2.58x)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | LinearRegression | 0.015 | 0.003 | **4.65x** | | LogisticRegression | 0.012 | 0.008 | **1.63x** | | RandomForestClassifier | 7.532 | 2.368 | **3.18x** | | GradientBoostingRegressor | 28.437 | 11.798 | **2.41x** | | KMeans | 0.017 | 0.007 | **2.41x** |
>
> — [github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f…](https://github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f0ccc5edf74e54e/README.md)

> Test environment: M2 Apple Silicon.
>
> — [github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f…](https://github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f0ccc5edf74e54e/README.md)

> | 10000 | LogisticRegression | 0.003 | 0.208 | 0.01x | 0.000 | 0.000 | 0.51x | 0.8892 | 0.8895 |
>
> — [github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f…](https://github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f0ccc5edf74e54e/benchmarks/benchmark_results.md)

> | 100000 | HistGradientBoostingClassifier | 0.421 | 0.750 | 0.56x | 0.031 | 0.067 | 0.47x | 0.8770 | 0.8698 |
>
> — [github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f…](https://github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f0ccc5edf74e54e/benchmarks/benchmark_results.md)

> | LinearRegression (Dense)    | 0.0269s        | 0.0104s    | 2.58x     | | LogisticRegression (Dense)  | 0.0075s        | 0.0067s    | 1.12x     |
>
> — [github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f…](https://github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f0ccc5edf74e54e/BENCHMARKS.md)

> | LogisticRegression (Sparse) | 0.1119s        | 0.0061s    | 18.43x    | | LinearSVC (Sparse)          | 0.0232s        | 0.0022s    | 10.78x    |
>
> — [github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f…](https://github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f0ccc5edf74e54e/BENCHMARKS.md)

> SklearnLogReg(max_iter=100, solver='saga'),         ThermiteLogReg(max_iter=100, tol=1e-2),
>
> — [github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f…](https://github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f0ccc5edf74e54e/benchmark.py)

> t0 = time.time()     sklearn_model.fit(X_sklearn, y)     t_sk = time.time() - t0
>
> — [github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f…](https://github.com/KartavyaDikshit/Thermite/blob/654cd9e9a6087c06b17a57a34f0ccc5edf74e54e/benchmark.py)

</details>

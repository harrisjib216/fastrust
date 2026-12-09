# ferrolearn (Rust scikit-learn equivalent with Python bindings, against scikit-learn)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (ndarray) with PyO3 Python bindings` · `MIT OR Apache-2.0` · 🟢 active

> Rust scikit-learn clone whose 1.4-9.8x geomeans lean on 50-row datasets; at 10,000 rows predict is mostly slower than scikit-learn, though iterative linear-model fits are 2-116x faster.

| | |
|---|---|
| **Beats** | scikit-learn 1.8.0 estimators called from the same Python process with identical hyperparameters and data |
| **Claimed result** | Family geomeans (fit / predict): regressor 8.21× / 4.39×, classifier 6.75× / 8.88×, cluster 1.35×, decomp 5.16× / 4.56×, preprocess 9.82× / 2.74×. At 10,000 x 100: LogisticRegression fit 717.6 ms vs 31.2 ms (23.0×) but predict 103.0 µs vs 193.0 µs (0.53×); PCA fit 4.1 ms vs 14.1 ms (0.29×); HistGradientBoostingRegressor fit 272.2 ms vs 980.6 ms (0.28×); StandardScaler transform 1.4 ms vs 3.4 ms (0.43×). Medium-size geomeans about 1.8x fit and 0.7x predict (derived from page data) |
| **Workload** | 144 paired fit/predict measurements of 50+ estimators on sklearn make_* datasets of 50x5, 1,000x10 and 10,000x100 (clustering 200 to 5,000 rows), 80/20 split, same metric on the hold-out |
| **Metric** | median wall time of fit and of predict/transform over 7 iterations, as speedup sklearn/ferrolearn; geometric mean per family |
| **Hardware** | AMD64 (CPU not stated) |
| **OS** | Linux 6.6.87 (WSL2) |
| **Toolchain** | ferrolearn 0.3.0 (Rust 1.85), scikit-learn 1.8.0, numpy 2.4.4, Python 3.13.12 |
| **Last commit** | 2026-06-26 |
| **Platforms** | Rust crates; Python bindings built from source with maturin |
| **Install** | cargo add ferrolearn; for Python, maturin develop --release in ferrolearn-python |
| **Links** | [repository](https://github.com/dollspace-gay/ferrolearn) · [documentation](https://docs.rs/ferrolearn) · [benchmark](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/BENCHMARKS.md) |

## Verdict

The 1.4-9.8x family geomeans are pooled over 50-, 1,000- and 10,000-row datasets, and the tiny 50x5 rows (fit speedups up to 949.4x, predict up to 4653.7x) mostly measure scikit-learn's per-call validation and joblib overhead. On the largest dataset (10,000 x 100) the published rows give a fit geomean of about 1.8x with 12 of 39 estimators slower, and a predict geomean of about 0.7x with 24 of 36 slower (derived from page data): PCA fit 0.29x, HistGradientBoosting 0.28x, KNeighbors 0.05x. Large wins remain for iterative linear solvers (LogisticRegression fit 23.0x, QuantileRegressor 116.0x).

**Why tier C:** First-party; the paired harness and raw JSON are in the repository and library versions are stated, but the machine is described only as WSL2 on AMD64 and the datasets top out at 10,000 rows.

## Use it when

- You fit many small models in a loop from Python and scikit-learn's per-call overhead dominates
- You fit linear models such as LogisticRegression, HuberRegressor or QuantileRegressor on tens of thousands of rows

## Skip it when

- Prediction or transform throughput on large batches matters: most medium-size predict rows were slower than scikit-learn
- You use HistGradientBoosting, PCA or k-nearest neighbours at scale, where scikit-learn was 3-20x faster

## How it is fast

Estimators are implemented directly in Rust over ndarray, skipping scikit-learn's Python-level input validation, parameter checks and joblib dispatch, which dominate on tiny inputs; some solvers differ (for example coordinate-Newton for LinearSVC and IRLS for QuantileRegressor instead of an LP solver), which is where the largest medium-size fit gains come from.

## What it costs

- Python bindings must be built from source with maturin
- Not every scikit-learn option or estimator is covered

## Problems with the evidence

- Datasets top out at 10,000 x 100; nothing at the sizes where scikit-learn's compiled kernels dominate
- Family geomeans pool tiny, small and medium rows; tiny rows reach hundreds or thousands of x on predict
- Some estimators use different solvers from scikit-learn, so speed differences partly reflect algorithm choice; accuracy matched closely on average
- Benchmarked 0.3.0; the workspace is now 0.5.0

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> comparisons — while running 1.4–9.8× faster on fit and 1.3–8.9× faster on predict.
>
> — [github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e27623…](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/README.md)

> | **regressor** | 43 | **8.21×** | **4.39×** | -0.0006 | 33/43 | | **classifier** | 51 | **6.75×** | **8.88×** | +0.0035 | 38/48 | | **cluster** | 15 | 1.35× | — | +0.0000 | 15/15 | | **decomp** | 15 | **5.16×** | **4.56×** | — | — | | **preprocess** | 14 | **9.82×** | **2.74×** | — | — |
>
> — [github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e27623…](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/BENCHMARKS.md)

> - scikit-learn 1.8.0 - ferrolearn 0.3.0 (Rust 1.85, edition 2024) - numpy 2.4.4 - Python 3.13.12 - Linux 6.6.87 (WSL2), AMD64
>
> — [github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e27623…](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/BENCHMARKS.md)

> | `tiny_50x5` | 50 | 5 | regression / 2-class classification | | `small_1Kx10` | 1,000 | 10 | regression / 2-class classification | | `medium_10Kx100` | 10,000 | 100 | regression / 2-class classification |
>
> — [github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e27623…](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/BENCHMARKS.md)

> | LogisticRegression | medium_10Kx100 | 717.6 ms | 31.2 ms | **23.0×** | 103.0 µs | 193.0 µs | 0.53× |
>
> — [github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e27623…](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/BENCHMARKS.md)

> | PCA | medium_10Kx100 | 4.1 ms | 14.1 ms | 0.29× | 439.4 µs | 1.9 ms | 0.23× |
>
> — [github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e27623…](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/BENCHMARKS.md)

> | HistGradientBoostingRegressor | medium_10Kx100 | 272.2 ms | 980.6 ms | 0.28× | 1.4 ms | 12.8 ms | 0.11× |
>
> — [github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e27623…](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/BENCHMARKS.md)

> | StandardScaler | medium_10Kx100 | 2.9 ms | 1.9 ms | 1.53× | 1.4 ms | 3.4 ms | 0.43× |
>
> — [github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e27623…](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/BENCHMARKS.md)

> | QuantileRegressor | medium_10Kx100 | 1.44 s | 12.4 ms | **116.0×** |
>
> — [github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e27623…](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/BENCHMARKS.md)

> | HuberRegressor | tiny_50x5 | 4.6 ms | 4.9 µs | **949.4×** | 17.5 µs | 719 ns | **24.4×** |
>
> — [github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e27623…](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/BENCHMARKS.md)

> | BaggingClassifier | tiny_50x5 | 11.4 ms | 482.7 µs | **23.5×** | 10.7 ms | 2.3 µs | **4653.7×** |
>
> — [github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e27623…](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/BENCHMARKS.md)

> | KNeighborsRegressor | medium_10Kx100 | 686.5 µs | 12.7 ms | 0.05× | 17.5 ms | 46.2 ms | 0.38× |
>
> — [github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e27623…](https://github.com/dollspace-gay/ferrolearn/blob/ad5058eb94c60f39ed76e276230a07c421b74742/BENCHMARKS.md)

</details>

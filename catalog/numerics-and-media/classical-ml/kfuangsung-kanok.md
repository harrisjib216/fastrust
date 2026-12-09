# kanok (retrieval and classic ML algorithms in Rust, with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, rayon; CUDA kernels in Rust for kanok-gpu)` · `MIT OR Apache-2.0` · 🟢 active

> scikit-learn-compatible classic ML and retrieval written from scratch in Rust; often 1.4-5x faster, but several headline wins compare 16 threads with single-threaded scikit-learn code.

| | |
|---|---|
| **Beats** | scikit-learn 1.9 (NumPy 2.5 with OpenBLAS), xgboost 3.4.1 hist, rank_bm25/bm25s, hnswlib, umap-learn 0.6, openTSNE 1.0.4, and cuML 26.10 on the GPU |
| **Claimed result** | 16 threads: GradientBoostingClassifier 5,461.2 ms vs 943.9 ms (5.8x; HistGradientBoosting 240.8 ms, 0.3x); RandomForestClassifier 343.6 ms vs 169.6 ms (2.0x vs n_jobs=-1, 17.9x vs n_jobs=1); BM25 top-10 25.4 ms vs 1.8 ms (14.0x vs bm25s); SVC rbf 20,000 rows 1,479 ms vs 825 ms (1.8x; 0.6x on 1 thread); xgboost 750,000 x 20 fit 1,247 ms vs 678 ms (1.8x; 5,251 ms vs 3,843 ms on 1 thread, 1.4x); GP fit 2,000 rows 14x (4.3x on 1 thread); HNSW build 0.7x vs hnswlib |
| **Workload** | Fitting and predicting classic ML models (linear, trees, boosting, SVM, GP, k-means, PCA, t-SNE, UMAP) and BM25/cosine/HNSW retrieval on synthetic data, digits and MNIST |
| **Metric** | best of 7 runs (3 for builds and fits), or minimum of 3-5 alternating runs, wall time |
| **Hardware** | Intel i5-13400F (10 cores, 16 threads); NVIDIA RTX 3060 12 GB for GPU rows |
| **OS** | Linux |
| **Toolchain** | Rust 1.88+ MSRV; NumPy 2.5 (OpenBLAS), scikit-learn 1.9, xgboost 3.4.1, umap-learn 0.6, openTSNE 1.0.4, cuML 26.10 |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython wheels; kanok-gpu needs an NVIDIA GPU |
| **Install** | pip install kanok |
| **Links** | [repository](https://github.com/kfuangsung/kanok) · [documentation](https://pypi.org/project/kanok/) · [benchmark](https://github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e576995bad0/README.md#benchmarks) |

## Verdict

The README's tables are unusually complete and include its losses, but several headline wins are 16 threads against single-threaded code. GradientBoostingClassifier's 5.8x is against scikit-learn's single-threaded GradientBoosting, while HistGradientBoosting beats kanok (240.8 ms vs 960.4 ms, 0.3x); SVC's 1.8x on 16 threads becomes 0.6x on one thread against libsvm; the RandomForest 13.8-17.9x rows pit 16 threads against n_jobs=1 (2.0x against n_jobs=-1, which the glance table uses). Like-for-like thread counts still show real wins: xgboost 1.4-2.3x on one thread each, GP fitting 4.3-13x and t-SNE 1.9-3.5x on one thread. It loses to hnswlib (0.7x), umap-learn on full MNIST (0.5-0.6x), PCA covariance_eigh (0.7x), pynndescent (0.1x) and cuML on most GPU rows.

**Why tier A:** First-party, with public Python and cargo benchmark scripts, the CPU, library versions, run counts and quality checks (accuracy, R², inertia, recall) beside each time; no raw results file is committed and the benchmark date is not stated.

## Use it when

- You train scikit-learn GradientBoosting, RandomForest, GP or t-SNE models on a many-core machine and want the same API
- You need BM25 retrieval much faster than rank_bm25 or bm25s

## Skip it when

- HistGradientBoostingClassifier fits your problem: it was 4x faster than kanok's GradientBoosting
- You need fast approximate neighbors or UMAP at scale: hnswlib, pynndescent and umap-learn were faster
- You run single-threaded (SVM fit is 0.6-0.7x of libsvm on one thread)

## How it is fast

rayon parallelism across trees, splits, rows and queries where scikit-learn's implementation is single-threaded; tighter kernels for GP likelihood/gradients and t-SNE; float32 binned trees like xgboost hist.

## What it costs

- Features cast to float32 for trees and NaN rejected
- Unseeded UMAP/t-SNE runs are not reproducible

## Problems with the evidence

- Glance-table speedups are on 16 threads; several baselines (libsvm, GradientBoosting, decision trees) are single-threaded
- Numbers move about ±20% between runs, per the README
- GPU k-means 8.1x headline uses given centers; with k-means++ it is 4.6x

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Intel i5-13400F (10 cores, 16 threads), Linux, NumPy 2.5 (OpenBLAS), scikit-learn 1.9. Best of 7 runs (3 for builds and fits); numbers move by about ±20% between runs.
>
> — [github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e5769…](https://github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e576995bad0/README.md)

> | GradientBoostingClassifier(100) fit, 20,000 x 20 (accuracy 0.930 vs 0.930) | scikit-learn: 5,461.2 ms | 943.9 ms | 🟢 5.8x | | GradientBoostingClassifier(100) fit, 20,000 x 20 (accuracy 0.930 vs 0.959) | HistGradientBoosting (different algorithm): 240.8 ms | 960.4 ms | 🔴 0.3x |
>
> — [github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e5769…](https://github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e576995bad0/README.md)

> | RandomForestClassifier(100) fit, 20,000 x 20 (accuracy 0.957 vs 0.960) | scikit-learn n_jobs=-1: 343.6 ms | 169.6 ms | 🟢 2.0x | | RandomForestClassifier(100) fit, 20,000 x 20 (accuracy 0.957 vs 0.960) | scikit-learn n_jobs=1: 2,985.2 ms | 166.9 ms | 🟢 17.9x |
>
> — [github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e5769…](https://github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e576995bad0/README.md)

> | BM25, 50,000 docs: top-10 for 100 queries | bm25s: 25.4 ms | 1.8 ms | 🟢 14.0x |
>
> — [github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e5769…](https://github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e576995bad0/README.md)

> | SVC rbf fit, 20,000 rows | 1,479 ms | 🟢 825 ms (1.8x) | 🔴 2,334 ms (0.6x) |
>
> — [github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e5769…](https://github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e576995bad0/README.md)

> | Regression fit, 750,000 x 20 (0.9539 vs 0.9535) | 1,247 ms | 🟢 678 ms (1.8x) | 5,251 ms | 🟢 3,843 ms (1.4x) |
>
> — [github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e5769…](https://github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e576995bad0/README.md)

> | Fit, 2,000 rows (same log likelihood) | 28.3 s | 🟢 2.0 s (14x) | 37.0 s | 🟢 8.6 s (4.3x) |
>
> — [github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e5769…](https://github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e576995bad0/README.md)

> | HNSW build, 50,000 x 128 (1 thread) | hnswlib: 6,073.8 ms | 9,107.2 ms | 🔴 0.7x |
>
> — [github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e5769…](https://github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e576995bad0/README.md)

> | UMAP, MNIST, 70,000 x 784 | umap-learn | 5.1 s | 🔴 8.6 s (0.6x) | 27.1 s | 🔴 52.5 s (0.5x) |
>
> — [github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e5769…](https://github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e576995bad0/README.md)

> | 200,000 x 128, k=1,000, given centers | 2,517 (2,525) | 312 (316), inertia 1.0000 | 229 (230), inertia 1.0000 | 🟢 8.1x | | 200,000 x 128, k=1,000, k-means++ | 11,958 (11,997) | 2,572 (2,589), inertia 1.0000 | 1,955 (1,956), inertia 1.0179 | 🟢 4.6x |
>
> — [github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e5769…](https://github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e576995bad0/README.md)

> **Support vector machines** on 20 features. libsvm is single-threaded, so kanok's times are given for 16 threads and for one.
>
> — [github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e5769…](https://github.com/kfuangsung/kanok/blob/f99f462941989aae1674df2baeff6e576995bad0/README.md)

</details>

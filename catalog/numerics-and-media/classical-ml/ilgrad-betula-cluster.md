# betula-cluster (BETULA CF-tree clustering in Rust for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3 bindings, rayon)` · `MIT` · 🟢 active

> BIRCH-family clustering in Rust for Python: about 10x faster than scikit-learn KMeans and 33x faster than its Birch at a million points, at matching quality on most published datasets.

| | |
|---|---|
| **Beats** | scikit-learn 1.9.1 KMeans, MiniBatchKMeans, GaussianMixture and Birch |
| **Claimed result** | 1 M points: betula-kmeans 0.212 s vs sklearn-kmeans 2.09 s (9.9×), sklearn-minibatch 2.62 s (12.4×), sklearn-gmm 3.39 s (16.0×), sklearn-birch 7.00 s (33×). Streams 10 M in ~55 MB vs ~5.0 GB for in-core KMeans (91× less). Losses: scikit-learn 2.9× faster on raw 20-newsgroups TF-IDF (0.56 s vs 1.62 s). |
| **Workload** | Fit time on 1 million 2-D synthetic Gaussian blobs at max_leaves 2000, plus quality (ARI) on synthetic and real datasets (digits, MNIST, covtype, 20-newsgroups) |
| **Metric** | Fit time (s), peak RSS, adjusted Rand index |
| **Hardware** | AMD Ryzen 7 5800HS (8 cores / 16 threads), 38 GiB RAM |
| **OS** | Fedora Linux 44, kernel 7.2.13 |
| **Toolchain** | rustc 1.99.1, maturin --release with LTO and codegen-units=1, portable wheel; Python 3.14.8, NumPy 2.5.2, scikit-learn 1.9.1; OMP_NUM_THREADS=8, rayon default |
| **Measured** | 2026-10-29 |
| **Last commit** | 2026-12-05 |
| **Platforms** | CPython 3.11-3.15 wheels including free-threaded builds; Rust crate |
| **Install** | pip install betula-cluster |
| **Links** | [repository](https://github.com/ilgrad/betula-cluster) · [documentation](https://pypi.org/project/betula-cluster/) · [benchmark](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/bench/RESULTS.md) |

## Verdict

On the published setup betula fits a million points in 0.212 s against 2.09 s for scikit-learn KMeans, 3.39 s for GaussianMixture and 7.00 s for Birch, with both libraries given all eight cores and clustering quality tied on blobs and digits. The speed comes from summarizing the data into at most a few thousand CF-tree leaves before clustering, and the README states where it loses: scikit-learn is 2.9x faster on sparse TF-IDF and sklearn Birch scores better on covtype.

**Why tier A:** Benchmark harness in the repository with CPU, OS, Python and scikit-learn versions, rustc version, build flags and thread settings recorded, and three seeds per quality cell; first-party.

## Use it when

- Clustering millions of dense, low-to-moderate-dimensional rows from Python, or streaming data larger than memory
- Hierarchical (Ward) or GMM clustering at sizes scikit-learn's O(N^2) or in-core methods can't reach

## Skip it when

- Sparse high-dimensional text features (scikit-learn was faster on TF-IDF)
- Data where uneven cell mass hurts the leaf summary (sklearn Birch won on covtype)
- You need exact per-point k-means on small data

## How it is fast

One streaming pass builds a BETULA clustering-feature tree that summarizes the points into a bounded number of numerically stable leaves; k-means, GMM, Ward, spectral or HDBSCAN then run on the leaves rather than on all N points, so cost after the O(N) build is set by max_leaves and memory stays flat.

## What it costs

- Results depend on max_leaves
- Binary wheel dependency

## Problems with the evidence

- Speed rows use 2-D synthetic blobs; quality is reported separately with a larger leaf budget
- The approximation is the source of the speed: leaf resolution trades accuracy for time
- First-party benchmark, though it publishes its losses

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> | **betula-kmeans** | **0.212 s** | 1× |
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/bench/RESULTS.md)

> | sklearn-kmeans | 2.09 s | 9.9× |
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/bench/RESULTS.md)

> | sklearn-minibatch | 2.62 s | 12.4× |
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/bench/RESULTS.md)

> | sklearn-gmm | 3.39 s | 16.0× |
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/bench/RESULTS.md)

> | sklearn-birch | 7.00 s | **33×** |
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/bench/RESULTS.md)

> | CPU | AMD Ryzen 7 5800HS (8 cores / 16 threads) |
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/bench/RESULTS.md)

> | OS / kernel | Fedora Linux 44, kernel 7.2.13 |
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/bench/RESULTS.md)

> | Python / NumPy / SciPy / scikit-learn | 3.14.8 / 2.5.2 / 1.18.1 / 1.9.1 |
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/bench/RESULTS.md)

> | Rust | rustc 1.99.1 |
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/bench/RESULTS.md)

> > **Re-measured 2026-10-29 against the current tree, on a machine read as idle.**
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/README.md)

> streams **10 M in a flat ~55 MB** where an in-core KMeans   needs **~5.0 GB** (**91× less**, and the gap grows without bound)
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/README.md)

> On sparse   20-newsgroups scikit-learn is **2.9× faster** on raw TF-IDF   (0.56 s vs 1.62 s)
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/README.md)

> But `sklearn-birch` beats **every**   betula head on `covtype` (0.131 vs 0.091).
>
> — [github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfc…](https://github.com/ilgrad/betula-cluster/blob/a2862d13456986bf8603e9f94cbfcb6faf5b713f/README.md)

</details>

# rusket (Rust market-basket analysis and recommender library for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> Rust FP-Growth, Eclat and ALS/BPR recommenders for Python; real gains over LibRecommender, but the 140x-vs-PySpark and 105x-vs-implicit headlines rest on toy or unreproducible setups.

| | |
|---|---|
| **Beats** | PySpark MLlib (FPGrowth, ALS) in local mode; implicit ALS (version not stated); LibRecommender; mlxtend for FP-Growth |
| **Claimed result** | vs PySpark local[*]: FPGrowth 0.027 s vs 3.89 s (139.8×), ALS 6.5 s vs 71.1 s (10.9×); vs implicit ALS (private data, 36-core EPYC): 5.4 s vs 556.3 s (~105×), 33.9 s vs 5479.8 s at 100 iterations (~162×); vs LibRecommender on MovieLens 100k: ALS 427 ms vs 1,324 ms (3.1×), BPR 33 ms vs 681 ms (20.4×), ItemKNN 55 ms vs 287 ms (5.2×) |
| **Workload** | Frequent-itemset mining on synthetic baskets; ALS/BPR/ItemKNN model fitting on MovieLens 100k, a synthetic 1M-interaction matrix and a private 3.8M-interaction dataset |
| **Metric** | wall time (single run for PySpark/implicit; pytest-benchmark mean of 5 rounds for LibRecommender) |
| **Hardware** | Apple Silicon MacBook Air (8 GB) for PySpark/mlxtend; 36-core AMD EPYC 74F3 Databricks node for implicit |
| **OS** | macOS (PySpark/mlxtend); Databricks Linux (implicit) |
| **Last commit** | 2026-09-12 |
| **Platforms** | CPython wheels; pandas, Polars and PySpark DataFrame inputs |
| **Install** | pip install rusket |
| **Links** | [repository](https://github.com/bmsuisse/rusket) · [documentation](https://pypi.org/project/rusket/) · [benchmark](https://github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18ed2166/docs/benchmarks.md) |

## Verdict

The headline '11x / 140x faster than PySpark' comes from a laptop run of Spark in local[*] mode on toy inputs (50k transactions at 5% min support, which rusket mines in 0.027 s), so the 140x mostly measures Spark job overhead; the ALS row compares rusket's implicit-feedback ALS with Spark's default explicit ALS. The ~105x/162x gains over implicit come from unpublished production data with no harness, and the repository's own implicit benchmark sets no BLAS thread limits, a common cause of very slow implicit runs on many-core machines. The LibRecommender figures (3.1x ALS, 20.4x BPR on MovieLens 100k, pytest-benchmark) are the reproducible ones.

**Why tier C:** First-party; benchmark scripts are public for PySpark, mlxtend and LibRecommender, but the PySpark and mlxtend runs are single-run timings on a MacBook Air and the implicit comparison is on private data with no script for that configuration.

## Use it when

- Single-machine market-basket mining or implicit-feedback ALS from pandas/Polars where Spark's cluster overhead is not needed
- Replacing mlxtend's pure-Python FP-Growth

## Skip it when

- Data no longer fits on one machine: PySpark scales out, rusket does not
- You need a measured, reproducible gain over a correctly configured implicit (OPENBLAS_NUM_THREADS=1, num_threads set)

## How it is fast

Itemset mining and matrix-factorisation solvers run in Rust with Rayon threads over CSR matrices, with no JVM or per-task scheduling cost and no Python loop in the inner solver.

## What it costs

- Single-machine only
- Large API surface written with substantial AI assistance, per the README

## Problems with the evidence

- PySpark timings use local[*] on a laptop with 50k transactions; Spark's job start-up dominates
- Spark ALS in the script uses the explicit-feedback default while rusket's ALS is implicit-feedback with CG, so the 10.9x row is not like for like
- The implicit comparison data and harness are not public; the repository's bench_als.py sets no BLAS thread limit for implicit
- PySpark and mlxtend figures are single-run wall-clock timings

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> ALS is **11×**, and FP-Growth is **140×** faster than PySpark.
>
> — [github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18e…](https://github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18ed2166/README.md)

> > **Benchmark environment:** Apple Silicon M-Series, `local[*]` Spark master, 1 million ALS interactions (20k Users × 10k Items), 50k FPGrowth transactions.
>
> — [github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18e…](https://github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18ed2166/docs/benchmarks.md)

> | **FPGrowth** (50k txns) | **0.027 s** | 3.89 s | **139.8×** | | **ALS** (1M interactions) | **6.5 s** | 71.1 s | **10.9×** |
>
> — [github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18e…](https://github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18ed2166/docs/benchmarks.md)

> benchmark_fpgrowth(spark, n_transactions=50_000, n_items=500, min_support=0.05)
>
> — [github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18e…](https://github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18ed2166/benchmarks/benchmark_pyspark.py)

> | `implicit` ALS (factors=256, 15 iterations) | 556.3 s | 0.1299 | 0.0720 | | **rusket ALS**, same config | **5.4 s** | 0.1301 | 0.0721 |
>
> — [github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18e…](https://github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18ed2166/README.md)

> rusket ALS at the same settings is **~105×** faster than `implicit` on this dataset/hardware, with equal or better ranking quality. At `factors=256, iterations=100` (a real production config), rusket took **33.9 s** where `implicit` took **5479.8 s** (**~162×**, same hardware/dataset)
>
> — [github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18e…](https://github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18ed2166/README.md)

> > **Measured on real production data** (38,467 users × 46,560 items, 3,831,114 interactions) on a **36-core AMD EPYC 74F3 Databricks single-node cluster**.
>
> — [github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18e…](https://github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18ed2166/README.md)

> | **ALS (Cholesky)** (64 factors, 15 epochs) | **427 ms** | 1,324 ms | **3.1×** |
>
> — [github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18e…](https://github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18ed2166/README.md)

> | **BPR** (64 factors, 10 epochs) | **33 ms** | 681 ms | **20.4×** | | **ItemKNN** (k=100) | **55 ms** | 287 ms | **5.2×** |
>
> — [github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18e…](https://github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18ed2166/README.md)

> > **Measured with `pytest-benchmark`** (5 rounds, warmed up, GC disabled). MovieLens 100k dataset (943 users, 1,682 items, 100k ratings).
>
> — [github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18e…](https://github.com/bmsuisse/rusket/blob/974d6b8c0acd77d03ccf891b0dd67fed18ed2166/README.md)

</details>

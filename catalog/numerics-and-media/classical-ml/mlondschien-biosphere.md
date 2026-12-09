# biosphere (random forests, against scikit-learn)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (with Python bindings)` · `BSD-3-Clause` · 🟢 active

> Random forests that presort features once: faster than scikit-learn at every size, from 7x on tiny data to 1.17x at 2M rows.

| | |
|---|---|
| **Beats** | scikit-learn RandomForestRegressor with the same trees, depth, max_features and OOB scoring |
| **Claimed result** | Fit 400 trees with OOB on NYC taxi data, M1 Pro, n_jobs=4: 1000 rows 0.04s vs 0.28s; 128000 rows 6.48s vs 10.49s; 2048000 rows 231.82s vs 271.03s |
| **Workload** | Random forest regression (400 trees, max depth 8, 12 features: 5 numeric and 7 one-hot) on 1K to 2M rows of NYC taxi trips, including the out-of-bag score |
| **Metric** | minimum wall time of 10 runs |
| **Hardware** | Apple M1 Pro, n_jobs=4 |
| **Last commit** | 2026-04-10 |
| **Platforms** | Rust crate; Python wheels via PyPI (biosphere) |
| **Install** | cargo add biosphere, or pip install biosphere |
| **Links** | [repository](https://github.com/mlondschien/biosphere) · [documentation](https://docs.rs/biosphere) · [benchmark](https://github.com/mlondschien/biosphere/blob/76cffe36b9b9781bbd37822118e5f2a5c214794b/README.md) |

## Verdict

biosphere fits faster than scikit-learn at every size in the README table, but the margin shrinks as data grows: 7x at 1,000 rows (0.04 vs 0.28 s, mostly fixed overhead), 1.6x at 128,000 rows (6.48 vs 10.49 s) and 1.17x at 2,048,000 rows (231.82 vs 271.03 s; ratios derived from page data). The settings match (400 trees, max_depth 8, mtry 12, OOB, 4 jobs); the scikit-learn version isn't stated.

**Why tier C:** First-party; the benchmark script and raw results.csv are in the repo and the machine is named, but the scikit-learn and Rust versions are not stated.

## Use it when

- You fit many small-to-medium random forests (e.g. inside a simulation or cross-validation loop) where scikit-learn's overhead dominates

## Skip it when

- Large datasets where a 15-20% gain doesn't justify leaving scikit-learn's feature set
- Classification: the README benchmark covers regression only

## How it is fast

Sorts each feature once up front and reuses the order in every tree, giving O(n d log n + n_estimators d n max_depth) instead of re-sorting per split.

## What it costs

- Far fewer options than scikit-learn's forests

## Problems with the evidence

- scikit-learn version not stated
- One dataset, one depth setting

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | model        | 1000   | 2000   | 4000   | 8000   | 16000   | 32000   | 64000   | 128000   | 256000   | 512000   | 1024000   | 2048000   |
>
> — [github.com/mlondschien/biosphere/blob/76cffe36b9b9781bbd37822118e5f…](https://github.com/mlondschien/biosphere/blob/76cffe36b9b9781bbd37822118e5f2a5c214794b/README.md)

> | biosphere    | 0.04s  | 0.08s  | 0.15s  | 0.32s  | 0.65s   | 1.40s   | 2.97s   | 6.48s    | 15.53s   | 37.91s   | 96.69s    | 231.82s   | | scikit-learn | 0.28s  | 0.34s  | 0.46s  | 0.69s  | 1.23s   | 2.47s   | 4.99s   | 10.49s   | 22.11s   | 51.04s   | 118.95s   | 271.03s   |
>
> — [github.com/mlondschien/biosphere/blob/76cffe36b9b9781bbd37822118e5f…](https://github.com/mlondschien/biosphere/blob/76cffe36b9b9781bbd37822118e5f2a5c214794b/README.md)

> Ran on an M1 Pro with `n_jobs=4`. Wall-time to fit a Random Forest including OOB score with 400 trees to
>
> — [github.com/mlondschien/biosphere/blob/76cffe36b9b9781bbd37822118e5f…](https://github.com/mlondschien/biosphere/blob/76cffe36b9b9781bbd37822118e5f2a5c214794b/README.md)

> self.model = RandomForestRegressor(             n_estimators=n_estimators,             max_depth=8,             max_features=max_features,             n_jobs=self.n_jobs,             oob_score=True,         )
>
> — [github.com/mlondschien/biosphere/blob/76cffe36b9b9781bbd37822118e5f…](https://github.com/mlondschien/biosphere/blob/76cffe36b9b9781bbd37822118e5f2a5c214794b/biosphere-py/benchmarks/benchmark_forest.py)

</details>

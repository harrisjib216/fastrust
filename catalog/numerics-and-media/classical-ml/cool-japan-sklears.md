# sklears (scikit-learn-compatible machine learning in Rust, against scikit-learn)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (SciRS2/OxiBLAS) with Python bindings (sklears-python)` · `Apache-2.0` · 🟢 active

> Rust scikit-learn clone whose 4-52x speedup table has no harness and is contradicted by its own README, which says parity with scikit-learn is still ongoing.

| | |
|---|---|
| **Beats** | scikit-learn (Python), whose API sklears mirrors |
| **Claimed result** | README table (Apple M1 Pro): Linear Regression 1M × 100 2.3s vs 0.52s (4.4x); K-Means 100K × 50 5.1s vs 0.48s (10.6x); Random Forest 50K × 20 12.8s vs 0.71s (18.0x); PCA 10K × 1000 1.9s vs 0.31s (6.1x); StandardScaler 1M × 100 0.84s vs 0.016s (52.5x). Same README: SVM 50-100 samples 2-40x slower |
| **Workload** | Linear regression, k-means, random forest, PCA and StandardScaler on synthetic dense matrices |
| **Metric** | wall time (single figures, method not stated) |
| **Hardware** | Apple M1 Pro, 32 GB RAM (as stated) |
| **OS** | macOS |
| **Last commit** | 2026-07-14 |
| **Platforms** | Rust crates; Python package sklears (release candidate on PyPI) |
| **Install** | cargo add sklears |
| **Links** | [repository](https://github.com/cool-japan/sklears) · [documentation](https://docs.rs/sklears) · [benchmark](https://github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daac74162f2/README.md) |

## Verdict

The README's 4.4-52.5x table has no harness behind it: the repository's 'scikit_learn_comparison' bench is a placeholder that times black_box(0) ('full comparison benchmarks to be implemented'), and no script reproduces the table. The same README says performance is still being optimised, that 'scikit-learn performance parity' is ongoing in 0.2.0, and that SVM is 2-40x slower than scikit-learn at 50-100 samples. The StandardScaler row (1M x 100 doubles, 800 MB, in 0.016 s) would need over 100 GB/s of memory traffic on an M1 Pro (derived from page data).

**Why tier D:** First-party table with no reproducing code, versions or raw data, contradicted by the project's own status section.

## Skip it when

- You are choosing it for speed over scikit-learn: no reproducible comparison exists and the project reports slower SVMs

## How it is fast

Algorithms are reimplemented in pure Rust over ndarray and the SciRS2/OxiBLAS stack; the project's own status section says they are not yet at scikit-learn's speed.

## What it costs

- Pure Rust with no Python runtime, which is its stated main advantage

## Problems with the evidence

- No code reproduces the README speedup table; the comparison bench is a placeholder
- The README's performance-status section contradicts the table
- StandardScaler figure implies implausible memory bandwidth

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | Linear Regression | 1M × 100 | 2.3s | 0.52s | **4.4x** | | K-Means (10 clusters) | 100K × 50 | 5.1s | 0.48s | **10.6x** | | Random Forest (100 trees) | 50K × 20 | 12.8s | 0.71s | **18.0x** | | PCA (50 components) | 10K × 1000 | 1.9s | 0.31s | **6.1x** | | StandardScaler | 1M × 100 | 0.84s | 0.016s | **52.5x** |
>
> — [github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daa…](https://github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daac74162f2/README.md)

> *Benchmarks run on Apple M1 Pro with 32GB RAM*
>
> — [github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daa…](https://github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daac74162f2/README.md)

> | Performance | 🔄 Optimization In Progress | Correct results validated, performance optimization ongoing (see benchmarks) |
>
> — [github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daa…](https://github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daac74162f2/README.md)

> - 50-100 samples: 2-40x slower
>
> — [github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daa…](https://github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daac74162f2/README.md)

> scikit-learn performance parity still ongoing
>
> — [github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daa…](https://github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daac74162f2/README.md)

> let mut group = c.benchmark_group("linear_regression_scikit_learn");
>
> — [github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daa…](https://github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daac74162f2/crates/sklears-linear/benches/scikit_learn_comparison.rs)

> // Placeholder: full comparison benchmarks to be implemented
>
> — [github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daa…](https://github.com/cool-japan/sklears/blob/42f39e2803f4feeeab9239a649b02daac74162f2/crates/sklears-linear/benches/scikit_learn_comparison.rs)

</details>

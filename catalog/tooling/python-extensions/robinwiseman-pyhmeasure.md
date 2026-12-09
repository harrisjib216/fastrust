# pyhmeasure (Python bindings for the Rust hmeasure crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> H-measure (a coherent alternative to AUC) for Python from a Rust crate; same results as hmeasure on PyPI to 1e-12, 3.3x-3.7x faster from 3,600 to 3.6 million scores.

| | |
|---|---|
| **Beats** | hmeasure 0.1.6 from PyPI, a Python translation of the R hmeasure package built on NumPy, SciPy and scikit-learn |
| **Claimed result** | Median times, Beta(2, 2) cost distribution, hmeasure on PyPI vs pyhmeasure: 3,600 scores 5.04 ms vs 1.38 ms (3.7x); 36,000 39.8 ms vs 11.8 ms (3.4x); 360,000 457 ms vs 140 ms (3.3x); 3,600,000 5.30 s vs 1.43 s (3.7x) |
| **Workload** | H-measure of a binary classifier's scores (five class-0 observations for every four class-1, no ties) from a NumPy label array and a NumPy score array, 3,600 to 3,600,000 scores |
| **Metric** | median time per call (pytest-benchmark) |
| **Hardware** | Intel Core i9-9880H (2.3 GHz) |
| **OS** | macOS 26.6 |
| **Toolchain** | Python 3.13, NumPy 2.5, SciPy 1.18, scikit-learn 1.9; pyhmeasure 0.1.0 from conda-forge |
| **Measured** | 2026-11-21 |
| **Last commit** | 2026-11-21 |
| **Platforms** | conda-forge builds for Linux x86-64 and ARM64, macOS Intel and Apple Silicon and Windows x86-64, Python 3.11-3.14 |
| **Install** | conda install -c conda-forge pyhmeasure |
| **Links** | [repository](https://github.com/robinwiseman/pyhmeasure) · [documentation](https://crates.io/crates/hmeasure) · [benchmark](https://github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170612351d1c88f5/benchmarks/pypi_hmeasure/README.md) |

## Verdict

The repository's pytest-benchmark comparison shows pyhmeasure 3.3x-3.7x faster than hmeasure on PyPI from 3,600 to 3,600,000 scores (5.30 s vs 1.43 s at the largest size), with both returning the same H-measure to within 1e-12 once their cost distributions are matched. The gap comes mostly from the PyPI package's ROC convex hull, built with a Python-level zip and SciPy's general 2-D Qhull.

**Why tier A:** First-party, but the benchmark is committed with a conda environment that pins hmeasure==0.1.6, the agreement checks run alongside the timings, and the CPU, OS and Python, NumPy, SciPy and scikit-learn versions are stated.

## Use it when

- You evaluate many classifiers or bootstrap resamples with the H-measure
- You want H-measure without NumPy, SciPy and scikit-learn as dependencies, or your scores are logits outside [0, 1]

## Skip it when

- One-off evaluations on small score sets, where the difference is a few milliseconds

## How it is fast

It builds the ROC convex hull in one pass over already-sorted ROC points and integrates the Beta cost distribution in closed form in Rust, where the PyPI package assembles points with list(zip(...)), runs SciPy's general-purpose Qhull and calls scikit-learn's roc_curve.

## What it costs

- Compiled package: needs a pre-built conda package or a Rust toolchain to build; the Python wrapper currently exposes only the H-measure value

## Problems with the evidence

- Single author-run comparison on one laptop
- The default cost distributions differ: matching the PyPI package's severity-ratio default requires Beta(2, 1 + n0/n1) in pyhmeasure
- pyhmeasure's times include splitting scores by label; with pre-split lists it is faster still

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | 3,600     |          5.04 ms |    1.38 ms |                    3.7x | | 36,000    |          39.8 ms |    11.8 ms |                    3.4x | | 360,000   |           457 ms |     140 ms |                    3.3x | | 3,600,000 |           5.30 s |     1.43 s |                    3.7x |
>
> — [github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170…](https://github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170612351d1c88f5/benchmarks/pypi_hmeasure/README.md)

> Measured on an Intel Core i9-9880H (2.3 GHz) under macOS 26.6, with Python 3.13, NumPy 2.5, SciPy 1.18 and scikit-learn 1.9.
>
> — [github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170…](https://github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170612351d1c88f5/benchmarks/pypi_hmeasure/README.md)

> The two packages agree to within 1e-12 on every case the tests check
>
> — [github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170…](https://github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170612351d1c88f5/benchmarks/pypi_hmeasure/README.md)

> Median times, with a Beta(2, 2) cost distribution.
>
> — [github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170…](https://github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170612351d1c88f5/benchmarks/pypi_hmeasure/README.md)

> about 80% is in building the convex hull of the ROC curve, which assembles the ROC points with a Python-level `list(zip(...))` and then runs SciPy's general-purpose two-dimensional convex hull (Qhull).
>
> — [github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170…](https://github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170612351d1c88f5/benchmarks/pypi_hmeasure/README.md)

> pyhmeasure takes the scores of each class separately, so its times include splitting the scores by label.
>
> — [github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170…](https://github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170612351d1c88f5/benchmarks/pypi_hmeasure/README.md)

> - hmeasure==0.1.6
>
> — [github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170…](https://github.com/robinwiseman/pyhmeasure/blob/693da5b1c295c39c36f8a1e3170612351d1c88f5/benchmarks/pypi_hmeasure/environment.yml)

</details>

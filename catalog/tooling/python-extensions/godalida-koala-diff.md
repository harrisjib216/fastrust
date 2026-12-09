# Koala Diff (dataset comparison for Python, against Polars and pandas)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3, Polars 0.53 lazy API) with a Python API` · `MIT` · 🟡 stale

> Polars-based data-diff tool for Python claiming 3x Polars and 30x pandas, backed only by a chart image; under the hood it is a Polars streaming join.

| | |
|---|---|
| **Beats** | Diffing two tables with Polars or pandas joins in Python (and Spark) |
| **Claimed result** | MacBook Pro M3 Max, 100M rows: Time 1x (Koala) vs 3x (Polars) vs 30x+ (Pandas); RAM 0.4GB (Koala Diff) vs 12GB+ (Polars) |
| **Workload** | Comparing two tables of 10M and 100M rows by key to find changed, added and removed records |
| **Metric** | wall time and memory (chart) |
| **Hardware** | MacBook Pro, Apple M3 Max |
| **OS** | macOS |
| **Last commit** | 2026-02-26 |
| **Platforms** | CPython 3.10+ wheels from PyPI |
| **Install** | pip install koala-diff |
| **Links** | [repository](https://github.com/godalida/koala-diff) · [documentation](https://pypi.org/project/koala-diff/) · [benchmark](https://github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09bb9e40106e/README.md) |

## Verdict

The only evidence is a chart image (MacBook Pro M3 Max) showing 2.5 s against 5.2 s for Polars and 120 s for pandas at 10M rows, and 18 s against 55 s for Polars at 100M rows, so about 2-3x over Polars. There is no benchmark script, dataset description or baseline code, the Spark bar is labelled only 'Cluster', and the README's text ratios ('3x', '30x+', '12GB+') are rounded summaries of that picture. The library is a Polars lazy join run with the streaming engine from Rust, so the gap to Python Polars most likely reflects how the baseline was written (eager versus lazy/streaming) rather than Rust.

**Why tier D:** First-party chart-only result with the machine named; no harness, data or versions published.

## Use it when

- Regression-testing large table outputs on one machine, after checking its speed on your own data

## Skip it when

- You need a reproducible performance claim before adopting it
- Small tables, where a Polars join is simple and fast enough

## How it is fast

It is itself Polars: from Rust it lazily scans both files and runs the key join and mismatch statistics with Polars' new streaming engine, so memory stays bounded; the README's XXHash64 claim does not appear in the code, which has no xxhash dependency.

## Problems with the evidence

- Chart-only evidence with no benchmark code
- Spark measured on an unspecified cluster

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> > **"Process 100M rows on a laptop in seconds, not minutes."**
>
> — [github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09b…](https://github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09bb9e40106e/README.md)

> *   **Time:** 🟦🟦 **1x** (Koala) vs 🟦🟦🟦🟦🟦 **3x** (Polars) vs 🟦🟦...🟦 **30x+** (Pandas) *   **RAM:** 🟩 **0.4GB** (Koala Diff) vs 🟩🟩🟩🟩🟩🟩🟩🟩 **12GB+** (Polars)
>
> — [github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09b…](https://github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09bb9e40106e/README.md)

> *> Benchmarks run on MacBook Pro M3 Max.*
>
> — [github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09b…](https://github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09bb9e40106e/README.md)

> *   **Edge:** Native Rust `XXHash64` handles massive joins locally without cluster overhead.
>
> — [github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09b…](https://github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09bb9e40106e/README.md)

> .with_new_streaming(true)
>
> — [github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09b…](https://github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09bb9e40106e/src/lib.rs)

> LazyFrame::scan_parquet(path.into(), Default::default())
>
> — [github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09b…](https://github.com/godalida/koala-diff/blob/0e1db05542467541c954a94f33cd09bb9e40106e/src/lib.rs)

</details>

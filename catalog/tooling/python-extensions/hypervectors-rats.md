# RATS / ratspy (time series data augmentation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (rats-rs crate) with Python bindings (ratspy, PyO3)` · `Apache-2.0` · 🟢 active

> Rust time-series augmentation library with Python bindings; on 143 datasets it cuts tsaug's run time by 74.5% on average and up to 94.8% (2.2 s vs 21 s on the largest).

| | |
|---|---|
| **Beats** | tsaug, the commonly used pure-Python (NumPy) time series augmentation library |
| **Claimed result** | Average speedup of 74.5% over tsaug in running time (at least 45.3%, at most 94.8%); Sleep dataset about 2.2 seconds vs more than 21 seconds; peak memory on Sleep 4.83 GB vs 9.26 GB (47.9% less), 7.3% less on average. Ratios about 1.8x-19x (derived from page data) |
| **Workload** | Apply the same chain of augmenters (jitter, drift, time warping, etc.) to whole UCR/UEA classification datasets (120 to 569,100 series), timing the pipeline and profiling peak memory from Python. |
| **Metric** | time and peak memory |
| **Measured** | 2026-01 |
| **Last commit** | 2026-04-23 |
| **Platforms** | Python wheels; Rust crate |
| **Install** | pip install ratspy (Rust: cargo add rats-rs) |
| **Links** | [repository](https://github.com/HyperVectors/RATS) · [documentation](https://ratspy.readthedocs.io) · [benchmark](https://arxiv.org/html/2601.03159v1) |

## Verdict

The RATS paper runs the same augmentation pipeline in ratspy and tsaug on 143 UCR/UEA datasets. Run time drops by 74.5% on average (about 4x), from at least 45.3% (1.8x) on small datasets to 94.8% (about 19x); on the largest dataset, Sleep, the pipeline takes about 2.2 s against more than 21 s. Peak memory is similar on small datasets, where the Python interpreter dominates, and up to 47.9% lower on Sleep (4.83 GB vs 9.26 GB). Results are given as percentage reductions, which understate the ratios on large data.

**Why tier C:** First-party (the RATS authors); per-dataset results are tabulated and the code is public, but the hardware and software versions are not stated.

## Use it when

- You augment large time series datasets (tens of thousands of series or more) for training
- You want augmenters that tsaug lacks, such as additional time-warping variants

## Skip it when

- Small datasets, where both libraries finish in milliseconds and use the same memory
- You need bit-for-bit identical outputs to tsaug: augmentations are equivalent in kind, not identical

## How it is fast

Augmenters are Rust functions applied over the whole dataset in a pipeline with Rayon parallelism, avoiding tsaug's per-series NumPy calls and temporary allocations; memory grows more slowly with dataset size.

## What it costs

- Early 0.1.0-alpha releases
- Some augmenters are re-implemented in Python inside ratspy

## Problems with the evidence

- First-party benchmark with no hardware or version details
- Speedups are reported as percentage time reductions

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Comprehensive benchmarking of RATSpy versus a commonly used library ( tasug ) on 143 datasets demonstrates that RATSpy achieves an average speedup of 74.5% over tsaug (up to 94.8% on large datasets), with up to 47.9% less peak memory usage.
>
> — [arxiv.org/html/2601.03159v1](https://arxiv.org/html/2601.03159v1)

> For the largest dataset, Sleep , running the full RATSpy pipeline takes about 2.2 2.2 seconds, while the same pipeline in tsaug requires more than 21 seconds to execute. Across all datasets, RATSpy is at least 45.3% ( ECGFiveDays ) faster than tsaug and at most 94.8% ( RightWhaleCalls ) faster.
>
> — [arxiv.org/html/2601.03159v1](https://arxiv.org/html/2601.03159v1)

> On the largest dataset ( Sleep ), the example augmentation pipeline using RATSpy peaked at 4.83 ​ GB 4.83\;\mathrm{GB} , while 9.26 ​ GB 9.26\;\mathrm{GB} were required when using tsaug .
>
> — [arxiv.org/html/2601.03159v1](https://arxiv.org/html/2601.03159v1)

> On average, RATSPpy used approximately 7.3% less memory than tsaug .
>
> — [arxiv.org/html/2601.03159v1](https://arxiv.org/html/2601.03159v1)

> Sleep 569100 178 2222 4825.0 21557 9263.6 89.7 47.9
>
> — [arxiv.org/html/2601.03159v1](https://arxiv.org/html/2601.03159v1)

> The popular python-based time-series library [tsaug](https://tsaug.readthedocs.io/en/stable/index.html) is used as a reference for comparing and benchmarking performance characteristics.
>
> — [github.com/HyperVectors/RATS/blob/f0afebe8afaec58e1b7dff6a58d8ffbfb…](https://github.com/HyperVectors/RATS/blob/f0afebe8afaec58e1b7dff6a58d8ffbfb48062be/README.md)

</details>

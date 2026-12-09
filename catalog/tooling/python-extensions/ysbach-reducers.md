# reducers (NumPy reductions in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (rayon) with PyO3 bindings` · `BSD-3-Clause` · 🟢 active

> Rust reductions for NumPy arrays; real wins on nan-aware axis medians and small calls, but the README's '>100x for nanpercentiles' is not in its own benchmark tables.

| | |
|---|---|
| **Beats** | NumPy 2.4.6 reductions (mean, median, var, percentile and their nan* forms) and Bottleneck 1.6.0 |
| **Claimed result** | 1-D float64, length 30: median 4.54 vs 0.25 us (18.18x vs NumPy, 0.50x vs Bottleneck); length 10^7: median 2.50x, var 1.41x, mean 0.89x, nanpercentile 117531.96 vs 45452.63 us (2.59x); (100, 100, 100) axis=0 nanmedian 28.10 vs 0.47 ms (59.39x vs NumPy, 15.85x vs Bottleneck); README: ">100 times for nanpercentiles" |
| **Workload** | Reductions over contiguous float32/float64 arrays of 30 to 10 million elements and over 3-D stacks along an axis, median of 15 samples |
| **Metric** | Median time per call |
| **Hardware** | Apple M4 Pro (14 rayon threads) |
| **OS** | macOS 26.6 arm64 |
| **Toolchain** | maturin develop --release; Python 3.13.11, NumPy 2.4.6, Bottleneck 1.6.0 |
| **Measured** | 2026-09-08 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Python wheels; kernels usable as a Rust crate |
| **Install** | pip install reducers |
| **Links** | [repository](https://github.com/ysbach/reducers) · [documentation](https://pypi.org/project/reducers/) · [benchmark](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance/array-1d-benchmarks.qmd) |

## Verdict

The README promises reductions 'several times (>100 times for nanpercentiles)' faster than NumPy and Bottleneck, but the project's own recorded tables never show 100x: 1-D nanpercentile is 1.2-4.8x, and the axis page says axis nanpercentile/nanquantile are outside the matrix with no speed claim made. The measured wins are real but come from three sources: Python call overhead at small sizes (median of 30 elements 18x faster than NumPy yet 2x slower than Bottleneck), 14 rayon threads against single-threaded NumPy at large sizes, and NumPy's slow nanmedian along an axis (59x).

**Why tier A:** First-party, but the benchmark scripts, full raw output, commit, machine, thread settings and dependency versions are all published.

## Use it when

- nanmedian / nanvar / nanstd along an axis of image stacks
- Many reductions on short arrays, where call overhead dominates

## Skip it when

- Single-threaded comparisons or code already parallelised at a higher level: the large-array gains are mostly threads
- Plain sum and mean of large arrays, where NumPy is level or faster
- Short-array medians, where Bottleneck is faster

## How it is fast

Thin PyO3 entry points with optional input validation, selection-based medians and percentiles instead of full sorts, fused NaN handling, and rayon parallelism over large inputs and stacks.

## What it costs

- NumPy-like subset only: no out, keepdims, where, dtype or percentile methods other than linear
- Multi-threaded by default

## Problems with the evidence

- README >100x nanpercentile claim not backed by the recorded tables
- Large-input numbers use 14 rayon threads against single-threaded NumPy and Bottleneck
- Local timings on one laptop

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> the most time-consuming reductions like large arrays or deep stacks, `median`, `percentile` or `quantile`, `var` and `std` are frequently several times (>100 times for nanpercentiles) faster than numpy and bottleneck.
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/README.md)

> ### length 30
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance/array-1d-benchmarks.qmd)

> | Machine | Apple M4 Pro, macOS 26.6, arm64 |
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance.qmd)

> | Python / NumPy / Bottleneck | 3.13.11 / 2.4.6 / 1.6.0 |
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance.qmd)

> | Rayon / other thread pools | 14 / 1 |
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance.qmd)

> | `median` | 4.54 | 0.12 | 0.25 | **18.18x** | 0.50x |
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance/array-1d-benchmarks.qmd)

> ### length 10^7
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance/array-1d-benchmarks.qmd)

> | `median` | 70134.54 | 67513.58 | 28021.33 | **2.50x** | **2.41x** |
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance/array-1d-benchmarks.qmd)

> | `mean` | 1198.33 | - | 1353.00 | 0.89x | - |
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance/array-1d-benchmarks.qmd)

> | `var` | 5038.17 | - | 3585.33 | **1.41x** | - |
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance/array-1d-benchmarks.qmd)

> | `nanpercentile` | 117531.96 | - | 45452.63 | **2.59x** | - |
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance/array-1d-benchmarks.qmd)

> | `nanmedian` | 28.10 | 7.50 | 0.47 | **59.39x** | **15.85x** |
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance/axis-benchmarks.qmd)

> ### (100, 100, 100), axis=0
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance/axis-benchmarks.qmd)

> Axis `nanpercentile`/`nanquantile` are outside this matrix; no speed claim is made for them.
>
> — [github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818…](https://github.com/ysbach/reducers/blob/e275a11ff40287d4f7b1361b211370c0818abfe1/docs/quarto/performance/axis-benchmarks.qmd)

</details>

# femtocut (dense linear SVM with warm-start incremental updates)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Dense linear SVM that trains 3-5x faster than LIBLINEAR on small dense data and updates a model 23-26x faster than a LIBLINEAR retrain.

| | |
|---|---|
| **Beats** | LIBLINEAR 2.50 (and LIBSVM 3.37 with a linear kernel) through their official Python bindings, timed around the C train() call |
| **Claimed result** | Training vs LIBLINEAR (geometric mean, 25 datasets): 4.6× squared hinge and 3.1× hinge on i5-8400T, 4.9× and 3.5× on M5 Pro; one-row update vs full LIBLINEAR retrain: 25.7×, 23.1×, 24.6×, 23.2×; faster on 24 of 25 datasets |
| **Workload** | Every training call in 5 x stratified 5-fold nested cross-validation with an inner C search, on 15 UCI and 10 synthetic dense datasets (up to 1,797 rows, 1,000 features) |
| **Metric** | training time (geometric-mean speedup) |
| **Hardware** | Intel Core i5-8400T (pinned to one core); Apple M5 Pro |
| **OS** | Linux 7.2 (macOS for the M5 Pro) |
| **Toolchain** | rustc 1.99.1 |
| **Measured** | 2026-12-02 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Any; AVX2+FMA dispatch on x86-64, NEON on aarch64 |
| **Install** | cargo add femtocut (CLI: cargo install femtocut) |
| **Links** | [repository](https://github.com/ealdent/femtocut) · [documentation](https://docs.rs/femtocut) · [benchmark](https://github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237fabb26/README.md) |

## Verdict

Over 25 small dense datasets in nested cross-validation, training is 4.6x (squared hinge) and 3.1x (hinge) faster than LIBLINEAR by geometric mean on an i5-8400T, 4.9x and 3.5x on an Apple M5 Pro, with no significant accuracy difference; adding one row to a model is 23-26x faster than a full LIBLINEAR retrain. LIBLINEAR stays faster on very sparse data (cnae9, about 1% non-zero), as the README says.

**Why tier A:** First-party, but the harness, raw records and reports are public, and the report records the CPU, OS, rustc version, library versions, date and core pinning.

## Use it when

- Dense data with up to about a thousand features and a few thousand rows
- Models refit often as examples arrive

## Skip it when

- Sparse, wide data such as bag-of-words or one-hot features (LIBLINEAR is faster and uses far less memory)
- Datasets whose dense form does not fit in memory

## How it is fast

LIBLINEAR's dual coordinate descent over rows copied into one aligned, padded dense buffer with fixed 8-wide SIMD kernels and runtime AVX2/FMA dispatch, a primal Newton fallback at large C, and warm starts from the previous dual solution for incremental fits.

## What it costs

- Stores every row dense: memory grows with full row width
- Single-threaded; linear kernel only

## Problems with the evidence

- Small datasets only (at most 1,797 rows in the suite)
- First-party, published a week before this check
- Large C with more than 256 features is not covered by the suite and can be slower than LIBLINEAR

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Speedups are geometric means over the 25 datasets.
>
> — [github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237…](https://github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237fabb26/README.md)

> | Training vs LIBLINEAR | 4.6× | 3.1× | 4.9× | 3.5× |
>
> — [github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237…](https://github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237fabb26/README.md)

> | One-row update vs full LIBLINEAR retrain | 25.7× | 23.1× | 24.6× | 23.2× |
>
> — [github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237…](https://github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237fabb26/README.md)

> femtocut trained faster than LIBLINEAR on 24 of 25 datasets for both losses.
>
> — [github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237…](https://github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237fabb26/README.md)

> LIBLINEAR was faster on `cnae9`, where only about 1% of the features are non-zero.
>
> — [github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237…](https://github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237fabb26/README.md)

> - rustc: `rustc 1.99.1 (58cf8f9c3 2026-10-13)`
>
> — [github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237…](https://github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237fabb26/bench/results/v0.2.0/i5-8400T/REPORT.md)

> - cpu: `Intel(R) Core(TM) i5-8400T CPU @ 1.70GHz`
>
> — [github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237…](https://github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237fabb26/bench/results/v0.2.0/i5-8400T/REPORT.md)

> - date: `2026-12-02T20:58:55`
>
> — [github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237…](https://github.com/ealdent/femtocut/blob/71235f6ac9f5bcf68a065234409db2c237fabb26/bench/results/v0.2.0/i5-8400T/REPORT.md)

</details>

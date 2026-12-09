# ffsvm

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Classifier for libSVM-trained models, reported 2.5-14x faster than libSVM on dense models, from 2018 measurements on a 2015 laptop.

| | |
|---|---|
| **Beats** | libSVM 3.22 (C++, g++ -O3) svm_predict_probability on the same model |
| **Claimed result** | '2.5x - 14x faster than libSVM for dense SVMs'. Dense RBF: 205,959 ns vs libSVM 1.400.000 (sv1024_attr1024), 6,679 ns vs 32.000 (sv1024_attr16), 887 ns vs 22.000 (sv128_attr16) |
| **Workload** | Classifying one problem with synthetic binary SVM models (128 or 1024 support vectors, 16 or 1024 attributes), linear/poly/RBF/sigmoid kernels |
| **Metric** | time per classification |
| **Hardware** | MacBook Pro 2015, Intel Core i7 |
| **OS** | macOS |
| **Toolchain** | Rust nightly (2018) with target-feature=+avx2; libSVM 3.22 with g++ -O3 -fPIC |
| **Measured** | 2018-08 |
| **Last commit** | 2024-12-14 |
| **Platforms** | portable (used on Windows, macOS, Linux and Android); SIMD with runtime selection |
| **Install** | cargo add ffsvm |
| **Links** | [repository](https://github.com/ralfbiedert/ffsvm-rust) · [documentation](https://docs.rs/ffsvm) · [benchmark](https://github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bbfa455b981630/docs/performance.md) |

## Verdict

The 2018 numbers support a large win for dense RBF models: 205,959 ns vs libSVM's roughly 1,400,000 ns at 1024 SVs x 1024 attributes (6.8x) and 887 vs 22,000 ns at 128 x 16 (derived from page data). But the libSVM figures are rounded and given for RBF only, the measurements are from August 2018 on a 2015 MacBook Pro, and sparse models run at about libSVM's speed.

**Why tier C:** First-party; benchmark code is in the repository and the machine and both builds' flags (g++ -O3, target-feature=+avx2) are stated, but the libSVM side used a patched svm-predict that is not published and the rustc (nightly, 2018) is not given.

## Use it when

- You trained with libSVM and need low-latency prediction in a game, VR or real-time loop
- Models are dense and small enough that per-call overhead matters

## Skip it when

- Your models are sparse: the docs say SparseSVM runs at about libSVM's level
- You need training: ffsvm only classifies

## How it is fast

Support vectors are stored in a SIMD-friendly, cache-friendly dense layout, kernel evaluations are vectorised, and classification allocates nothing.

## What it costs

- Classification only; models must come from libSVM
- target-cpu=native is needed in the final binary for the full speed

## Problems with the evidence

- Numbers are from August 2018 on a 2015 MacBook Pro and have not been re-run on current compilers or CPUs
- libSVM timings are given only for three RBF models and are rounded ('roughly'); the derived 887 vs 22,000 ns ratio (about 25x) exceeds the stated 14x upper bound, so the two do not line up exactly
- The libSVM side was timed with gettimeofday in a patched svm-predict, ffsvm with #[bench]

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> **2.5x - 14x faster than libSVM for dense SVMs**
>
> — [github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bb…](https://github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bbfa455b981630/README.md)

> For reference, the `libSVM` benchmarks are roughly `1.400.000` (rbf_sv1024_attr1024), `32.000` (rbf_sv1024_attr16) and `22.000` (rbf_sv128_attr16).
>
> — [github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bb…](https://github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bbfa455b981630/docs/performance.md)

> test svm_dense::predict_rbf_sv1024_attr1024     ... bench:     205,959 ns/iter (+/- 74,250)
>
> — [github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bb…](https://github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bbfa455b981630/docs/performance.md)

> test svm_dense::predict_rbf_sv1024_attr16       ... bench:       6,679 ns/iter (+/- 1,002)
>
> — [github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bb…](https://github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bbfa455b981630/docs/performance.md)

> test svm_dense::predict_rbf_sv128_attr16        ... bench:         887 ns/iter (+/- 42)
>
> — [github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bb…](https://github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bbfa455b981630/docs/performance.md)

> As of August 2018, the current benchmark numbers on my reference machine are listed below.
>
> — [github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bb…](https://github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bbfa455b981630/docs/performance.md)

> LibSVM 3.22 compiled with `g++ -O3 -fPIC` (as enabled in original `Makefile`).
>
> — [github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bb…](https://github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bbfa455b981630/docs/performance.md)

> FFSVM compiled with `target-feature=+avx2`.
>
> — [github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bb…](https://github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bbfa455b981630/docs/performance.md)

> Numbers measured on MBP'15 i7, manually ensuring no background activity took place.
>
> — [github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bb…](https://github.com/ralfbiedert/ffsvm-rust/blob/5e023c606a4118bacfec7d1aa3bbfa455b981630/docs/performance.md)

</details>

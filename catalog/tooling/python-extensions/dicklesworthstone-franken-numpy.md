# FrankenNumPy (fnp_python, NumPy-compatible module in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust with PyO3 bindings (fnp-python)` · `MIT with an OpenAI/Anthropic rider (custom terms)` · 🟢 active

> A clean-room NumPy reimplementation exposed as fnp_python; carefully measured wins over NumPy where NumPy lacks a fast path (float16, integer GEMM, isin, strings), parity elsewhere.

| | |
|---|---|
| **Beats** | NumPy 2.4.3's own functions, called from Python on the same operands |
| **Claimed result** | float16 matmul 256x256 59x; int64 matmul 256x256 20x; isin f64 16M x 65,536 201x; strings.translate 69x; gradient 2.2x; whole-surface sweep of 929 cells: 38% below 0.9x NumPy time, 54% within 0.9-1.1x; end-to-end jobs 2.70-2.98x, 3.87-4.50x and 3.76-4.21x |
| **Workload** | NumPy functions that fnp_python implements natively (292 of numpy.__all__), at 4,096 and 2^20 elements plus selected shapes, and three end-to-end jobs |
| **Metric** | Median time ratio (NumPy time / fnp time) |
| **Hardware** | AMD Ryzen Threadripper PRO 5975WX (64 logical CPUs, under load ~4-6) |
| **OS** | Linux |
| **Toolchain** | Rust nightly-2026-08-31, release-perf profile (thin LTO, codegen-units=1); NumPy 2.4.3 |
| **Measured** | 2026-10-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Python wheel built from source with maturin (no PyPI release); Rust crates on crates.io |
| **Install** | maturin build --release, then pip install the wheel |
| **Links** | [repository](https://github.com/dicklesworthstone/franken_numpy) · [benchmark](https://github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1cdd1fe4b087472d92de120/README.md) |

## Verdict

The comparison is done the way the others in this category usually aren't: both arms run in one Python process on the same operands, interleaved with a NumPy-vs-NumPy null, outputs checked byte-identical before timing. The large wins are where NumPy has no fast path (float16 arithmetic, integer matmul with no integer BLAS, isin, string ops), and the page says so; its whole-surface sweep finds most functions at parity (54% of 929 cells within 0.9-1.1x).

**Why tier A:** First-party, but with public scripts and data, a pinned nightly toolchain and stated build profile, the machine, the NumPy version and an A/A null to bound the noise.

## Use it when

- float16 arithmetic and reductions, integer matrix products, isin/sort on bool and small ints, numpy.strings operations
- Pipelines that also want bit-exact, NumPy-compatible RNG streams

## Skip it when

- Large float64 BLAS work, where NumPy already calls OpenBLAS
- Code that needs a PyPI release or stable API: there is none yet

## How it is fast

Native Rust kernels over NumPy's own buffers (zero-copy typed slices) for the dtypes, layouts and sizes they cover, with rayon above size thresholds, and NumPy itself as the fallback for everything else.

## What it costs

- Falls back to NumPy for anything without a native route, so NumPy stays a dependency
- Custom license with a rider that excludes some parties

## Problems with the evidence

- Measured on a 64-thread workstation with default thread pools while NumPy runs single-threaded for most functions
- Not published to PyPI; the wheel must be built locally

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Every ratio in the table below and in the loss-map paragraph comes from one run: `fnp_python` and NumPy's own function on the same operands in ONE process, interleaved with a NumPy-vs-NumPy A/A null
>
> — [github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1c…](https://github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1cdd1fe4b087472d92de120/README.md)

> Host `thinkstation1` (AMD Ryzen Threadripper PRO 5975WX, 64 logical CPUs, load ~4-6 during the runs), NumPy 2.4.3, `fnp_python` built with `--profile release-perf`
>
> — [github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1c…](https://github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1cdd1fe4b087472d92de120/README.md)

> | **`float16`** (NumPy has no f16 arithmetic or BLAS) | `matmul` 256x256 **59x**
>
> — [github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1c…](https://github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1cdd1fe4b087472d92de120/README.md)

> | **Integer GEMM** (no integer BLAS in NumPy) | `matmul` int64 256x256 **20x**
>
> — [github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1c…](https://github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1cdd1fe4b087472d92de120/README.md)

> | **Sort / set operations** | `isin` f64 16M x 65,536 **201x**
>
> — [github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1c…](https://github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1cdd1fe4b087472d92de120/README.md)

> | **Strings** (65,536 x `U16`) | `strings.translate` **69x**
>
> — [github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1c…](https://github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1cdd1fe4b087472d92de120/README.md)

> | **Reductions / scans** | `gradient` **2.2x**
>
> — [github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1c…](https://github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1cdd1fe4b087472d92de120/README.md)

> of 929 cells, 38% run below 0.9x NumPy's time, 54% within 0.9-1.1x
>
> — [github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1c…](https://github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1cdd1fe4b087472d92de120/README.md)

> **2.70-2.98x**, float16 dynamic-range audit (`frexp` -> `bincount` -> `ldexp` over 2M-8M samples) **3.87-4.50x**, int64 critical-access exposure (`matmul` -> `max` / `argmax` -> `ptp` over 4,096-16,384 accounts) **3.76-4.21x** faster than NumPy
>
> — [github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1c…](https://github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1cdd1fe4b087472d92de120/README.md)

> Requirements: **Rust nightly `nightly-2026-08-31`**
>
> — [github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1c…](https://github.com/dicklesworthstone/franken_numpy/blob/4cfec83fc9d16876b1cdd1fe4b087472d92de120/README.md)

</details>

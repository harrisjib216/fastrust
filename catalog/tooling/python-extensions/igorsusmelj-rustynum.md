# RustyNum (NumPy-like arrays for Python on Rust portable_simd)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (Python bindings via PyO3)` · `Apache-2.0` · 🟡 stale

> Small NumPy look-alike on Rust portable_simd; its 'up to 2.86x faster than NumPy' times list-to-array conversion, and NumPy wins on large matrix products.

| | |
|---|---|
| **Beats** | NumPy 1.24.4 (np.mean, np.min, np.dot on float32/float64 arrays) |
| **Claimed result** | float32, 1000 elements: mean 8.8993 us vs 22.6300 us for NumPy (2.54x), min 2.86x; 1000x1000 matrix-vector 10,041.6093 us vs 24,990.2646 us (2.49x); NumPy faster at 10000x10000 matrix-vector (0.77x) and float64 2000x2000 matrix-matrix (0.89x); README headline: up to 2.86x faster |
| **Workload** | pytest-benchmark runs of mean, median, min, sigmoid, dot, matrix-vector and matrix-matrix products on random float32/float64 data, where each timed call builds the array from a Python list before computing. |
| **Metric** | time per call (us) |
| **Hardware** | MacBook Pro M1 Pro |
| **OS** | macOS |
| **Toolchain** | RustyNum 0.1.4 (Rust nightly portable_simd), NumPy 1.24.4 |
| **Measured** | 2024 |
| **Last commit** | 2025-09-01 |
| **Platforms** | Python 3.8-3.13 wheels for Windows x86, Linux x86 and macOS x86/ARM |
| **Install** | pip install rustynum |
| **Links** | [repository](https://github.com/IgorSusmelj/rustynum) · [documentation](https://rustynum.com) · [benchmark](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/README.md) |

## Verdict

The README's up-to-2.86x over NumPy comes from pytest-benchmark functions that convert a Python list into an array inside the timed call (np.array(a) from a.tolist() versus rnp.NumArray(a)), so the tables mostly time list-to-array conversion: NumPy needing 24,990 us for a 1000x1000 matrix-vector product, and the author noting 10 ms in Python against 77 us for the same operation in Rust, show conversion dominating. On the larger cases NumPy is already faster (0.77x for a 10000x10000 float32 matrix-vector product, 0.89x for a 2000x2000 float64 matrix product), and the comparison is against NumPy 1.24.4 with RustyNum 0.1.4 on one M1 Pro.

**Why tier C:** First-party; the pytest-benchmark scripts are public and the machine and both versions are named, but no Rust nightly version or flags are given and the timed functions include input conversion.

## Skip it when

- You need NumPy's speed on real array workloads: the published wins are on 1000-element inputs that include list conversion
- Large matrix products, where NumPy's BLAS was already faster in the README's own tables
- Production code: the README says it is not recommended for production use

## How it is fast

Hand-written portable_simd kernels for reductions and dot products with no BLAS or other dependencies; on tiny arrays it also has lower per-call overhead than NumPy's generic dispatch.

## What it costs

- Covers a small subset of the NumPy API
- Needs a nightly Rust toolchain to build from source

## Problems with the evidence

- Every timed call includes building the array from a Python list, for both libraries
- NumPy 1.24.4 is a 2022 release; NumPy's macOS arm64 wheels have since moved to Accelerate BLAS
- Only one machine; the README badge says MIT while the LICENSE file is Apache-2.0

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> achieving up to 2.86x faster computations for certain operations compared to Numpy.
>
> — [github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007…](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/README.md)

> On a MacBook Pro M1 Pro, RustyNum outperforms Numpy in several key operations. Below are benchmark results comparing `RustyNum 0.1.4` with `Numpy 1.24.4`:
>
> — [github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007…](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/README.md)

> #### Benchmark Results (float32)
>
> — [github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007…](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/README.md)

> | Mean (1000 elements)        | 8.8993         | 22.6300        | 2.54x          |
>
> — [github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007…](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/README.md)

> | Min (1000 elements)         | 10.1423        | 28.9693        | 2.86x          |
>
> — [github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007…](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/README.md)

> | Matrix-Vector (1000x1000)   | 10,041.6093    | 24,990.2646    | 2.49x          | | Matrix-Vector (10000x10000) | 2,731,092.0332 | 2,103,920.4830 | 0.77x          |
>
> — [github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007…](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/README.md)

> #### Benchmark Results (float64)
>
> — [github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007…](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/README.md)

> | Matrix-Matrix (2000x2000)   | 412,333.8586   | 365,047.5000   | 0.89x          |
>
> — [github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007…](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/README.md)

> There seems a significant overhead in the Python bindings. We're getting 10ms in Python in RustyNum for the matrix-vector multiplication with 1k elements vs 77us in Rust.
>
> — [github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007…](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/README.md)

>     a = np.random.rand(size * size).astype(dtype)     b = np.random.rand(size).astype(dtype)     return a.tolist(), b.tolist()
>
> — [github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007…](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/bindings/python/benchmarks/test_performance_gemv.py)

> def gemv_numpy(a, b, size, dtype):     a_np = np.array(a, dtype=dtype).reshape((size, size))     b_np = np.array(b, dtype=dtype)     return np.dot(a_np, b_np)
>
> — [github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007…](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/bindings/python/benchmarks/test_performance_gemv.py)

> RustyNum is currently a work in progress and is not recommended for production use.
>
> — [github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007…](https://github.com/IgorSusmelj/rustynum/blob/311179e55c9410387d4f5359bd2007859c5d24f8/README.md)

</details>

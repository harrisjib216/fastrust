# polyglot-bridge (Rust fused NumPy kernels for ML inference)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, numpy crate, rayon)` · `MIT` · 🟡 stale

> A small set of fused Rust kernels for NumPy (layer norm, softmax, scaled map) that are 1.4-2x faster than the equivalent NumPy one-liners in a first-party run.

| | |
|---|---|
| **Beats** | NumPy expressions for the same operations (arr * f, mean/var normalization, exp-based softmax, np.dot + bias + maximum) |
| **Claimed result** | Layer norm 512x768: 7.98ms vs 4.01ms (1.99x); 10M-element multiply: 39.23ms vs 22.18ms (1.77x, 8 threads vs NumPy's one); softmax 1000x1000: 24.32ms vs 17.56ms (1.38x); 'Average: 1.71x faster' excludes the fused Linear+ReLU case |
| **Workload** | Small fused ML ops on float64 NumPy arrays (layer normalization, softmax, scalar multiply of 10M elements) |
| **Metric** | mean wall time per call over 10-100 iterations after one warm-up |
| **Hardware** | 8-core CPU (model not stated) |
| **OS** | Windows |
| **Toolchain** | Python 3.14; Rust 1.93 MSRV, PyO3 0.27, rayon 1.10, ndarray 0.17 |
| **Measured** | 2026-01-30 |
| **Last commit** | 2026-01-31 |
| **Platforms** | CPython wheels |
| **Install** | pip install polyglot-bridge |
| **Links** | [repository](https://github.com/nirvagold/polyglot-bridge) · [documentation](https://pypi.org/project/polyglot-bridge/) · [benchmark](https://github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe709483a8a42b0f933/tests/inference_benchmark.py) |

## Verdict

The README's 'Average: 1.71x faster' is the mean of three of the four operations its own benchmark script runs: the script also times fused Linear+ReLU, which is left out of the table and the average (the README itself says NumPy's BLAS wins on matmul, and the kernel uses ndarray's matrixmultiply, not BLAS). The 1.77x 'parallel transform' is an 8-core rayon map against single-threaded NumPy on a memory-bound multiply; layer norm (1.99x) and softmax (1.38x) are single-threaded row loops that win by avoiding NumPy temporaries. The quickstart quotes different figures (1.68x, 2.11x) for the same operations, and no CPU model or raw output is given.

**Why tier C:** First-party; the benchmark script is public, but the hardware is only 'Windows, Python 3.14, 8-core CPU', results are not committed, and the README cites two sets of figures.

## Use it when

- You call layer norm or softmax on mid-sized float64 arrays in a NumPy-only pipeline and cannot use a framework kernel

## Skip it when

- You need matmul or Linear layers: NumPy's BLAS is faster, and the README drops that case from its average
- You already use PyTorch, JAX or numexpr, which fuse or parallelize these operations
- Arrays are small (the README says FFI overhead dominates under ~1000 elements)

## How it is fast

Layer norm and softmax run one pass per row in Rust without NumPy's intermediate arrays; the element-wise map uses rayon across all cores.

## What it costs

- float64/float32 2-D only, no broadcasting or axis options

## Problems with the evidence

- The 10M-element transform compares 8 threads against single-threaded NumPy
- The headline average omits the fourth benchmarked operation (fused Linear+ReLU)
- Quickstart and table give different speedups for the same operations (1.68x vs 1.77x, 2.11x vs 1.99x)

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | **Layer Normalization** | 7.98ms | 4.01ms | **1.99x faster** 🔥 | | **Parallel Transform** (10M) | 39.23ms | 22.18ms | **1.77x faster** ⚡ | | **Softmax** (1000×1000) | 24.32ms | 17.56ms | **1.38x faster** 🚀 |
>
> — [github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe70…](https://github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe709483a8a42b0f933/README.md)

> **Average: 1.71x faster** on production ML operations.
>
> — [github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe70…](https://github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe709483a8a42b0f933/README.md)

> > Benchmarked on Windows, Python 3.14, 8-core CPU. See `tests/inference_benchmark.py` for reproduction.
>
> — [github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe70…](https://github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe709483a8a42b0f933/README.md)

> - **Pure matrix multiplication** - NumPy's BLAS is faster (20 years of optimization)
>
> — [github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe70…](https://github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe709483a8a42b0f933/README.md)

> speedup1 = benchmark(     "1. FUSED LINEAR + RELU (1000×512 → 256)",
>
> — [github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe70…](https://github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe709483a8a42b0f933/tests/inference_benchmark.py)

> result = polyglot_bridge.parallel_map_numpy(data, 2.5)  # 1.68x faster
>
> — [github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe70…](https://github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe709483a8a42b0f933/README.md)

> **Release Date:** January 30, 2026
>
> — [github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe70…](https://github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe709483a8a42b0f933/RELEASE.md)

>     // Parallel transformation using Rayon     let result: Vec<f64> = arr_view
>
> — [github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe70…](https://github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe709483a8a42b0f933/src/core/numpy_ops.rs)

> "3. LAYER NORMALIZATION (512×768)",
>
> — [github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe70…](https://github.com/nirvagold/polyglot-bridge/blob/05cd27702cd0b4a2a6dbafe709483a8a42b0f933/tests/inference_benchmark.py)

</details>

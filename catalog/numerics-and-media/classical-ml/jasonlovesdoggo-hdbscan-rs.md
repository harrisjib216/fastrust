# hdbscan-rs (HDBSCAN density clustering)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> HDBSCAN in Rust with scikit-learn-compatible labels; 3.3x to 126x faster than sklearn's single-threaded default on 4 cores, 1.2x to 3.4x faster than fast-hdbscan.

| | |
|---|---|
| **Beats** | scikit-learn 1.6.1's sklearn.cluster.HDBSCAN with default parameters, plus the hdbscan package and fast-hdbscan |
| **Claimed result** | Best-of-3 wall time, sklearn vs fast-hdbscan vs hdbscan-rs: 500x2D 4.1 / 2.0 / 1.2 ms (3.3x vs sklearn); 1Kx2D 12.0 / 3.8 / 2.2 ms (5.4x); 10Kx2D 445 / 45.1 / 17.8 ms (25.0x); 50Kx2D 12,757 / 302 / 101 ms (126x); 5Kx10D 240 / 70.5 / 49 ms (4.9x); 5Kx50D 911 / 324 / 268 ms (3.4x); 500x1536D 412 / 80.7 / 27 ms (15.1x). Against fast-hdbscan: 1.6x, 1.7x, 2.5x, 3.0x, 1.4x, 1.2x and 3.0x |
| **Workload** | make_blobs data with 5 centres from 500 to 50,000 points and 2 to 1,536 dimensions, min_cluster_size=10; full pipeline including core distances, MST, condensed tree, cluster selection, labels, probabilities and outlier scores |
| **Metric** | wall time (best of 3) |
| **Hardware** | AMD EPYC 7763, 4 vCPUs, 16 GB RAM (GitHub Codespace) |
| **OS** | Ubuntu 24.04.3 LTS |
| **Toolchain** | rustc 1.94.0; Python 3.12.1 with scikit-learn 1.6.1 |
| **Measured** | 2026-03-12 |
| **Last commit** | 2026-05-13 |
| **Platforms** | Any Rust target; Python bindings through PyO3 (pip install hdbscan-rs); WebAssembly through wasm-bindgen |
| **Install** | cargo add hdbscan-rs, or pip install hdbscan-rs |
| **Links** | [repository](https://github.com/jasonlovesdoggo/hdbscan-rs) · [documentation](https://docs.rs/hdbscan-rs) · [benchmark](https://github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f212da21d2f58cadb/BENCHMARKS.md) |

## Verdict

hdbscan-rs was fastest in every configuration, with matching cluster labels (ARI 1.00): 3.3x to 126x faster than scikit-learn on 2D blobs and 3.4x to 15.1x on 10 to 1,536 dimensions. But the comparison is uneven: hdbscan-rs runs kNN and Boruvka on all four vCPUs while scikit-learn's HDBSCAN runs single-threaded by default, and the Rust side is a standalone binary rather than the Python bindings people would swap in. Against the parallel, Numba-compiled fast-hdbscan the lead is 1.2x to 3.4x.

**Why tier A:** First-party, but the comparison script is public (tests/perf_comparison.py) and the page states the CPU, OS, rustc 1.94.0 and Python 3.12.1; best of three runs.

## Use it when

- You cluster tens of thousands of low-dimensional points with HDBSCAN and scikit-learn takes seconds
- You cluster LLM embeddings (hundreds to thousands of dimensions) and want lower latency and far less memory than the Python implementations

## Skip it when

- You need options or outputs only scikit-learn or the hdbscan package provide
- You already use fast-hdbscan, where the gain is 1.2x to 3.4x

## How it is fast

A dual-tree Boruvka minimum spanning tree over a KD-tree instead of scikit-learn's Prim's algorithm on a mutual-reachability matrix, so large low-dimensional inputs avoid quadratic work; kNN core distances and the Boruvka rounds run across threads with std::thread::scope, high-dimensional small inputs use a fused GEMM-based core-distance and Prim's path, and post-processing uses dense arrays instead of hash maps.

## What it costs

- Uses all available cores by default, which matters on shared machines
- A young single-maintainer crate compared with scikit-learn

## Problems with the evidence

- scikit-learn's HDBSCAN was run with default parameters, which use one core; hdbscan-rs used all four vCPUs
- The Rust side was timed as a standalone binary; the Python bindings add conversion overhead the table does not include
- Synthetic Gaussian blobs only, best of three runs on a shared Codespace
- In the 5Kx50D case hdbscan-rs used more memory (207 MB) than scikit-learn (125 MB)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> | 500x2D |    4.1 ms |   10.9 ms |       2.0 ms |  **1.2 ms** |       3.3x |  8.9x |    1.6x | 1.00 |
>
> — [github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f…](https://github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f212da21d2f58cadb/BENCHMARKS.md)

> | 1Kx2D  |   12.0 ms |   12.7 ms |       3.8 ms |  **2.2 ms** |       5.4x |  5.8x |    1.7x | 1.00 |
>
> — [github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f…](https://github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f212da21d2f58cadb/BENCHMARKS.md)

> | 10Kx2D |    445 ms |    181 ms |      45.1 ms | **17.8 ms** |      25.0x | 10.1x |    2.5x | 1.00 | | 50Kx2D | 12,757 ms |  1,011 ms |       302 ms |  **101 ms** |       126x | 10.0x |    3.0x | 1.00 |
>
> — [github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f…](https://github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f212da21d2f58cadb/BENCHMARKS.md)

> | 5Kx10D |  240 ms |    133 ms |      70.5 ms |  **49 ms** |       4.9x | 2.7x |    1.4x | 1.00 | | 5Kx50D |  911 ms |    369 ms |       324 ms | **268 ms** |       3.4x | 1.4x |    1.2x | 1.00 |
>
> — [github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f…](https://github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f212da21d2f58cadb/BENCHMARKS.md)

> | 500x1536D |  412 ms |    439 ms |      80.7 ms |   **27 ms** |      15.1x | 16.0x |    3.0x | 1.00 |
>
> — [github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f…](https://github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f212da21d2f58cadb/BENCHMARKS.md)

> CPU:     AMD EPYC 7763 64-Core Processor (4 vCPUs) RAM:     16 GB
>
> — [github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f…](https://github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f212da21d2f58cadb/BENCHMARKS.md)

> Rust:    rustc 1.94.0 (4a4ef493e 2026-03-02) Python:  3.12.1
>
> — [github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f…](https://github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f212da21d2f58cadb/BENCHMARKS.md)

> All benchmarks are best-of-3 wall time. Data is `make_blobs` with 5 Gaussian centers, `min_cluster_size=10`, default parameters.
>
> — [github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f…](https://github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f212da21d2f58cadb/BENCHMARKS.md)

> | 5Kx50D    |  125 MB |    128 MB |       460 MB |     207 MB |
>
> — [github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f…](https://github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f212da21d2f58cadb/BENCHMARKS.md)

> - **Parallel kNN core distances** -- kNN queries split across CPU cores via `std::thread::scope`
>
> — [github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f…](https://github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f212da21d2f58cadb/BENCHMARKS.md)

> sklearn and C-hdbscan carry ~120 MB baseline from the Python interpreter + NumPy + sklearn.
>
> — [github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f…](https://github.com/jasonlovesdoggo/hdbscan-rs/blob/2ac3b96afb0ac741a4612c1f212da21d2f58cadb/BENCHMARKS.md)

</details>

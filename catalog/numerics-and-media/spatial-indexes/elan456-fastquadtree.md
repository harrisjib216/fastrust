# fastquadtree (Rust quadtree for Python with a pyqtree drop-in shim)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Spatial indexes](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust point and rectangle quadtree for Python, about 10x faster than pyqtree through its own API or a drop-in pyqtree shim, and about 40x with NumPy output.

| | |
|---|---|
| **Beats** | pyqtree (pure Python), with Rtree, Shapely STRtree and other quadtree packages for reference |
| **Claimed result** | 500,000 points, 500 queries, total time: fastquadtree 0.285 s (10.20×), with NumPy output 0.068 s (42.52×), Shapely STRtree 0.309 s (9.40×), PyQtree 2.909 s. pyqtree shim: 1.127 s vs original pyqtree 11.647 s (10.333x) |
| **Workload** | Inserting 500,000 points into a (0, 0, 1000, 1000) quadtree with up to 128 points per node and depth 16, then 500 range queries; the shim test runs pyqtree's own Index API |
| **Metric** | build plus query wall time (s) |
| **Hardware** | AMD Ryzen 7 3700X (8 cores, 16 threads), 31.3 GB RAM |
| **OS** | CachyOS Linux x86_64 |
| **Toolchain** | CPython 3.14.5 |
| **Last commit** | 2026-06-21 |
| **Platforms** | Wheels for Windows, macOS, Linux and Pyodide |
| **Install** | pip install fastquadtree |
| **Links** | [repository](https://github.com/Elan456/fastquadtree) · [documentation](https://elan456.github.io/fastquadtree/) · [benchmark](https://github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0fba159c743/docs/benchmark.md) |

## Verdict

Building a 500,000-point index and running 500 queries takes 0.285 s with fastquadtree's list API against 2.909 s for PyQtree (10.20x) and 0.068 s with NumPy output; the drop-in pyqtree shim is 10.333x faster than the original with no code changes. Shapely's STRtree, already a common dependency, is nearly as fast (9.40x) on the same test.

**Why tier A:** First-party, but CPU, OS, CPython version, configuration and repeats are stated and the benchmark scripts are in the repository.

## Use it when

- Code using pyqtree for many inserts and range queries; the shim needs only an import change
- Games or simulations doing broadphase collision or k-NN on points and rectangles

## Skip it when

- You already have Shapely; its STRtree was nearly as fast on this test

## How it is fast

Nodes and points live in a Rust tree, bulk inserts and queries cross into Python once per call, and query_np returns NumPy arrays instead of building a Python list of tuples per hit.

## What it costs

- Native wheels instead of pure Python

## Problems with the evidence

- The PyQtree query time differs between the two tables on the same page (0.414 s vs 9.536 s), so the query workloads are not the same
- No benchmark date

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> - Points: **500,000**, Queries: **500**
>
> — [github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0…](https://github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0fba159c743/docs/benchmark.md)

> | fastquadtree (np)[^fqtnp] | 0.052 | 0.017 | 0.068 | 42.52× | | fastquadtree[^fqt] | 0.054 | 0.231 | 0.285 | 10.20× | | Shapely STRtree[^npreturn] | 0.200 | 0.110 | 0.309 | 9.40× |
>
> — [github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0…](https://github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0fba159c743/docs/benchmark.md)

> | PyQtree      | 2.495 | 0.414 | 2.909 | 1.00× |
>
> — [github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0…](https://github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0fba159c743/docs/benchmark.md)

> | pyqtree (fastquadtree) | 0.326 | 0.801 | 1.127 | | pyqtree (original) | 2.111 | 9.536 | 11.647 |
>
> — [github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0…](https://github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0fba159c743/docs/benchmark.md)

> This is a **total speedup of 10.333x** compared to the original pyqtree and requires no code changes.
>
> — [github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0…](https://github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0fba159c743/docs/benchmark.md)

> - **OS**: CachyOS 7.0.10-1-cachyos x86_64 - **Python**: CPython 3.14.5 - **CPU**: AMD Ryzen 7 3700X 8-Core Processor (16 threads)
>
> — [github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0…](https://github.com/Elan456/fastquadtree/blob/aae025a8884e6fe8b236aa4c6265c0fba159c743/docs/benchmark.md)

</details>

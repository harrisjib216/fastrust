# richdem-rs (pure-Rust port of RichDEM terrain analysis)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Pure-Rust RichDEM: 1.3x to 3.5x faster than the C++ original on filling, flats and slope, slightly slower on breaching and D8.

| | |
|---|---|
| **Beats** | richdem2 2.4.3, Richard Barnes's C++ RichDEM through its Python bindings |
| **Claimed result** | 1000×1000 DEM, richdem2 (C++) vs richdem-rs: slope 12.7 ms vs 3.6 ms (3.54×); ResolveFlats 354.7 vs 175.5 ms (2.02×); FillDepressions Zhou2016 41.6 vs 26.8 ms (1.56×); BreachDepressions 89.7 vs 97.9 ms (0.92×); D8 flow accumulation 43.4 vs 50.5 ms (0.86×). 2000×2000: FillDepressions 170.3 vs 93.0 ms (1.83×); BreachDepressions 397.6 vs 447.0 ms (0.89×) |
| **Workload** | Depression filling and breaching, flat resolution, flow accumulation and terrain attributes on synthetic Perlin-noise float64 DEMs of 1M and 4M cells, single-threaded, called from Python on identical NumPy arrays. |
| **Metric** | time per operation (median of 3 runs after warm-up) |
| **Hardware** | Intel Xeon w7-3445 |
| **OS** | Linux x86_64 |
| **Toolchain** | rustc 1.100.0, --release |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-24 |
| **Platforms** | Rust crate, CLI and Python package; no C/C++ or GDAL dependencies |
| **Install** | cargo add richdem (or pip install for the Python package) |
| **Links** | [repository](https://github.com/opengeos/richdem-rs) · [documentation](https://docs.rs/richdem) · [benchmark](https://github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a469d6aceae/README.md) |

## Verdict

Through the same Python interface on 1M- and 4M-cell DEMs, the Rust port was faster on six of nine operations (slope 3.54x and 3.19x, ResolveFlats about 2x, Zhou2016 depression filling 1.56x and 1.83x) but slower on breaching (0.92x, 0.89x) and D8 flow accumulation (0.86x, 0.91x), and level on D-infinity and Quinn. 'High-performance' holds as parity-or-better with C++ RichDEM on most operations, not across the board.

**Why tier A:** First-party, but the benchmark script is public, outputs are checked against the C++ library, and the CPU, rustc version and settings are stated.

## Use it when

- DEM hydrology pipelines that want RichDEM's algorithms without C++/GDAL build dependencies
- Slope, curvature, depression filling and flat resolution, where it is clearly faster

## Skip it when

- Breaching and D8 flow accumulation, where C++ RichDEM is still 8-14% faster

## How it is fast

The same Priority-Flood and flat-resolution algorithms as RichDEM, compiled Rust loops that vectorize terrain attributes, and no GDAL or pybind11 layer in the Rust path.

## What it costs

- GPL-3.0-only licence

## Problems with the evidence

- Synthetic Perlin-noise DEMs only, single machine
- D-infinity outputs differ slightly from C++ (f32 proportions); other outputs match bit for bit
- First-party port; crate first published November 2026

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks were measured on synthetic Perlin-noise `float64` DEMs (`seed = 42`, warmup + median of 3 runs, single-threaded execution) on an **Intel Xeon w7-3445** running Linux (`x86_64`), compiled with **`rustc 1.100.0`** (`--release`), comparing **`richdem-rs 0.1.0`** against **`richdem2 2.4.3`** (C++ / pybind11).
>
> — [github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a4…](https://github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a469d6aceae/README.md)

> #### 1000 × 1000 (1,000,000 cells)
>
> — [github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a4…](https://github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a469d6aceae/README.md)

> #### 2000 × 2000 (4,000,000 cells)
>
> — [github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a4…](https://github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a469d6aceae/README.md)

> | `FillDepressions` (Zhou2016) | 41.6 ms | **26.8 ms** | **1.56×** | `0.00e+00` |
>
> — [github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a4…](https://github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a469d6aceae/README.md)

> | `BreachDepressions` (Lindsay2016) | 89.7 ms | 97.9 ms | 0.92× | `0.00e+00` |
>
> — [github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a4…](https://github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a469d6aceae/README.md)

> | `ResolveFlats` (Barnes2014) | 354.7 ms | **175.5 ms** | **2.02×** | `0.00e+00` |
>
> — [github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a4…](https://github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a469d6aceae/README.md)

> | `FlowAccumulation` (`D8`) | 43.4 ms | 50.5 ms | 0.86× | `0.00e+00` |
>
> — [github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a4…](https://github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a469d6aceae/README.md)

> | `TerrainAttribute` (`slope_degrees`) | 12.7 ms | **3.6 ms** | **3.54×** | `0.00e+00` |
>
> — [github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a4…](https://github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a469d6aceae/README.md)

> | `FillDepressions` (Zhou2016) | 170.3 ms | **93.0 ms** | **1.83×** | `0.00e+00` |
>
> — [github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a4…](https://github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a469d6aceae/README.md)

> | `BreachDepressions` (Lindsay2016) | 397.6 ms | 447.0 ms | 0.89× | `0.00e+00` |
>
> — [github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a4…](https://github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a469d6aceae/README.md)

> | `TerrainAttribute` (`slope_degrees`) | 44.7 ms | **14.0 ms** | **3.19×** | `0.00e+00` |
>
> — [github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a4…](https://github.com/opengeos/richdem-rs/blob/5acda03b93ad830115c3b66952810a469d6aceae/README.md)

</details>

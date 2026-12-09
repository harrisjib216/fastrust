# dataviz (plotting library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Plotting and charts](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust plotting library with its own rasterizer that beats plotters on most charts in its own benchmarks and matplotlib by 8x to 53x.

| | |
|---|---|
| **Beats** | plotters, the most used Rust plotting crate (ruviz, kuva and charts-rs also measured), and matplotlib in Python |
| **Claimed result** | 800×600 PNG, one thread: line 1 000 points 1.50 ms vs 1.66 ms for plotters and 29.3 ms for matplotlib; line 100 000 points 2.17 vs 5.91 vs 50.2 ms; scatter 100 000 points 9.88 vs 16.6 vs 81.8 ms. Line, 10 M points: 129.0 ms / +7 MB vs 481.9 ms / +315 MB for plotters and 533.1 ms / +1162 MB for matplotlib. Against matplotlib: 8–53× faster for charts saved to PNG. 3D molecule 1BNA: 3.35 ms vs 1.91 ms for plotters (slower). |
| **Workload** | The same charts drawn by each library in separate processes: line, bar, scatter and histogram charts to an 800×600 PNG, big-data charts with 10 M points or 100 M values, live redraws of a rolling window, animated GIFs and 3D charts; medians. |
| **Metric** | time per chart and extra memory |
| **Hardware** | Intel Core Ultra 7 255HX, NVIDIA GeForce RTX 5070 Ti Laptop GPU |
| **OS** | Linux |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS, Windows and WebAssembly; Python, JavaScript and C/C++ bindings |
| **Install** | cargo add dataviz |
| **Links** | [repository](https://github.com/dataviz-rs/dataviz) · [documentation](https://docs.rs/dataviz) · [benchmark](https://github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c33dc581c6/README.md) |

## Verdict

In the authors' run dataviz is the fastest of the Rust libraries on nearly every 2D chart and far ahead of matplotlib, with the largest gaps on big data (a 10-million-point line in 129.0 ms vs 481.9 ms for plotters, with 7 MB instead of 315 MB of extra memory). On small charts the lead over plotters is narrow (1.50 vs 1.66 ms for a 1 000-point line), and plotters wins some single-core 3D cases.

**Why tier C:** First-party. The CPU and GPU are named and the benchmark code is published in the separate dataviz-examples repository, but no toolchain, versions of the compared libraries or date are given in the README.

## Use it when

- Plotting millions of points, where plotters' and matplotlib's per-point drawing and memory grow with the data
- Live dashboards that redraw every frame

## Skip it when

- Small static charts, where plotters is within about 10%
- 3D scenes on one core: plotters was faster on the molecule and Lorenz-line cases

## How it is fast

Charts are drawn straight into the output buffer by its own anti-aliased rasterizer. Dense lines are reduced to a per-pixel-column envelope and dense scatter plots to an occupancy grid, so time and memory stay flat as the data grows; series data isn't copied, glyphs and markers are cached as bitmaps, and histogram binning uses SIMD. Optional multi-core and GPU back ends.

## What it costs

- Its own renderer, so output differs from plotters or matplotlib in detail
- A smaller API than matplotlib, as the README notes
- A young 1.0 crate

## Problems with the evidence

- All numbers are from the dataviz authors; no independent comparison was found
- No versions are given for the compared libraries, and no date
- matplotlib is timed warm with imports excluded, in a separate process
- The README says the library was built with heavy AI assistance

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Measured against **matplotlib** (Python) and the Rust libraries plotters, ruviz, kuva and charts-rs: the same charts, separate processes, medians (Intel(R) Core(TM) Ultra 7 255HX, NVIDIA GeForce RTX 5070 Ti Laptop GPU, Linux).
>
> — [github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c3…](https://github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c33dc581c6/README.md)

> **Charts to an 800×600 PNG** (one thread, time per chart):
>
> — [github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c3…](https://github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c33dc581c6/README.md)

> > **Compared with matplotlib**: 8–53× faster for charts saved to PNG
>
> — [github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c3…](https://github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c33dc581c6/README.md)

> | line, 1 000 points | **1.50 ms** | 1.66 ms | 3.60 ms | 4.98 ms | 11.1 ms | 29.3 ms |
>
> — [github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c3…](https://github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c33dc581c6/README.md)

> | scatter, 100 000 points | **9.88 ms** | 16.6 ms | 16.9 ms | 17.4 ms | 784.5 ms | 81.8 ms |
>
> — [github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c3…](https://github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c33dc581c6/README.md)

> | line, 100 000 points | **2.17 ms** | 5.91 ms | 8.39 ms | 28.2 ms | 829.7 ms | 50.2 ms |
>
> — [github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c3…](https://github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c33dc581c6/README.md)

> | line, 10 M points | 129.0 ms / +7 MB | **103.1 ms / +6 MB** | 481.9 ms / +315 MB | 332.5 ms / +389 MB | 2.70 s / +787 MB | fails | 533.1 ms / +1162 MB |
>
> — [github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c3…](https://github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c33dc581c6/README.md)

> | molecule 1BNA (486 atoms) | 3.35 ms | 2.31 ms | **1.91 ms** | 37.6 ms | 82.1 ms |
>
> — [github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c3…](https://github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c33dc581c6/README.md)

> *Built with heavy AI assistance (Claude Code); see [how it's made](#how-its-made).*
>
> — [github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c3…](https://github.com/dataviz-rs/dataviz/blob/15176e21bcbe841c6213b8094e8034c33dc581c6/README.md)

</details>

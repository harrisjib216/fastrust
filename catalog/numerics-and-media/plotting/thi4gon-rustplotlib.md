# rustplotlib (matplotlib-compatible plotting with a tiny-skia renderer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Plotting and charts](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3) with a Python pyplot-style wrapper` · `MIT` · 🟢 active

> A from-scratch Rust reimplementation of the matplotlib pyplot API that saves simple figures 2-6x faster, with an 18.7x histogram headline and no gain on large line plots.

| | |
|---|---|
| **Beats** | matplotlib with the Agg backend, writing PNG/SVG files |
| **Claimed result** | Histogram (100k pts) 0.087s vs 0.005s (18.7x); bar chart 5.7x; error bars 5.9x; SVG output 7.6x; line plot (10k pts) 4.7x; scatter (5k pts) 1.3x; large line (100k pts) 0.109s vs 0.110s (1.0x); total of 12 cases 0.481s vs 0.203s (2.4x). Committed CSV run: histogram 16.08x, total not listed |
| **Workload** | Twelve figure types (line, scatter, bar, histogram, subplots, heatmap, error bars, pie, styled plot, SVG output) each created, labelled and saved to a file, 10 iterations averaged |
| **Metric** | time per figure including savefig |
| **Hardware** | Apple Silicon (M-series, model not stated) |
| **OS** | macOS |
| **Toolchain** | release build (maturin); pyo3 0.22, tiny-skia 0.11 |
| **Last commit** | 2026-04-04 |
| **Platforms** | CPython wheels (PyPI) |
| **Install** | pip install rustplotlib, then import rustplotlib.pyplot as plt |
| **Links** | [repository](https://github.com/thi4gon/rustplotlib) · [documentation](https://pypi.org/project/rustplotlib/) · [benchmark](https://github.com/Thi4gon/rustplotlib/blob/1dc119e233c2ffc65443656533a9f9dd7ca3b32f/README.md) |

## Verdict

The 18.7x headline is one case, a 100k-point histogram whose data is passed to matplotlib as a Python list; across the 12 cases the total is 2.4x, the 100k-point line plot is level (1.0x), and the committed CSV from another run has the histogram at 16.08x. The renderer is a from-scratch reimplementation, so the outputs are not the same images and are not compared.

**Why tier C:** First-party; the benchmark script and a results CSV are in the repository, but the hardware is only 'Apple Silicon (M-series)' and no Python, matplotlib or Rust versions or date are given.

## Use it when

- Batch jobs that render many small, simple charts to files
- You use only the common pyplot calls it implements

## Skip it when

- You need pixel-identical output to matplotlib, or its long tail of features and backends
- Your figures are dominated by large point counts, where it is level with matplotlib

## How it is fast

Figures are drawn directly with tiny-skia from Rust data structures, skipping matplotlib's Python artist tree, transforms and Agg backend; fixed per-figure overhead shrinks most, which is why small plots gain and a 100k-point line plot does not.

## What it costs

- A partial reimplementation: plots that fall outside its API surface need matplotlib
- Text and antialiasing come from a different renderer, so charts look different

## Problems with the evidence

- The histogram benchmark passes data.tolist() to both libraries, so matplotlib pays a list-to-array conversion every iteration
- Output images are not compared for equivalence
- Two published runs disagree on several ratios (README histogram 18.7x vs CSV 16.08x)

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked against matplotlib on Apple Silicon (M-series, release build). Each test runs 10 iterations, averaged:
>
> — [github.com/Thi4gon/rustplotlib/blob/1dc119e233c2ffc65443656533a9f9d…](https://github.com/Thi4gon/rustplotlib/blob/1dc119e233c2ffc65443656533a9f9dd7ca3b32f/README.md)

> | Benchmark | matplotlib | rustplotlib | Speedup | |---|---|---|---| | Line Plot (10k pts) | 0.024s | 0.005s | **4.7x** | | Scatter (5k pts) | 0.027s | 0.020s | **1.3x** | | Bar Chart (50 bars) | 0.024s | 0.004s | **5.7x** | | Histogram (100k pts) | 0.087s | 0.005s | **18.7x** | | Subplots 2x2 | 0.038s | 0.010s | **3.9x** | | Heatmap (100x100) | 0.019s | 0.005s | **3.7x** | | Large Line (100k pts)…
>
> — [github.com/Thi4gon/rustplotlib/blob/1dc119e233c2ffc65443656533a9f9d…](https://github.com/Thi4gon/rustplotlib/blob/1dc119e233c2ffc65443656533a9f9dd7ca3b32f/README.md)

> > Wins 11 out of 12 benchmarks. Up to **18.7x faster** on histogram rendering.
>
> — [github.com/Thi4gon/rustplotlib/blob/1dc119e233c2ffc65443656533a9f9d…](https://github.com/Thi4gon/rustplotlib/blob/1dc119e233c2ffc65443656533a9f9dd7ca3b32f/README.md)

> def benchmark_hist(plt, name, n_points=100000, iters=10):     """Histogram with 100k points, 50 bins."""     np.random.seed(42)     data = np.random.randn(n_points).tolist()     t0 = time.perf_counter()     for _ in range(iters):         plt.figure()         plt.hist(data, bins=50)         plt.title(f"Histogram ({n_points} points)")         plt.savefig(f"/tmp/bench_{name}_hist.png")
>
> — [github.com/Thi4gon/rustplotlib/blob/1dc119e233c2ffc65443656533a9f9d…](https://github.com/Thi4gon/rustplotlib/blob/1dc119e233c2ffc65443656533a9f9dd7ca3b32f/tests/test_benchmark.py)

> Histogram (100k pts),0.090139,0.005606,16.08
>
> — [github.com/Thi4gon/rustplotlib/blob/1dc119e233c2ffc65443656533a9f9d…](https://github.com/Thi4gon/rustplotlib/blob/1dc119e233c2ffc65443656533a9f9dd7ca3b32f/benchmark_results.csv)

</details>

# InterpN (N-dimensional interpolation, Rust with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Python bindings via PyO3)` · `MIT OR Apache-2.0` · 🟢 active

> Allocation-free N-dimensional grid interpolation; vs SciPy it is 20x to 234x faster per single point and 6x to 15x in batches for linear, but cubic falls level in 5 and 6 dimensions.

| | |
|---|---|
| **Beats** | SciPy RegularGridInterpolator (and RectBivariateSpline / numpy interp for low dimensions), with SciPy's initialization excluded from its timings |
| **Claimed result** | Blog: "up to 250x speedup over the state of the art (Scipy)", "about 10x" for cubic methods. Plot data, InterpN speedup vs SciPy for 1 to 6 dimensions (derived from page data, rounded to two decimals): linear at 1 point 29.76, 20.04, 52.29, 86.71, 144.22 and 234.35, linear at 1,000 points 10.98, 5.95, 9.85, 9.23, 12.93 and 14.75, cubic at 1 point 17.55, 19.20, 18.49, 14.67, 4.52 and 1.68, cubic at 1,000 points 7.81, 8.61, 4.27, 2.64, 0.99 and 0.77 |
| **Workload** | Evaluating regular-grid linear and cubic interpolants in 1 to 6 dimensions at 1 or 1,000 observation points per call from Python |
| **Metric** | speedup in throughput |
| **Toolchain** | Python wheels built with PGO (per the post); compiler versions not stated |
| **Last commit** | 2026-07-02 |
| **Platforms** | Python wheels for common platforms; the Rust crate is no_std and allocation-free for embedded use; MSRV 1.87 |
| **Install** | pip install interpn (or cargo add interpn) |
| **Links** | [repository](https://github.com/jlogan03/interpn) · [documentation](https://docs.rs/interpn) · [benchmark](https://github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8811d0c/docs/perf.md) |

## Verdict

The "up to 250x" is the single-point case, where SciPy's per-call overhead dominates; the plotted data has 20x to 234x for linear interpolation of one point across 1 to 6 dimensions. With 1,000 points per call, linear is 6x to 15x faster and cubic 2.6x to 8.6x faster up to 4 dimensions, and in 5 and 6 dimensions cubic is level or slower than SciPy (0.99 and 0.77).

**Why tier C:** First-party; the benchmark script (benches/bench_cpu.py) and the plot data are in the repository, but no CPU, OS or build settings are given for the published plots.

## Use it when

- You evaluate interpolants on regular or rectilinear grids at a few points per call, in loops, from Python or Rust
- You need interpolation in embedded or no_std Rust without allocation

## Skip it when

- You run cubic interpolation in 5 or more dimensions on large batches, where it measured level with or slower than SciPy
- You need SciPy's other interpolation methods or scattered-data interpolation

## How it is fast

Evaluates interpolants directly on a reference to the grid data with no setup, heap allocation or Python objects per call, using const-generic unrolled loops and FMA; SciPy's interpolators go through Python-level setup and allocation, which dominates for small calls.

## What it costs

- Fewer methods than SciPy: nearest, linear, cubic Hermite and B-spline on grids only
- Its cubic Hermite boundary conditions differ from a classic spline, so values differ slightly

## Problems with the evidence

- Peak numbers are single-point calls dominated by SciPy's Python overhead
- Results are only in plots (and their data files); the CPU and OS are not stated
- SciPy's initialization cost is excluded, which favours SciPy

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> InterpN achieves up to 250x speedup over the state of the art (Scipy) for N-dimensional interpolation.
>
> — [jlogan.dev/blog/2025/11/10/2025-11-10-interpn-fast-interpolation/](https://jlogan.dev/blog/2025/11/10/2025-11-10-interpn-fast-interpolation/)

> Similar speedups are obtained for large batch inputs, with more modest (about 10x) speedups for cubic methods.
>
> — [jlogan.dev/blog/2025/11/10/2025-11-10-interpn-fast-interpolation/](https://jlogan.dev/blog/2025/11/10/2025-11-10-interpn-fast-interpolation/)

> These benchmarks graciously exclude the cost of initialization of Scipy's methods
>
> — [jlogan.dev/blog/2025/11/10/2025-11-10-interpn-fast-interpolation/](https://jlogan.dev/blog/2025/11/10/2025-11-10-interpn-fast-interpolation/)

> "y":[29.76489652006412,20.03953984700415,52.28510244272579,86.71188531454729,144.2167500580921,234.351402402505]
>
> — [github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8…](https://github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8811d0c/docs/speedup_vs_dims_1_obs_linear.html)

> "y":[10.981292948913744,5.950134530187013,9.853266020745465,9.22725813661906,12.929713857707243,14.749836640790498]
>
> — [github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8…](https://github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8811d0c/docs/speedup_vs_dims_1000_obs_linear.html)

> "y":[17.54994095130071,19.203564262849895,18.494123160307826,14.67379922753566,4.521718523542719,1.6766324348206911]
>
> — [github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8…](https://github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8811d0c/docs/speedup_vs_dims_1_obs_cubic.html)

> "y":[7.807664309920511,8.611650924697383,4.265866865182153,2.640471224754202,0.9911153398085942,0.7732503634609049]
>
> — [github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8…](https://github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8811d0c/docs/speedup_vs_dims_1000_obs_cubic.html)

> "x":[1,2,3,4,5,6]
>
> — [github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8…](https://github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8811d0c/docs/speedup_vs_dims_1000_obs_cubic.html)

> baseline = throughputs[f"Scipy RegularGridInterpolator {kind}"]
>
> — [github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8…](https://github.com/jlogan03/interpn/blob/26574eb562ce1dd02cc70c6fc1b56ae1d8811d0c/benches/bench_cpu.py)

</details>

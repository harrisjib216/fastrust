# ddo (decision-diagram optimization framework)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Numerical optimization and LP/MILP solvers](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust (with Python bindings)` · `MIT` · 🟡 stale

> Rust decision-diagram branch-and-bound framework; independently measured at about 2x faster than DD-suite's C++ builder, whose Python twin is another 5-6x slower.

| | |
|---|---|
| **Beats** | DD-suite's C++ decision-diagram builder (and its Python twin), single-threaded on the same instances |
| **Claimed result** | Average construction-time ratio DD-suite C++ / ddo: 2.1 (exact), 2.3 (restricted), 1.8 (relaxed); DD-suite Python / C++: 5.9, 5.2, 5.7 |
| **Workload** | Building exact, restricted and relaxed decision diagrams for four combinatorial problems at maximum widths 500 to 20,000, five-minute limit per construction, one thread. |
| **Metric** | time (diagram construction) |
| **Hardware** | Two Intel Xeon E5-2630 v4 (2.20 GHz, 20 cores), 755 GB RAM |
| **OS** | Rocky Linux 9.7 |
| **Measured** | 2026-08 |
| **Last commit** | 2025-04-29 |
| **Platforms** | Any Rust target |
| **Install** | cargo add ddo |
| **Links** | [repository](https://github.com/xgillard/ddo) · [documentation](https://docs.rs/ddo) · [benchmark](https://arxiv.org/html/2608.10957v1) |

## Verdict

In an independent benchmark by the DD-suite authors, their C++ implementation took on average 2.1x (exact), 2.3x (restricted) and 1.8x (relaxed) as long as ddo to build the same diagrams, and their Python version was another 5x to 6x slower. They attribute ddo's lead to its narrower design (outgoing arcs only, built for branch-and-bound) rather than to the language.

**Why tier B:** Independent: run by the authors of the competing package, single-threaded on a named cluster node; no Rust or C++ toolchain is stated and per-instance data is in figures.

## Use it when

- Solving discrete optimization problems with DD-based branch-and-bound from Rust

## Skip it when

- You need the full diagram (incoming arcs, visualization, cut generation) that DD-suite keeps

## How it is fast

Keeps only the structures branch-and-bound needs (outgoing arcs, no incoming-arc bookkeeping) and compiles problem definitions through Rust traits.

## What it costs

- A narrower data model aimed at branch-and-bound, not general DD manipulation

## Problems with the evidence

- The gap is a design difference between the packages as much as a language one
- Python-vs-ddo ratios are not reported directly

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Python / C++ Exact 5.9 5.9 Python / C++ Restricted 5.2 5.2 Python / C++ Relaxed 5.7 5.7 C++ / ddo Exact 2.1 2.1 C++ / ddo Restricted 2.3 2.3 C++ / ddo Relaxed 1.8 1.8
>
> — [arxiv.org/html/2608.10957v1](https://arxiv.org/html/2608.10957v1)

> remaining within a small constant factor of ddo , a state-of-the-art Rust framework heavily optimized for speed
>
> — [arxiv.org/html/2608.10957v1](https://arxiv.org/html/2608.10957v1)

> In contrast, ddo solely focuses on B&B optimization, so it only includes the necessary structures to favor speed (e.g., only outgoing arcs).
>
> — [arxiv.org/html/2608.10957v1](https://arxiv.org/html/2608.10957v1)

> Each instance was solved on a single thread to enable a fair comparison across implementations.
>
> — [arxiv.org/html/2608.10957v1](https://arxiv.org/html/2608.10957v1)

> two Intel ® Xeon ® E5-2630 v4 processors
>
> — [arxiv.org/html/2608.10957v1](https://arxiv.org/html/2608.10957v1)

> running Rocky Linux 9.7
>
> — [arxiv.org/html/2608.10957v1](https://arxiv.org/html/2608.10957v1)

</details>

# algpath (certified homotopy path tracking)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer algebra](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust, with FLINT (Arb) bindings for interval arithmetic` · `GPL-3.0-or-later` · 🟢 active

> Rust certified homotopy path tracker; minutes-to-hours faster than Macaulay2's certified tracker and within a few times the step count of uncertified HomotopyContinuation.jl.

| | |
|---|---|
| **Beats** | Macaulay2's NumericalAlgebraicGeometry package (certified path tracking); HomotopyContinuation.jl as the state-of-the-art non-certified tracker |
| **Claimed result** | Total time to track all paths, algpath vs Macaulay2: dense univariate degree 30 < 0.1 s vs 18 min; katsura 11 (1024 paths) 30 s vs 30 min; katsura 16 1 h vs > 50 h; dense 2 10 0.7 s vs 158 s. HomotopyContinuation.jl (not certified): katsura 11 6.7 s, katsura 16 235 s, katsura 21 4 h vs algpath 101 h |
| **Workload** | Certified tracking of all paths of linear homotopies from total-degree or Newton start systems: dense univariate polynomials up to degree 1000, dense and structured multivariate systems, and Katsura systems with up to 2^20 paths. |
| **Metric** | time |
| **Hardware** | Intel Xeon E3-1220v3, 16 GB RAM |
| **Measured** | 2024-06 |
| **Last commit** | 2026-05-18 |
| **Platforms** | x86-64 with AVX2 only (built with -Ctarget-cpu=native) |
| **Install** | git clone, then RUSTFLAGS="-Ctarget-cpu=native" cargo build --release (builds FLINT from source) |
| **Links** | [repository](https://gitlab.inria.fr/numag/algpath) · [documentation](https://gitlab.inria.fr/numag/algpath/-/blob/main/README.md) · [benchmark](https://arxiv.org/html/2401.17973v2) |

## Verdict

Against the existing certified tracker the gap is orders of magnitude. Degree-30 univariate tracking takes under 0.1 s vs 18 min in Macaulay2; Katsura-11 takes 30 s vs 30 min; Katsura-16 takes 1 h where Macaulay2 did not finish in 50 h, and many Macaulay2 runs exceed an hour. The gain comes from the algorithm (interval Taylor models with a Hermite predictor, about 2-3x the steps of uncertified tracking) plus a SIMD Rust implementation. Non-certified HomotopyContinuation.jl remains faster on large systems (Katsura-11 in 6.7 s, Katsura-21 in 4 h vs 101 h), and algpath hits double-precision limits sooner.

**Why tier C:** First-party; the CPU is stated and the benchmark data, scripts and raw results are public, but no compiler versions or flags are listed in the paper.

## Use it when

- You need certified path tracking (monodromy, braids, Galois groups) where heuristic continuation is unsound
- Macaulay2's certified tracker is too slow for your system size

## Skip it when

- Uncertified results are acceptable: HomotopyContinuation.jl is faster on large systems
- High-degree or ill-conditioned problems beyond 64-bit floating point, where algpath reported more failures
- Machines without AVX2

## How it is fast

Interval arithmetic with order-3 Taylor models and a cubic Hermite predictor certifies much longer steps than Smale alpha-theory trackers, so it takes far fewer steps; the Taylor-model arithmetic is hand-vectorised (an order-3 product in 638 SIMD instructions) and precision is tracked to the model of what MPFI-style libraries actually provide.

## What it costs

- GPL-3.0
- x86-64 with AVX2 only; FLINT build dependencies

## Problems with the evidence

- First-party benchmark on one older Xeon
- Julia timings include first-run JIT compilation by design
- Most of the gain over Macaulay2 is algorithmic

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> dense 1 30 30 248 314 10 25 41 2.0 23 372 25 < < 0.1 830 k 3478 k 30 18 min
>
> — [arxiv.org/html/2401.17973v2](https://arxiv.org/html/2401.17973v2)

> katsura 11 2 1024 606 308 100 179 41 6.7 177 359 6.3 30 21 k 88 k 13 30 min katsura 16 2 32768 1090 548 153 303 22 235 304 1847 2.7 1 h > > 50 h katsura 21 2 1048576 1696 844 209 469 13 4 h 483 427 8798 1.4 101 h not benchmarked
>
> — [arxiv.org/html/2401.17973v2](https://arxiv.org/html/2401.17973v2)

> dense 2 10 100 1016 1280 22 74 33 2.6 53 307 9.2 0.7 33 k 301 k 28 158
>
> — [arxiv.org/html/2401.17973v2](https://arxiv.org/html/2401.17973v2)

> Table 1. Comparison of HomotopyContinuation.jl , algpath (this work) and Macaulay2 .
>
> — [arxiv.org/html/2401.17973v2](https://arxiv.org/html/2401.17973v2)

> We used a computer with an Intel Xeon E3-1220v3 CPU and 16GB of RAM.
>
> — [arxiv.org/html/2401.17973v2](https://arxiv.org/html/2401.17973v2)

> By strongly decreasing the number of steps required to track a path compared to Macaulay2 , this work is able to solve problems of a much bigger scale. The gap between certified and noncertified methods is significantly narrowed. Comparing the median number of steps performed by HC.jl and algpath on each problem suggests that, typically, the latter performs only 2 or 3 times more steps.
>
> — [arxiv.org/html/2401.17973v2](https://arxiv.org/html/2401.17973v2)

> Finally, we reach the limits of 64-bits floating-point arithmetic sooner than HomotopyContinuation.jl
>
> — [arxiv.org/html/2401.17973v2](https://arxiv.org/html/2401.17973v2)

> The benchmarking data, scripts and raw results are available at https://gitlab.inria.fr/numag/algpath-bench .
>
> — [arxiv.org/html/2401.17973v2](https://arxiv.org/html/2401.17973v2)

> This package only supports x86-64 CPUs with AVX2 extensions.
>
> — [gitlab.inria.fr/numag/algpath/-/raw/af0f7d891710f9ac097fefc7138b341…](https://gitlab.inria.fr/numag/algpath/-/raw/af0f7d891710f9ac097fefc7138b34198f4365a9/README.md)

</details>

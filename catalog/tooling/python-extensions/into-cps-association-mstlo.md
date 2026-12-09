# mstlo (online Signal Temporal Logic monitoring)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust, with Python bindings (PyO3)` · `GPL-3.0 (INTO-CPS Association Public License, GPL mode)` · 🟢 active

> Rust online STL monitor with Python bindings; per sample 10-13x faster than RTAMT's C++-backed discrete-time monitor (about 50x on an until formula) and 90-440x faster than its dense-time one.

| | |
|---|---|
| **Beats** | RTAMT, the Python library for online STL monitoring (discrete-time monitor with a C++ backend, and its pure-Python dense-time monitor) |
| **Claimed result** | Per-sample mean, delayed quantitative semantics, µs: φ1 mstlo Rust 0.155997, Python 0.24053 vs RTAMT discrete-time 3.095, dense-time 106.43; φ2 Python 0.36148 vs 4.755 and 77.328; φ3 Python 4.38294 vs 218.4. Authors' summary: 10-13x lower than RTAMT's discrete-time monitor (~50x for φ3), 90-440x lower than its dense-time monitor |
| **Workload** | Online monitoring of three synthetic STL formulas (atomic, nested globally/eventually, and until) over a streamed signal, plus incubator case-study formulas; per-sample update time averaged over 50 runs. |
| **Metric** | time per sample |
| **Hardware** | Apple MacBook M4 Pro, 24 GB RAM |
| **OS** | macOS |
| **Measured** | 2026-05 |
| **Last commit** | 2026-10-28 |
| **Platforms** | Any Rust target; Python wheels |
| **Install** | cargo add mstlo (Python: pip install mstlo-python) |
| **Links** | [repository](https://github.com/INTO-CPS-Association/mstlo) · [documentation](https://docs.rs/mstlo) · [benchmark](https://arxiv.org/html/2605.26847v3) |

## Verdict

In the mstlo paper, the Python bindings take 0.24-0.36 µs per sample on simple and nested formulas against 3.095-4.755 µs for RTAMT's discrete-time monitor (10-13x) and 77-106 µs for its dense-time monitor; on an until formula with a deep window it is 4.38 µs vs 218.4 µs (about 50x). The authors note part of the gap is RTAMT's heavier use of Python and its missing cache optimization for discrete time. The comparison covers RTAMT's only supported semantics (delayed quantitative).

**Why tier C:** First-party (the mstlo authors); the benchmark code is in the repository and the machine is stated (Apple M4 Pro), but no Rust or RTAMT version is given.

## Use it when

- You monitor STL specifications online at high sample rates, from Rust or Python
- You need eager or RoSI semantics, which RTAMT does not support

## Skip it when

- Offline batch evaluation of recorded traces, which this comparison did not cover
- GPL-3.0 is incompatible with your distribution

## How it is fast

An incremental monitor over the formula's syntax tree in which each temporal operator keeps its own cache, with Lemire's sliding-window min/max algorithm for globally and eventually, and semantics chosen by static dispatch through Rust traits; Python calls cross a thin binding layer instead of running monitor logic in Python.

## What it costs

- GPL-3.0 (or the INTO-CPS EPL modes for association members)
- RoSI semantics remains expensive on nested formulas

## Problems with the evidence

- First-party benchmark on a single laptop
- RTAMT supports only delayed quantitative semantics, so other modes have no baseline
- Part of the gap is RTAMT's Python overhead and missing cache optimization rather than the language

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> For all formulas, mstlo -python is faster than RTAMT (Mann–Whitney U, two-sided, all p ≪ 0.01 p\ll 0.01 ), with per-sample means 10 − 13 × 10{-}13\times lower ( ∼ 50 × {\sim}50\times for φ 3 \varphi_{3} ) than their discrete-time monitor and 90 − 440 × 90{-}440\times lower than their dense-time monitor
>
> — [arxiv.org/html/2605.26847v3](https://arxiv.org/html/2605.26847v3)

> This gap is not solely attributable to mstlo ’s algorithmic approach; RTAMT’s heavier reliance on Python compared to mstlo ’s shallow bindings likely contributes to the overhead.
>
> — [arxiv.org/html/2605.26847v3](https://arxiv.org/html/2605.26847v3)

> Table 1 : Per sample mean and standard deviation ( μ \mu s) for mstlo across semantics and for RTAMT’s discrete-time monitor.
>
> — [arxiv.org/html/2605.26847v3](https://arxiv.org/html/2605.26847v3)

> φ 1 \varphi_{1} Del. Quant. 0.155997 0.155997 0.002518 0.002518 0.24053495799995514 0.24053495799995514 0.006821425632750264 0.006821425632750264 0/0 3.095 3.095 0.0576 0.0576 106.43683328686168
>
> — [arxiv.org/html/2605.26847v3](https://arxiv.org/html/2605.26847v3)

> φ 2 \varphi_{2} Del. Quant. 0.286654 0.286654 0.005004 0.005004 0.3614899570000034 0.3614899570000034 0.010572753851992883 0.010572753851992883 105/686 4.755 4.755 0.1214 0.1214 77.32853562402308
>
> — [arxiv.org/html/2605.26847v3](https://arxiv.org/html/2605.26847v3)

> φ 3 \varphi_{3} Del. Quant. 4.390608 4.390608 0.051660 0.051660 4.38294979099976 4.38294979099976 0.07898938516335895 0.07898938516335895 1952/2002 218.4 218.4
>
> — [arxiv.org/html/2605.26847v3](https://arxiv.org/html/2605.26847v3)

> All benchmarks were conducted on an Apple MacBook M4 Pro (24 GB RAM), averaging over M = 50 M=50 runs per formula.
>
> — [arxiv.org/html/2605.26847v3](https://arxiv.org/html/2605.26847v3)

> mstlo (_mistletoe_) is a Rust library for online monitoring of Signal Temporal Logic (STL) specifications.
>
> — [github.com/INTO-CPS-Association/mstlo/blob/70cf48ea985bd564eef3ab8a…](https://github.com/INTO-CPS-Association/mstlo/blob/70cf48ea985bd564eef3ab8ad6d9c02ac63713c9/README.md)

</details>

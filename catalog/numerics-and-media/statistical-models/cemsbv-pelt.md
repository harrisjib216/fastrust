# pelt (Pruned Exact Linear Time changepoint detection, Rust with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Rust PELT changepoint detector, callable from Python, that runs 240-4174x faster than ruptures on the author's synthetic signals.

| | |
|---|---|
| **Beats** | ruptures' Pelt (pure Python/NumPy), the usual Python changepoint library |
| **Claimed result** | L2, 100 points 1D: 2.065 μs vs 2.820 ms ('1365.7x'); L2 10000 1D: 20.038 ms vs 11.454 s (571.6x); L1 10000 1D: 3.515 ms vs 14.674 s ('4174.3x'); smallest gap L1 100 points 2D 240.1x |
| **Workload** | Changepoint detection with penalty 10 on ruptures' pw_wavy (1D) and pw_normal (2D) signals with 10 breakpoints, 100 to 10,000 points, L1 and L2 costs |
| **Metric** | Mean time per predict call (timeit) |
| **Toolchain** | Rust 1.98+ (rust-version), Python extension built with maturin develop |
| **Measured** | 2026-08 |
| **Last commit** | 2026-10-21 |
| **Platforms** | Any Rust target; Python wheels for many platforms |
| **Install** | cargo add pelt, or pip install pelt |
| **Links** | [repository](https://github.com/cemsbv/pelt) · [documentation](https://docs.rs/pelt) · [benchmark](https://github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a5/README.md) |

## Verdict

Calling the Rust extension from Python is 240-4174x faster than ruptures' Pelt in the author's table, with the same penalty and the same defaults (jump 5, minimum segment length 2) on ruptures' own synthetic signals. Part of the gap is algorithmic rather than language: the L2 cost uses prefix sums for O(1) segment costs where ruptures slices and recomputes the variance per segment. A Rust PELT with prefix sums beating a Python loop is expected, so the direction is sound. No hardware is given, the outputs are not checked against ruptures, and the arithmetic uses relaxed floating-point operations. The crate name dates from a 2020 crate by another author; this implementation is from 2026.

**Why tier C:** First-party timeit script in the repository; no hardware, Python or ruptures version stated.

## Use it when

- You run PELT with L1 or L2 cost from Python and ruptures is the bottleneck
- Batch changepoint detection over many series

## Skip it when

- You need ruptures' other cost models (RBF, AR, linear) or other search methods (Binseg, Window, Dynp)

## How it is fast

Compiled PELT loop with pruning over candidate changepoints, and an L2 cost built from prefix sums of values and squares so each segment cost is O(1) instead of a NumPy slice and variance per call.

## What it costs

- Only L1 and L2 costs
- Uses algebraic (reassociable) float operations, so results can differ in the last bits

## Problems with the evidence

- Some of the speedup is the prefix-sum cost formulation, not Rust itself
- Breakpoints are not compared with ruptures' output in the benchmark
- No hardware or versions stated
- The crates.io name was first used in 2020 by an unrelated GPL crate (0.1.0); the current code starts at 0.3.1 in 2026

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | _L2_ | _100_ | _1D_ | 2.065 μs | 2.820 ms | **1365.7x** |
>
> — [github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a…](https://github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a5/README.md)

> | _L2_ | _10000_ | _1D_ | 20.038 ms | 11.454 s | 571.6x |
>
> — [github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a…](https://github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a5/README.md)

> | _L1_ | _100_ | _2D_ | 19.886 μs | 4.774 ms | 240.1x |
>
> — [github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a…](https://github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a5/README.md)

> | _L1_ | _10000_ | _1D_ | 3.515 ms | 14.674 s | **4174.3x** |
>
> — [github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a…](https://github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a5/README.md)

> > Like all benchmarks, take these with a grain of salt.
>
> — [github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a…](https://github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a5/README.md)

> predict(signal, penalty=10, segment_cost_function=segment)
>
> — [github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a…](https://github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a5/benches/bench_compare.py)

> Pelt(model=segment).fit_predict(signal, pen=10)
>
> — [github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a…](https://github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a5/benches/bench_compare.py)

> /// - `jump`: `5` /// - `minimum_segment_length`: `2`
>
> — [github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a…](https://github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a5/src/lib.rs)

> /// Precalculate the sum queries.
>
> — [github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a…](https://github.com/cemsbv/pelt/blob/5b45f170567736e5fc0caa7e47496c2ca3d6a8a5/src/cost/l2.rs)

</details>

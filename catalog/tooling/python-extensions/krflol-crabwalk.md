# Crabwalk (compile a typed Python subset to Rust, PyPI: crabwalk-lang)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (generated from a typed Python subset)` · `Apache-2.0` · 🟡 stale

> A Python-to-Rust function compiler whose showcase wins are a 20-thread sum against a Python loop and NumPy on 400-element arrays.

| | |
|---|---|
| **Beats** | Explicit Python loops and a NumPy implementation in the showcase scripts |
| **Claimed result** | Rayon sum 0.075s (20 threads) vs Python loop 0.590s (7.8x); logistic regression Rust 21.0ms vs NumPy 115.9ms vs Python 343.9ms (5.5x / 16.4x), 3.4–5.5x vs NumPy and 8.7–17.6x vs Python over four runs |
| **Workload** | Sum of 5,000,000 integers; 1-D logistic regression, 5,000 epochs over 400 samples |
| **Metric** | ms per warm call |
| **Toolchain** | CPython 3.11, Rust 1.97 |
| **Measured** | 2026-08-22 |
| **Last commit** | 2026-09-01 |
| **Platforms** | CPython 3.11-3.14 with a local Rust toolchain |
| **Install** | pip install crabwalk-lang |
| **Links** | [repository](https://github.com/krflol/crabwalk) · [documentation](https://pypi.org/project/crabwalk-lang/) · [benchmark](https://github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be2083f2c9/examples/showcase/README.md) |

## Verdict

The README's 7.8x is a Rust/Rayon sum on 20 threads against a single-threaded explicit Python loop. The showcase output reads 'Rust/Rayon 0.075s (20 threads) | Python 0.590s | 7.8x', and the guide says the baseline is not NumPy. The 3.4x-5.5x over NumPy comes from a single-threaded logistic-regression kernel: 5,000 gradient-descent epochs over 400 samples. The NumPy version makes several array calls per epoch on 400-element arrays, so per-call overhead dominates. That shows the cost of tiny-array NumPy, not a faster numeric kernel. Each script times one run, after compilation, and gives no hardware. The four-run range is stated in prose without raw output. Numba and Cython, the usual tools for compiling Python loops, are not compared. The authors label these figures 'local kernel measurements—not universal speed claims'.

**Why tier C:** First-party; runnable scripts and stated CPython 3.11 / Rust 1.97, but no hardware and single timed runs.

## Use it when

- You want to write a hot loop in Python syntax with real Rust types and crates

## Skip it when

- Your code is already vectorised NumPy on large arrays
- You need a compared alternative to Numba or Cython

## How it is fast

Compiles annotated Python functions to Rust, checked by rustc and called natively, with optional crates such as rayon.

## What it costs

- Needs a Rust toolchain and a cold compile on first use

## Problems with the evidence

- 7.8x is 20 threads vs one
- NumPy baseline uses 400-element arrays
- Single timed runs, no hardware

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Rust/Rayon 0.075s (20 threads) | Python 0.590s | 7.8x
>
> — [github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be208…](https://github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be2083f2c9/examples/showcase/README.md)

> The baseline is an explicit Python loop, not NumPy or another native library.
>
> — [github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be208…](https://github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be2083f2c9/examples/showcase/README.md)

> accuracy=91.5% | Rust 21.0ms | NumPy 115.9ms | Python 343.9ms speedup: 5.5x vs NumPy, 16.4x vs Python
>
> — [github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be208…](https://github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be2083f2c9/examples/showcase/README.md)

> Across four local runs, measured speedup ranged from 3.4–5.5x over the vectorized NumPy implementation and 8.7–17.6x over equivalent scalar Python loops.
>
> — [github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be208…](https://github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be2083f2c9/examples/showcase/README.md)

> The typed kernel performs 5,000 gradient-descent epochs over 400 samples
>
> — [github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be208…](https://github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be2083f2c9/examples/showcase/README.md)

> were verified against the local checkout on 2026-08-22 with CPython 3.11 and Rust 1.97.
>
> — [github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be208…](https://github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be2083f2c9/examples/showcase/README.md)

> These are local kernel measurements—not universal speed claims
>
> — [github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be208…](https://github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be2083f2c9/README.md)

> features = np.linspace(-3.0, 3.0, 400)
>
> — [github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be208…](https://github.com/krflol/crabwalk/blob/4e86721acac22e61a8ef4a2dd88a93be2083f2c9/examples/showcase/ml_mre.py)

</details>

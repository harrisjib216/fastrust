# RMath (rmath-py: parallel Rust vectors and arrays for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, Rayon)` · `MIT` · 🟢 active

> Multithreaded Rust array library for Python that beats single-threaded NumPy on large reductions but averages 1.25x over a 64-case suite, slower on 24.

| | |
|---|---|
| **Beats** | NumPy and SciPy (and Python lists for the headline rows) |
| **Claimed result** | vs Python lists: mean + std ≈690×. vs NumPy/SciPy: skewness ≈41×, std ≈7×, sum/mean ≈1.9×; element-wise faster on 44 of 45 operations at 10 million elements (geometric mean 4.2×); 64-case suite: faster on 34, slower on 24, geometric mean 1.25× |
| **Workload** | Element-wise math, reductions, statistics and linear algebra on 1M-10M float arrays |
| **Metric** | Speedup ratio over NumPy/SciPy or Python |
| **Hardware** | 2-core cloud VM; 8-thread laptop for the element-wise table |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | pip install rmath-py |
| **Links** | [repository](https://github.com/ay-developerweb/rmath) · [documentation](https://rmath-nine.vercel.app/) · [benchmark](https://github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01f9a485e2d8a/README.md#why-you-might-want-it) |

## Verdict

The headline multiples are against plain Python lists (≈690x for mean+std) or come from multithreading: the README notes NumPy's element-wise functions use one thread while rmath uses all of them, and the 44-of-45 wins (4.2x geometric mean) are at 10 million elements on an 8-thread laptop, falling to about half the operations at 10 thousand. On the broader 64-case suite on the 2-core VM it was faster on 34, tied on 6 and slower on 24, a 1.25x geometric mean, with matrix multiply at parity on a 4-core laptop. The author lists these losses openly; the result is a parallel NumPy alternative for large reductions, not a general speedup.

**Why tier C:** First-party; machines are described only as a 2-core cloud VM and an 8-thread laptop, and full results are on an external site.

## Use it when

- Large (millions of elements) statistics and reductions on multi-core machines

## Skip it when

- Small arrays, where call overhead dominates
- Memory-bound element-wise ops, sort, SVD/eigh or FFT, where NumPy was faster

## How it is fast

Reductions and element-wise kernels run in Rust across all cores with Rayon, while NumPy's element-wise ufuncs run on one thread.

## What it costs

- Separate array type; to_numpy() copies by default

## Problems with the evidence

- Most wins scale with core count against single-threaded NumPy
- Plain sum is slightly less accurate than NumPy's pairwise sum

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | `Vector` mean + std vs `statistics` | 1M floats | Python lists | **≈690×** |
>
> — [github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01…](https://github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01f9a485e2d8a/README.md)

> | Skewness | 5M floats | SciPy | **≈41×** | | Standard deviation / variance | 10M floats | NumPy | **≈7× / 4.5×** |
>
> — [github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01…](https://github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01f9a485e2d8a/README.md)

> | `sum`, `mean` | 10M floats | NumPy | **≈1.9×** |
>
> — [github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01…](https://github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01f9a485e2d8a/README.md)

> `Array` is faster than NumPy on 44 of 45 operations at 10 million elements (geometric mean 4.2×) and on 42 of 45 at 1 million, but only on about half at 10 thousand
>
> — [github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01…](https://github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01f9a485e2d8a/README.md)

> NumPy's element-wise functions use one thread and rmath uses all of them, so the lead shrinks on machines with fewer cores.
>
> — [github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01…](https://github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01f9a485e2d8a/README.md)

> Over the 64-case Vector/Array suite on the 2-core VM (measured before the 0.2.0 performance work)
>
> — [github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01…](https://github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01f9a485e2d8a/README.md)

> RMath is faster on 34 cases, ties on 6 and **slower on 24**, for a geometric-mean speed-up of 1.25× over NumPy/SciPy.
>
> — [github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01…](https://github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01f9a485e2d8a/README.md)

> **≈1.7× on the 2-core VM, parity (0.9–1.0×) on a 4-core laptop**
>
> — [github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01…](https://github.com/ay-developerweb/rmath/blob/289baf56aaf1d6ce29ac424d3ff01f9a485e2d8a/README.md)

</details>

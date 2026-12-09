# dizzle (Rust implementation of the toolz functional toolkit for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust toolz/cytoolz replacement that is about 1.2x faster than cytoolz overall, and 10x+ only on NumPy integer buffers.

| | |
|---|---|
| **Beats** | cytoolz (Cython) and toolz (pure Python) |
| **Claimed result** | Ratio dizzle/cytoolz time: frequencies on a 30k int64 buffer 52 vs 756 us (0.07x), unique on int64 buffer 36 vs 363 us (0.10x), frequencies on 30k strs 364 vs 709 us (0.51x), groupby(len) 0.66x; slower: interpose 1.49x, frequencies on 5 items 3.41x; geometric mean over 18 groups 0.81x |
| **Workload** | toolz functions (frequencies, unique, groupby, curry, sliding_window, interpose and others) on 30k-element inputs |
| **Metric** | median of mean times over 3 runs, ratio to cytoolz (lower is better) |
| **Hardware** | Apple Silicon (model not stated) |
| **OS** | macOS |
| **Toolchain** | Python 3.13 |
| **Measured** | 2026-08-27 |
| **Last commit** | 2026-08-27 |
| **Platforms** | CPython 3.13+ wheels |
| **Install** | pip install dizzle |
| **Links** | [repository](https://github.com/4thel00z/dizzle) · [documentation](https://pypi.org/project/dizzle/) · [benchmark](https://github.com/4thel00z/dizzle/blob/a33eb3356a04256d3688d2f4641ae581fda28fd8/README.md) |

## Verdict

The README publishes the losses alongside the wins: across 18 benchmark groups dizzle averages 0.81x cytoolz's time (about 1.2x faster), ties on functions that both return itertools objects, and is slower on several (interpose 1.49x, sliding_window 1.17x, tiny calls up to 3.41x). The 10-14x rows come from a zero-copy path for NumPy/array integer buffers that cytoolz does not have; on lists of Python strings or ints the gains are 1.3-2x.

**Why tier C:** First-party; pytest-benchmark suite is public, but the machine is described only as Apple Silicon with Python 3.13, median of 3 runs.

## Use it when

- Counting or deduplicating NumPy/array integer data with toolz-style functions
- Code already on cytoolz that wants a modern, maintained Rust drop-in

## Skip it when

- Lazy itertools-backed functions dominate: they tie
- Many tiny calls: fixed call overhead is higher than cytoolz's

## How it is fast

Hot eager functions keep a Rust-side hash index with one PyObject_Hash per element, use CPython fast paths and vectorcall, and read 1-D integer buffers (NumPy, array.array, bytes) zero-copy without boxing each element; large frequencies/topk calls fan out with rayon.

## What it costs

- Requires Python 3.13+

## Problems with the evidence

- Apple Silicon only; median of 3 runs
- Biggest wins rely on buffer inputs cytoolz treats as generic iterables

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> As of 2026-08-27 (Python 3.13, Apple Silicon; median mean-time of 3 runs, ratio = dizzle/cytoolz, lower is better).
>
> — [github.com/4thel00z/dizzle/blob/a33eb3356a04256d3688d2f4641ae581fda…](https://github.com/4thel00z/dizzle/blob/a33eb3356a04256d3688d2f4641ae581fda28fd8/README.md)

> putting the full 18-group suite at **0.81x**
>
> — [github.com/4thel00z/dizzle/blob/a33eb3356a04256d3688d2f4641ae581fda…](https://github.com/4thel00z/dizzle/blob/a33eb3356a04256d3688d2f4641ae581fda28fd8/README.md)

> | `frequencies` (30k int64 buffer) | 52 us | 756 us | 1164 us | **0.07x** | | `unique` (30k int64 buffer) | 36 us | 363 us | 414 us | **0.10x** | | `frequencies` (30k strs) | 364 us | 709 us | 1091 us | **0.51x** | | `curry` 3-arg chain | 5 us | 10 us | 13 us | **0.54x** | | `groupby(len)` (30k strs) | 318 us | 484 us | 494 us | **0.66x** |
>
> — [github.com/4thel00z/dizzle/blob/a33eb3356a04256d3688d2f4641ae581fda…](https://github.com/4thel00z/dizzle/blob/a33eb3356a04256d3688d2f4641ae581fda28fd8/README.md)

> | `interpose` (30k ints) | 276 us | 185 us | 717 us | 1.49x | | `last` (30k list) | 0.07 us | 0.03 us | 0.06 us | 2.65x | | `frequencies` (5 items) | 0.31 us | 0.09 us | 0.42 us | 3.41x |
>
> — [github.com/4thel00z/dizzle/blob/a33eb3356a04256d3688d2f4641ae581fda…](https://github.com/4thel00z/dizzle/blob/a33eb3356a04256d3688d2f4641ae581fda28fd8/README.md)

> | `sliding_window(3)` (30k ints) | 1329 us | 1133 us | 1228 us | 1.17x |
>
> — [github.com/4thel00z/dizzle/blob/a33eb3356a04256d3688d2f4641ae581fda…](https://github.com/4thel00z/dizzle/blob/a33eb3356a04256d3688d2f4641ae581fda28fd8/README.md)

</details>

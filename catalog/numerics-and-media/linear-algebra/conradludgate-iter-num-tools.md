# iter_num_tools (linspace and numeric range iterators)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> linspace/logspace/arange iterators for floats that beat itertools-num by about 1.8x but are level with a hand-written std map.

| | |
|---|---|
| **Beats** | itertools-num 0.1.3's linspace (from the rust-ndarray project) and a hand-written (0..=n).map(...) iterator over std |
| **Claimed result** | linspace [1.0, 3.0] x100, then map and collect: iter-num-tools 65.579 ns, hand-written std 67.762 ns, itertools-num 117.59 ns (criterion midpoints). That is 1.79x faster than itertools-num and 1.03x faster than std (derived from page data). |
| **Workload** | Generating 100 evenly spaced f64 values in [1.0, 3.0], multiplying each by 2 and collecting into a Vec |
| **Metric** | time |
| **Measured** | 2021-06 |
| **Last commit** | 2024-01-06 |
| **Platforms** | Any Rust target |
| **Install** | cargo add iter_num_tools |
| **Links** | [repository](https://github.com/conradludgate/iter-num-tools) · [documentation](https://docs.rs/iter_num_tools) · [benchmark](https://github.com/conradludgate/iter-num-tools/blob/a269da6fa5051af6a67063cdf229c74de40e6c1a/README.md) |

## Verdict

Its benchmark shows lin_space at 65.6 ns against 117.6 ns for itertools-num, but only 3% faster than the hand-written std iterator (67.8 ns), so against plain std there is no meaningful speedup; the value is the API (logspace, arange, grid spaces), not speed.

**Why tier C:** First-party criterion output in the README with the bench in the repository, but no hardware, OS or rustc version, from 2021.

## Use it when

- You want numpy-style linspace, logspace, arange or grid iterators with correct inclusive/exclusive ends

## Skip it when

- Speed is the reason: a one-line (0..n).map(|i| start + i as f64 * step) is as fast
- You already use ndarray, which has Array::linspace

## How it is fast

lin_space computes each value as start + i * step from an integer counter (no accumulated floating-point error, nothing to branch on) and implements ExactSizeIterator and TrustedLen-style size hints, so collect allocates once.

## What it costs

- A dependency for something std can express in one line

## Problems with the evidence

- The README's std version is not equivalent: it yields 101 values with step (end-start)/100 while lin_space yields 100
- Single 2021 run with no hardware stated
- itertools-num 0.1.3 is from 2018 and little used today

## Evidence

<details>
<summary>1 quote from the sources, checked 2026-12-08</summary>

> There is already a project called [`itertools-num`](https://docs.rs/itertools-num/0.1.3/itertools_num/) which has quite a few downloads but it isn't optimised for speed or flexibility.  (try this benchmark for yourself: clone the repo and run `cargo bench --bench "linspace" --all-features`)  ``` LinSpace/linspace [1.0, 3.0] x100 (iter-num-tools)                         time:   [65.311 ns 65.579 ns…
>
> — [github.com/conradludgate/iter-num-tools/blob/a269da6fa5051af6a67063…](https://github.com/conradludgate/iter-num-tools/blob/a269da6fa5051af6a67063cdf229c74de40e6c1a/README.md)

</details>

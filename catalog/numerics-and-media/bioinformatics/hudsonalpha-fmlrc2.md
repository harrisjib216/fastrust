# FMLRC2 (long-read corrector)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Rust rewrite of the FMLRC long-read corrector that matched v1's accuracy in about a third of the time on the E. coli example.

| | |
|---|---|
| **Beats** | FMLRC v1.0.0, the original C++ FM-index long-read corrector |
| **Claimed result** | E. coli example, 8 threads on an Apple M1 Pro: FMLRC2 v0.1.7 (-C 10) real time 1m14.720s vs FMLRC v1.0.0 3m38.067s, CPU time 8m15.823s vs 27m23.652s; recall 0.9830 for both. About 2.9x wall-clock and 3.3x CPU (derived from page data) |
| **Workload** | Correct the E. coli long reads from the FMLRC example against a short-read BWT |
| **Metric** | Wall-clock and CPU time (macOS time) |
| **Hardware** | MacBook Pro, Apple M1 Pro, 16 GB RAM, 8 threads |
| **OS** | macOS |
| **Measured** | 2022-04 |
| **Last commit** | 2023-03-19 |
| **Platforms** | Linux and macOS |
| **Install** | cargo install fmlrc |
| **Links** | [repository](https://github.com/HudsonAlpha/fmlrc2) · [documentation](https://docs.rs/fmlrc) · [benchmark](https://github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e74addfcd/README.md) |

## Verdict

On the E. coli example from the original FMLRC, with the same BWT and reads and 8 threads on an Apple M1 Pro, FMLRC2 v0.1.7 finished in 1m14.720s against 3m38.067s for FMLRC v1 (about 2.9x) and used 8m15.823s of CPU against 27m23.652s (about 3.3x), with identical recall and precision. Part of the gain is the 10-mer cache, which costs about 1 GB of extra memory.

**Why tier C:** First-party run on a public example dataset with hardware, thread count and parameters stated; no compiler versions and a single small genome.

## Use it when

- You correct noisy long reads with accurate short reads and FMLRC v1 is the bottleneck

## Skip it when

- Memory is tight (the -C 10 cache adds about 1 GB)
- You need a maintained tool; the repository has been quiet since 2023

## How it is fast

FMLRC2 precomputes FM-index query results for every k-mer up to a chosen length (-C, default 8) and caches them, cutting the number of BWT lookups during correction.

## What it costs

- Extra memory for the k-mer cache

## Problems with the evidence

- One small bacterial dataset on one laptop
- The faster v2 run uses -C 10, a cache v1 does not have

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> tests have shown that v2 uses approximately 50% of the run and CPU time compared to v1.
>
> — [github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e…](https://github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e74addfcd/README.md)

> All fmlrc executions were run on a Macbook Pro with Apple M1 Pro processor (8 threads/processes used) with 16 GB of RAM.
>
> — [github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e…](https://github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e74addfcd/README.md)

> | Metric | FMLRC v1.0.0 | FMLRC2 v0.1.6 (`-C 10`) | FMLRC2 v0.1.7 (`-C 10`) |
>
> — [github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e…](https://github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e74addfcd/README.md)

> | Recall | 0.9830 | 0.9830 | 0.9830 |
>
> — [github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e…](https://github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e74addfcd/README.md)

> | Real time | 3m38.067s | 1m24.219s | **1m14.720s** |
>
> — [github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e…](https://github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e74addfcd/README.md)

> | CPU time | 27m23.652s | 8m49.680s | **8m15.823s** |
>
> — [github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e…](https://github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e74addfcd/README.md)

> While not explicitly measured, FMLRC v2 does use ~1GB of extra memory due to the 10-mer cache (`-C 10`).
>
> — [github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e…](https://github.com/HudsonAlpha/fmlrc2/blob/8a4525650c096da6f3dc4744ec23d47e74addfcd/README.md)

</details>

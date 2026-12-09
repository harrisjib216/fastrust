# STLSat (Signal Temporal Logic satisfiability checker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SAT and SMT solvers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (tableau) with Z3 for the SMT and FOL engines` · `MIT` · 🟢 active

> Sound Rust tableau (plus SMT and FOL engines) for STL satisfiability; 100x faster than the Python STLTree on small requirement sets but times out on the largest ones STLTree solves.

| | |
|---|---|
| **Beats** | STLTree, the original Python tableau for bounded discrete-time STL (co-written by two of the same authors); MLTLSAT's encoding on Z3 4.15.8 for MLTL |
| **Claimed result** | STL requirement benchmarks (seconds, 120 s timeout): Car 0.0050 vs STLTree 0.5328; Irrigation 0.0404 vs 0.6774; CPS: tableau timeout vs 3.1226 (FOL encoding 0.0198); Aerospace: tableau timeout vs 8.7816 (SMT encoding 37.5802); random STL suites: tableau slightly worse than STLTree |
| **Workload** | Satisfiability of STL requirement sets from the literature plus 4,000 random STL formulas, and MLTL suites (NASA-Boeing and random), with a 120 s timeout per instance. |
| **Metric** | time (solve time per formula) |
| **Hardware** | AMD EPYC 9654, 755 GB RAM |
| **OS** | Ubuntu 24.04 |
| **Measured** | 2026-07 |
| **Last commit** | 2026-10-16 |
| **Platforms** | Linux (Docker image provided) |
| **Install** | Build from source with cargo, or use the Dockerfile |
| **Links** | [repository](https://github.com/ZamponiMarco/stlsat) · [benchmark](https://arxiv.org/html/2607.21081v2) |

## Verdict

On the small requirement benchmarks the Rust tableau answers in milliseconds where the Python STLTree takes about half a second (Car: 0.0050 s against 0.5328 s), but it times out at 120 s on the two largest (CPS and Aerospace), which STLTree answers in 3.1226 s and 8.7816 s, and on the random STL suites the authors report it slightly worse than STLTree. STLSat's own FOL and SMT encodings rescue the large cases, and STLTree's speed partly comes from an unsound jump rule.

**Why tier C:** First-party; the server is stated and a replication package exists, but no toolchain is given and the baseline is the authors' earlier tool.

## Use it when

- Checking consistency of small to medium STL requirement sets, where you also want witness signals and unsat cores

## Skip it when

- Large-horizon formulas where the tableau alone times out; run the portfolio instead

## How it is fast

A compiled tableau with a sound interval-jumping rule, run as a portfolio with SMT and first-order encodings so the first engine to finish answers.

## What it costs

- The sound jump rule applies in fewer cases than STLTree's unsound one

## Problems with the evidence

- First-party; the baseline is the authors' own earlier Python tool
- STLTree is unsound on nested temporal operators, so its times are for a weaker procedure

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> we include STLTree [ 32 ] , the original Python implementation of [ 31 ]
>
> — [arxiv.org/html/2607.21081v2](https://arxiv.org/html/2607.21081v2)

> 0.5328 0.0238 0.0212 0.0114 0.0050
>
> — [arxiv.org/html/2607.21081v2](https://arxiv.org/html/2607.21081v2)

> 0.6774 0.0306 TO 0.0698 0.0404
>
> — [arxiv.org/html/2607.21081v2](https://arxiv.org/html/2607.21081v2)

> 3.1226 TO 0.0198 TO TO
>
> — [arxiv.org/html/2607.21081v2](https://arxiv.org/html/2607.21081v2)

> 8.7816 37.5802 TO TO TO
>
> — [arxiv.org/html/2607.21081v2](https://arxiv.org/html/2607.21081v2)

> STLSat outperforms STLTree in some benchmarks, but times out in the largest ones; on the other hand, the FOL encoding quickly solves CPS, and the SMT encoding solves Aerospace without timing out.
>
> — [arxiv.org/html/2607.21081v2](https://arxiv.org/html/2607.21081v2)

> tableau performs slightly worse than STLTree
>
> — [arxiv.org/html/2607.21081v2](https://arxiv.org/html/2607.21081v2)

> with a 120 s timeout
>
> — [arxiv.org/html/2607.21081v2](https://arxiv.org/html/2607.21081v2)

> We ran all experiments on a server equipped with an AMD EPYC 9654 CPU and 755 GB of RAM running Ubuntu 24.04.
>
> — [arxiv.org/html/2607.21081v2](https://arxiv.org/html/2607.21081v2)

</details>

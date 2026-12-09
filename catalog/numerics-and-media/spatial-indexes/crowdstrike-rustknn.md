# RustKNN (cover trees for exact k-nearest-neighbor search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Spatial indexes](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust cover-tree k-NN from a NeurIPS 2026 study; beats mlpack throughout and the C++ reference 1.6-3.7x on the largest sets, but a kd-tree (kiddo) is 50x faster at 32 dimensions.

| | |
|---|---|
| **Beats** | mlpack 4.7.1 cover tree (single- and dual-tree) and the original C++ cover tree of Beygelzimer et al.; also the kiddo kd-tree crate |
| **Claimed result** | All-nearest-neighbor, k=1, ms (RustKNN dual/single vs C++ reference, mlpack single/dual): corel 4.96k/2.93k vs 4.69k, 25.1k/52k; covtype 13.6k/102k vs 13k, 68.9k/80.9k; mnist 673k/381k vs 1.40m, 4.86m/3.85m. RustKNN wins on optdigits, corel and mnist by 1.7x, 1.6x and 3.7x; at k=10 by 1.9x, 2.2x and 3.6x. kiddo kd-tree vs RustKNN single-tree: corel 59.1 vs 3,248 ms; mnist 8.31m vs 334,487 ms |
| **Workload** | Exact all-nearest-neighbor search (k=1 and k=10, Euclidean) on 12 UCI/MNIST datasets from 150 to 581,012 points and 4 to 784 dimensions, tree construction included; one pinned core per job, medians over 20 Slurm allocations. |
| **Metric** | time |
| **Hardware** | 2x Intel Xeon Platinum 8490H (Sapphire Rapids, 1.90 GHz, no turbo), 2 TB RAM; one physical core per job |
| **OS** | Ubuntu 22.04 LTS (Linux 5.15) |
| **Toolchain** | rustc 1.94.1 --release, LTO, codegen-units=1; C++ baselines with g++ 11.4.0 -O3 |
| **Measured** | 2026-10 |
| **Last commit** | 2026-10-08 |
| **Platforms** | Any Rust target (parallel construction with Rayon) |
| **Install** | Add as a git dependency (rustknn 0.1.0) |
| **Links** | [repository](https://github.com/CrowdStrike/RustKNN) · [benchmark](https://arxiv.org/html/2610.16940v1) |

## Verdict

In its NeurIPS 2026 paper, RustKNN beats the C++ cover trees only on the largest datasets: at k=1 the 2014 C++ reference has the lowest median on 9 of 12 datasets, and RustKNN wins on optdigits, corel and mnist by 1.7x, 1.6x and 3.7x; at k=10 it wins the three largest by 1.9x-3.6x. mlpack was slower than both throughout (e.g. 52k ms dual-tree vs 2.93k ms on corel). But a kd-tree is far faster below a few dozen dimensions: kiddo finished corel in 59.1 ms against 3,248 ms for RustKNN's single-tree cover tree. Cover trees only pay off at high dimension (mnist, d=784), where the kd-tree was 12x slower.

**Why tier A:** Public code; the paper states the CPU, OS, rustc 1.94.1 with LTO and codegen-units=1, the g++ flags for the C++ baselines, and reports medians with bootstrap confidence intervals over 20 allocations. Written by the RustKNN authors.

## Use it when

- Exact k-NN on high-dimensional data (hundreds of dimensions) with large n, where kd-trees degrade
- You need to compare cover-tree variants and query modes in one codebase

## Skip it when

- Low or moderate dimension (under about 50): kiddo or another kd-tree was one to two orders of magnitude faster
- Small datasets (n under 20,000), where the 2014 C++ reference won
- Approximate search is acceptable: HNSW-style indexes are far faster

## How it is fast

Simplified cover trees repacked into a contiguous depth-first array for cache locality, a choice of dual-tree, single-tree or batch single-tree queries, and early-exit distance computation, which the paper finds is the only micro-optimization with a consistent effect (1.31x at d=54, 1.49x at d=784).

## What it costs

- Research-oriented 0.1.0 crate, not published as a general-purpose library
- The best query mode must be chosen per workload: the wrong one cost up to 7.5x

## Problems with the evidence

- Written by the RustKNN authors, whose point is that implementation details change rankings; the best query mode changes with k and dataset
- Runs shared L3 and memory bandwidth with other jobs on busy nodes, which widened confidence intervals on the large datasets

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> RustKNN single-tree search wins on optdigits, corel, and mnist, by 1.7 × 1.7\times , 1.6 × 1.6\times , and 3.7 × 3.7\times over the C++ reference. At k = 10 k{=}10 (Appendix Table 10 ) the C++ reference still wins every dataset with n ≤ 20,000 n\leq 20{,}000 , but RustKNN dual-tree search wins the three largest, by 1.9 × 1.9\times on corel, 2.2 × 2.2\times on covtype, and 3.6 × 3.6\times on mnist …
>
> — [arxiv.org/html/2610.16940v1](https://arxiv.org/html/2610.16940v1)

> At k = 1 k{=}1 , the C++ reference has the lowest median on 9 of 12 datasets
>
> — [arxiv.org/html/2610.16940v1](https://arxiv.org/html/2610.16940v1)

> corel 32 4.96K [4.88, 5.17] 2.93K [2.69, 2.96] 17.2K [17.1, 17.4] 4.69K [4.31, 4.86] 25.1K [20.9, 25.2] 52K [40.7, 52.2] covtype 54 13.6K [12, 14.3] 102K [88.8, 103] 54.8K [45.6, 57.7] 13K [11.8, 13.2] 68.9K [62, 70.3] 80.9K [72.6, 89] mnist 784 673K [584, 705] 381K [307, 460] 2.34M [2.06, 3.09] 1.40M [1.15, 1.83] 4.86M [3.85, 5.89] 3.85M [3.25, 4.54]
>
> — [arxiv.org/html/2610.16940v1](https://arxiv.org/html/2610.16940v1)

> RustKNN C++ mlpack mlpack Dataset d d Dual Single Batch Ref Single Dual
>
> — [arxiv.org/html/2610.16940v1](https://arxiv.org/html/2610.16940v1)

> Same codebase Independent Dataset d d KD-tree CT single CT dual kiddo pendigits 16 71.9 171 199 7.77 [6.27, 9.80] corel 32 254 3,248 5,702 59.1 [55.3, 70.8] covtype 54 4,465 100,590 13,722 12,846 [12,777, 12,943] mnist 784 4.09M 334,487 628,683 8.31M [8.29M, 8.34M]
>
> — [arxiv.org/html/2610.16940v1](https://arxiv.org/html/2610.16940v1)

> Each compute node contains two Intel Xeon Platinum 8490H processors (Sapphire Rapids, 60 cores per socket, two hardware threads per core, 112.5 MiB of L3 per socket, maximum clock 1.90 GHz, i.e., no turbo boost) with 2 TB of RAM, running Ubuntu 22.04 LTS (Linux 5.15).
>
> — [arxiv.org/html/2610.16940v1](https://arxiv.org/html/2610.16940v1)

> The Rust implementation is compiled with rustc 1.94.1 (stable, 2026-03-25) using --release with LTO enabled and codegen-units=1 . The reference C++ cover tree of Beygelzimer et al. [7] is compiled with g++ 11.4.0 ( -O3 -ffast-math -funroll-loops ). mlpack 4.7.1 [ 15 ] is compiled with g++ 11.4.0 ( -std=c++17 -O3 -DNDEBUG ).
>
> — [arxiv.org/html/2610.16940v1](https://arxiv.org/html/2610.16940v1)

> choosing the wrong query mode can cost up to a 7.5 × 7.5\times factor in runtime
>
> — [arxiv.org/html/2610.16940v1](https://arxiv.org/html/2610.16940v1)

> Cover trees for exact K-nearest-neighbor search in Rust.
>
> — [github.com/CrowdStrike/RustKNN/blob/0b766281eb0cb74110863ec01d424d7…](https://github.com/CrowdStrike/RustKNN/blob/0b766281eb0cb74110863ec01d424d7f52474631/README.md)

</details>

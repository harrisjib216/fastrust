# necsim-rust / rustcoalescence (parallel neutral biodiversity simulation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust (nightly), with CUDA and MPI backends` · `MIT OR Apache-2.0` · 🟡 stale

> Rust rewrite of the necsim biodiversity simulator; the plain port is only slightly ahead of C++ necsim, and the 48-hours-to-1-hour gains come from new event-skipping and parallel algorithms.

| | |
|---|---|
| **Beats** | necsim, the single-threaded C++ coalescence simulator by Thompson et al. (with pycoalescence/rcoalescence) |
| **Claimed result** | necsim takes more than 48 hours for 10^8 individuals at speciation probability 10^-6 vs one hour for the SkippingGillespie algorithm; necsim 16 hours for 10^7 individuals vs a few hours for 7.1·10^10 individuals on an HPC batch system; like-for-like port (Classical) ranks just above the original necsim (chart only) |
| **Workload** | Spatially explicit neutral coalescence simulations on subsamples of the Madingley fg0size12 landscape map with varying individual counts J and speciation probabilities ν, single-machine and partitioned (MPI or isolated batch jobs). |
| **Metric** | time |
| **Hardware** | Event-generation tests: Intel Xeon E5-1620 v2 (4 cores, 8 threads), 16 GB RAM, NVIDIA GTX 1080; scaling tests: an HPC system (details not in the quoted text) |
| **OS** | Linux |
| **Toolchain** | Rust nightly (rust-toolchain file), CUDA 11.2 |
| **Measured** | 2021-08 |
| **Last commit** | 2024-06-03 |
| **Platforms** | Linux x86_64 (nightly toolchain); optional CUDA GPU and MPI |
| **Install** | cargo install from the repository (rustcoalescence binary; nightly toolchain pinned) |
| **Links** | [repository](https://github.com/juntyr/necsim-rust) · [benchmark](https://arxiv.org/html/2108.05815v1) |

## Verdict

This 2021 MEng thesis reimplements necsim in Rust and adds new algorithms. In the like-for-like single-machine scaling test, the direct port of necsim's algorithm ('Classical') ranks just ahead of the original necsim, behind the new Independent and SkippingGillespie algorithms (Figure 8.10). The Rust rewrite alone gives no large gain. The striking numbers come from algorithmic changes and parallel or HPC execution. One example: necsim takes more than 48 hours for 10^8 individuals at ν=10^-6, against one hour for SkippingGillespie. Another: 16 hours for 10^7 individuals in necsim, while a 7.1·10^10-individual model takes a few hours across an HPC batch system. Those are not same-hardware or same-algorithm comparisons.

**Why tier C:** First-party thesis with the code public, but the headline comparisons mix algorithms and hardware (single machine vs HPC partitions); the like-for-like data is chart-only.

## Use it when

- Very large neutral biodiversity simulations that need to be partitioned across machines or GPUs

## Skip it when

- Standard necsim-sized runs where the C++ tool and its Python/R interfaces are enough: the direct port was only marginally faster
- You need a stable toolchain: it requires nightly Rust

## How it is fast

New algorithms rather than the port: an event-skipping Gillespie variant, and an 'Independent' algorithm that simulates each individual with its own primeable RNG so partitions need no communication, running on CPU threads, MPI, isolated batch jobs or CUDA.

## What it costs

- Approximate parallel strategies (averaging SkippingGillespie) trade exactness for speed

## Problems with the evidence

- 2021 master's thesis; code last updated in 2024
- Headline comparisons change algorithm and hardware at the same time
- The like-for-like comparison is chart-only

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> While necsim takes more than 48 hours to simulate 10 8 10^{8} individuals for ν = 10 − 6 \nu=10^{-6} , the SkippingGillespie algorithm takes only one hour.
>
> — [arxiv.org/html/2108.05815v1](https://arxiv.org/html/2108.05815v1)

> 7.1 ⋅ 10 10 7.1\cdot 10^{10} individuals on an HPC batch system
>
> — [arxiv.org/html/2108.05815v1](https://arxiv.org/html/2108.05815v1)

> the SkippingGillespie algorithm takes only one hour. We can now even simulate
>
> — [arxiv.org/html/2108.05815v1](https://arxiv.org/html/2108.05815v1)

> The starting point for this project was the single-threaded sequential necsim library. While necsim takes 16 hours to simulate
>
> — [arxiv.org/html/2108.05815v1](https://arxiv.org/html/2108.05815v1)

> individuals on an HPC batch system ( 8.6 ).
>
> — [arxiv.org/html/2108.05815v1](https://arxiv.org/html/2108.05815v1)

> On the CPU, the Independent algorithm is the second fastest, while the Classical algorithm, the original necsim simulation, and the Gillespie algorithm come in third to fifth, respectively.
>
> — [arxiv.org/html/2108.05815v1](https://arxiv.org/html/2108.05815v1)

> All tests were performed on a machine with 16GB of RAM and an Intel(R) Xeon(R) CPU E5-1620 v2 @ 3.70GHz processor, which has four cores with two threads each.
>
> — [arxiv.org/html/2108.05815v1](https://arxiv.org/html/2108.05815v1)

</details>

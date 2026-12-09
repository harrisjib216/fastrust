# rip_shuffle (in-place sequential and parallel shuffling)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟡 stale

> In-place shuffles; sequential 1.5-4x faster than rand's shuffle on large slices, parallel up to 142x Fisher-Yates on 64 cores in its 2023 paper.

| | |
|---|---|
| **Beats** | rand's SliceRandom::shuffle (Fisher-Yates) and a naive Fisher-Yates, plus C++ std::shuffle and libstdc++'s parallel ScatterShuffle |
| **Claimed result** | rand::shuffle slowest on every machine at 10 GiB; sequential IpScShuf more than 3 times faster than Fisher-Yates beyond cache (128 parallel instances); README: 1.5 to 4 times faster than rand's shuffle; parallel PIpScShuf 142 times faster than Fisher-Yates on 100 GiB (self speedup 32.2) |
| **Workload** | Shuffling arrays of 64-bit integers from KiB to hundreds of GiB with the Pcg64Mcg generator, single instances and 128 concurrent independent instances; strong scaling up to 128 threads; a cross-machine comparison at 10 GiB. |
| **Metric** | throughput (elements per second) |
| **Hardware** | AMD EPYC 7702P (64 cores/128 threads), 512 GB RAM; cross-machine comparison from a Raspberry Pi 4B to dual-socket servers |
| **OS** | Ubuntu 20.04.5 |
| **Toolchain** | rustc 1.68.0-nightly (92c1937a9), cargo --release without machine-specific flags; gcc-10 -O3 for C++ |
| **Measured** | 2023-02 |
| **Last commit** | 2023-10-28 |
| **Platforms** | Any Rust target; parallel variant uses Rayon |
| **Install** | cargo add rip_shuffle |
| **Links** | [repository](https://github.com/manpen/rip_shuffle) · [documentation](https://docs.rs/rip_shuffle) · [benchmark](https://arxiv.org/html/2302.03317v1) |

## Verdict

The paper (an engineering study with public code) finds rand::shuffle the slowest contender on every machine tested, from a Raspberry Pi to dual-socket servers, at 10 GiB inputs. The sequential IpScShuf is more than 3x faster than Fisher-Yates variants on inputs beyond cache when 128 instances run side by side, and the README puts the single-instance gain at 1.5-4x. The parallel version reaches 142x Fisher-Yates on a 100 GiB instance using a 64-core EPYC, which is a parallel-vs-sequential comparison. Below about 1 MiB everything performs the same. The measurements date from early 2023 against the rand release of that time, whose slowdown on large inputs the authors trace to a small-range optimization.

**Why tier A:** First-party, but the paper states the CPU, RAM, OS, exact rustc nightly and release-build flags, and the code and raw data are published.

## Use it when

- Shuffling slices much larger than the CPU cache
- Generating large random permutations in parallel without allocating a copy

## Skip it when

- Small slices (below about 1 MiB), where all algorithms perform the same
- GPL-3.0 is incompatible with your project

## How it is fast

Instead of Fisher-Yates' random swaps across the whole array (one cache miss per element), ScatterShuffle first scatters items into a few buckets with sequential writes, then shuffles buckets recursively until they fit in cache; the in-place variant does this without extra memory, and the parallel version splits buckets across Rayon tasks.

## What it costs

- Parallel variant needs a Send + Sync SeedableRng, not thread_rng
- Produces a different (still uniform) permutation sequence than rand for the same seed

## Problems with the evidence

- First-party, February 2023, against the rand version of that time
- The 142x figure compares 64-core parallel against sequential Fisher-Yates
- Crate unchanged since October 2023

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> To accommodate most systems, we selected an instance size of 10 GiB with the exception of the Raspberry PI 4B which features only 4 GiB of main memory.
>
> — [arxiv.org/html/2302.03317v1](https://arxiv.org/html/2302.03317v1)

> In all cases rand::shuffle is the slowest contender, IpScShuf the fastest sequential implementation, and PIpScShuf the overall fastest solution.
>
> — [arxiv.org/html/2302.03317v1](https://arxiv.org/html/2302.03317v1)

> all algorithms exhibit roughly the same performance for instances below 1 MiB (the CPU has 256 MiB L3 cache that is now shared among 128 threads). For larger instances, IpScShuf variants are more than 3 times faster than the FY variants.
>
> — [arxiv.org/html/2302.03317v1](https://arxiv.org/html/2302.03317v1)

> The self speedup is larger (e.g., 32.2 for the 100 GiB), indicating a good scalability that is somewhat offset by the additional overhead of the parallel implementation. For the same instance, PIpScShuf is 142 times faster than Fisher-Yates Shuffle .
>
> — [arxiv.org/html/2302.03317v1](https://arxiv.org/html/2302.03317v1)

> The pronounced slowdown of the de facto standard Rust shuffle ( rand::shuffle ) is caused by a recent optimization for small ranges.
>
> — [arxiv.org/html/2302.03317v1](https://arxiv.org/html/2302.03317v1)

> Measurements are collected on a machine with an AMD EPYC 7702P processor with 64 cores and 128 hardware threads, 512 GB RAM, running Ubuntu 20.04.5 , rustc 1.68.0-nightly (92c1937a9) and gcc-10 . We use standard release builds ( cargo --release , g++ -O3 ) without machine-specific optimizations.
>
> — [arxiv.org/html/2302.03317v1](https://arxiv.org/html/2302.03317v1)

> At time of writing, the default sequential implementation is 1.5 to 4 times faster than `rand::shuffling`.
>
> — [github.com/manpen/rip_shuffle/blob/b6c461dd9dd735a95cb58e6baf04b034…](https://github.com/manpen/rip_shuffle/blob/b6c461dd9dd735a95cb58e6baf04b034edf93f93/README.md)

</details>

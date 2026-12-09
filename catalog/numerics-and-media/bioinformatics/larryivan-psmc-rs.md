# psmc-rs (PSMC demographic inference)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust reimplementation of Heng Li's PSMC that fits the same curves about 14x faster on one thread and uses a fraction of C psmc's memory.

| | |
|---|---|
| **Beats** | Heng Li's C psmc 0.6.5 |
| **Claimed result** | 3 Gb simulated genome, 25 EM iterations: 317 s on 1 thread, 22.5 s on 16 and 11.5 s on 30 vs 4,456 s for C psmc (14.1, 198 and 386 times as fast); 36 MB vs 1,062 MB peak memory. Laptop: Papuan chr1 15.4 s vs 322 s, HLhydTec1 30.3 s (1 thread) and 6.5 s (8) vs 595 s |
| **Workload** | 25 EM iterations of PSMC (-N25 -t15 -r5 -p "4+25*2+4+6") on simulated genomes of 100 Mb chromosomes; real genomes on a laptop |
| **Metric** | Wall time (median) and peak resident memory |
| **Hardware** | AMD EPYC 7702 cluster nodes (exclusive); Apple M1 Pro laptop |
| **OS** | Linux; macOS |
| **Toolchain** | C psmc built by gcc -O3 -march=x86-64-v3 on the cluster; Rust 1.97.1 release builds on the laptop (C psmc 0.6.5 at -O1 there) |
| **Last commit** | 2026-11-23 |
| **Platforms** | x86-64 (AVX2/FMA kernels picked at run time) and aarch64 (NEON) |
| **Install** | cargo install psmc-rs |
| **Links** | [repository](https://github.com/larryivan/psmc-rs) · [documentation](https://docs.rs/psmc-rs) · [benchmark](https://github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c398f0594/docs/validation.md) |

## Verdict

A controlled cluster experiment (exclusive EPYC 7702 nodes, 5 repeats, C psmc built with -O3 -march=x86-64-v3) gives 317 s against 4,456 s on one thread, 14.1x, and a laptop table repeats the order of magnitude against the stock build. Much of the gain is algorithmic (rank-one transition sums, an O(states) E-step) rather than the language, and the multithreaded figures only apply to genomes with many sequences.

**Why tier A:** Public experiment scripts, compiler flags for both programs, named CPUs and Rust version for the laptop runs; first-party.

## Use it when

- You run PSMC on many genomes or with bootstraps
- You are memory-limited: C psmc needs about 1 GB per run

## Skip it when

- You need byte-identical .psmc files from C psmc: results agree within 0.15% but are not identical
- Your genome is one long sequence and you hoped threads would help: each sequence runs on one thread

## How it is fast

Exploits the rank-one structure of PSMC's transition matrix so each E-step row costs O(states) instead of O(states^2), keeps a small cache of forward rows instead of full matrices, uses runtime-dispatched AVX2/FMA or NEON kernels, and fits separate sequences on separate threads.

## What it costs

- Results differ from C psmc in the last digits

## Problems with the evidence

- The speedup is largely algorithmic rather than from the language
- The laptop table compares against C psmc built at -O1 on a machine shared with other work
- First-party benchmark

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> C psmc built by gcc with `-O3 -march=x86-64-v3`.
>
> — [github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c3…](https://github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c398f0594/docs/validation.md)

> 5 repeats on four nodes, 25 EM iterations of `-N25 -t15 -r5 -p "4+25*2+4+6"` on simulated genomes of 100 Mb chromosomes,
>
> — [github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c3…](https://github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c398f0594/docs/validation.md)

> On 3000 Mb (30 chromosomes) psmc-rs took a median 317 s on 1 thread,   22.5 s on 16 and 11.5 s on 30, against 4,456 s for C psmc: 14.1, 198 and   386 times as fast (13.9 to 14.2 times on 1 thread at every size).
>
> — [github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c3…](https://github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c398f0594/docs/validation.md)

> It peaked at 36 MB of resident memory on 1 thread and 148 MB on 30, C   psmc at 1,062 MB.
>
> — [github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c3…](https://github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c398f0594/docs/validation.md)

> Apple M1 Pro (8 cores, 16 GB, macOS 27, Rust 1.97.1, release builds)
>
> — [github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c3…](https://github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c398f0594/docs/performance.md)

> | Papuan chr1: 1 sequence, 2.49 M bins | 20 | 1 | 15.4 s, 19 MB | 322 s, 2.63 GB |
>
> — [github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c3…](https://github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c398f0594/docs/performance.md)

> | HLhydTec1: 34 sequences, 18.5 M bins | 5 | 1 | 30.3 s, 50 MB | 595 s, 3.41 GB | | | 5 | 8 | 6.5 s, 98 MB | |
>
> — [github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c3…](https://github.com/larryivan/psmc-rs/blob/0c58232acb0990436c8b5b59b0bb625c398f0594/docs/performance.md)

</details>

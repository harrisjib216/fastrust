# elfmalloc (allocators-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🔴 abandoned

> A 2017 pure-Rust multi-threaded malloc charted against jemalloc and ptmalloc2 under WSL; chart-only results, and it no longer builds on any current compiler.

| | |
|---|---|
| **Beats** | glibc ptmalloc2 (the Linux system allocator, glibc 2.19) and a dev build of jemalloc from August 2017, loaded with LD_PRELOAD; llalloc and rpmalloc also charted |
| **Claimed result** | No figures in text: charts of throughput as a multiple of ptmalloc2 show elfmalloc with the highest throughput on threadtest except at 32 threads (where jemalloc is slightly ahead), ahead on shbench at higher core counts, and highest on producer-consumer, at 1 to 32 threads on 2 Xeon E5-2620v4 CPUs under WSL |
| **Workload** | threadtest and shbench from the scalloc paper's artifact (small objects of 64 bytes or less and medium objects of a few KB) and rpmalloc-benchmark configured as a producer-consumer workload, at 1, 2, 4, 8, 16, 24 and 32 threads; throughput and memory consumption. |
| **Metric** | throughput (multiple of ptmalloc2) and memory |
| **Hardware** | 16-core, 32-thread workstation with 2 Xeon E5-2620v4 CPUs |
| **OS** | Windows Subsystem for Linux |
| **Toolchain** | nightly Rust of 2017; not otherwise stated |
| **Measured** | 2017-09 |
| **Last commit** | 2020-04-03 |
| **Platforms** | 64-bit Linux (Mac support incomplete); nightly Rust only |
| **Install** | elfmalloc 0.1.0 on crates.io (2017); does not build on current nightlies |
| **Links** | [repository](https://github.com/ezrosent/allocators-rs) · [documentation](https://docs.rs/elfmalloc) · [benchmark](https://github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a15ec3a618f64/info/elfmalloc-performance.md) |

## Verdict

The 2017 charts do show elfmalloc at or near the top in threadtest, shbench and a producer-consumer test, usually at a cost in memory, but every result is a chart with no numbers, run under WSL, and the crate is an early alpha that has not been touched since 2020. It depends on nightly feature gates (alloc, const_fn, const_size_of and others) that have since been removed, so it no longer builds with any current compiler.

**Why tier D:** Throughput and memory are given only as PNG charts (multiples of ptmalloc2); the hardware and the scalloc artifact used are described, but no figures are in text.

## Use it when

- Studying allocator design: the repository's slab, bagpipe and bootstrapping allocators are documented

## Skip it when

- You need an allocator for a real program: it does not compile on current Rust; use the system allocator, mimalloc or jemalloc (tikv-jemallocator)
- Memory footprint matters: the authors note noticeably higher memory use on threadtest and producer-consumer

## How it is fast

Size-class slabs fed by per-thread caches (a 'magazine' front end), with a concurrent bag data structure (bagpipe) for passing freed memory between threads, so most allocations and frees touch only thread-local state.

## What it costs

- Higher memory use than jemalloc in several workloads
- Nightly-only and alpha quality even when it was maintained

## Problems with the evidence

- All results are charts; no numbers are published in text
- Run under WSL (Windows Subsystem for Linux) on a 2017 jemalloc dev build and glibc 2.19's ptmalloc2
- The authors note they were still tuning parameters and checking that settings were fair to each allocator's thread-local cache sizes
- Last commit April 2020; the crate needs removed nightly feature gates such as #![feature(alloc)] and #![feature(const_fn)]

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> These benchmarks were conducted on a 16-core 32-thread workstation with 2 Xeon E5-2620v4 CPUs on the WSL. We benchmark these workloads at 1, 2, 4, 8, 16, 24, and 32 threads.
>
> — [github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a…](https://github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a15ec3a618f64/info/elfmalloc-performance.md)

> In order to make the graphs at all readable, we express throughput in terms of a multiple over the performance of `ptmalloc2`, which is consistently the slowest allocator.
>
> — [github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a…](https://github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a15ec3a618f64/info/elfmalloc-performance.md)

> Threadtest shows `elfmalloc` having the highest throughput (except for 32 threads, where it is a bit behind `jemalloc`), at the cost of a noticeable increase in memory usage.
>
> — [github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a…](https://github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a15ec3a618f64/info/elfmalloc-performance.md)

> For `shbench`, `elfmalloc` out-performs all competition in terms of both memory and throughput for higher core-counts, though it lags behind `llalloc` early on.
>
> — [github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a…](https://github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a15ec3a618f64/info/elfmalloc-performance.md)

> Like threadtest, `elfmalloc` has the highest throughput in this workload at the cost of increased memory consumption.
>
> — [github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a…](https://github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a15ec3a618f64/info/elfmalloc-performance.md)

> We pulled a dev     version of this allocator in early August 2017.
>
> — [github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a…](https://github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a15ec3a618f64/info/elfmalloc-performance.md)

> These     numbers represent performance for ptmalloc version 2.19; the default     present from the version of glibc in use.
>
> — [github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a…](https://github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a15ec3a618f64/info/elfmalloc-performance.md)

> We are also still investigating the different benchmark settings in use to ensure that all settings are fair wrt different allocators' thread-local cache sizes.
>
> — [github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a…](https://github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a15ec3a618f64/info/elfmalloc-performance.md)

> elfmalloc is currently in early alpha.
>
> — [github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a…](https://github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a15ec3a618f64/elfmalloc/README.md)

> #![feature(alloc)] #![feature(allocator_api)]
>
> — [github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a…](https://github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a15ec3a618f64/elfmalloc/src/lib.rs)

> #![feature(const_fn)] #![feature(const_size_of)]
>
> — [github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a…](https://github.com/ezrosent/allocators-rs/blob/1c3e85821bc5ce2870d46275698a15ec3a618f64/elfmalloc/src/lib.rs)

> Announcing elfmalloc, a pure Rust allocator that's competitive on performance with jemalloc
>
> — [users.rust-lang.org/t/announcing-elfmalloc-a-pure-rust-allocator-th…](https://users.rust-lang.org/t/announcing-elfmalloc-a-pure-rust-allocator-thats-competitive-on-performance-with-jemalloc/12693)

</details>

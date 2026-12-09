# genswap (generation-tracked cached reads over ArcSwap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Per-reader cached Arc with a generation counter on top of ArcSwap; its 5-1600x is measured against load_full(), not against ArcSwap's own Cache, which does the same thing.

| | |
|---|---|
| **Beats** | arc-swap 1.7's ArcSwap::load_full(), which returns an owned Arc and bumps its reference count on every read |
| **Claimed result** | Single thread: CachedReader hit 0.72 ns vs load_full 4.2 ns (5.8x faster); 8 threads 0.40 ns vs 619 ns (1548x faster). BENCHMARK_RESULTS.md: arcswap_load 2.99 ns; 90% hit rate 5.65 ns vs 4.13 ns (ArcSwap 1.4x faster); 0% hit rate 54.0 ns vs 4.13 ns (ArcSwap 13x faster); 99.9% hit rate 5.4x faster |
| **Workload** | Reading a shared Arc-wrapped value from 1-8 threads with varying update frequency |
| **Metric** | ns per read (Criterion) |
| **Hardware** | Unstated Mac |
| **OS** | macOS (Darwin 25.0.0) |
| **Toolchain** | Rust 1.85+, Criterion 0.5, arc-swap 1.7 |
| **Last commit** | 2026-01-18 |
| **Platforms** | Any Rust target with atomics |
| **Install** | cargo add genswap |
| **Links** | [repository](https://github.com/temporalxyz/genswap) · [documentation](https://docs.rs/genswap) · [benchmark](https://github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bdb316c6f4f/BENCHMARK_RESULTS.md) |

## Verdict

The 5.8x single-thread and 1548x 8-thread figures are against ArcSwap::load_full(), the most expensive way to read an ArcSwap. ArcSwap::load() was measured at 2.99 ns single-threaded (so genswap's cache hit is about 4.1x faster, derived from page data) but was never run multi-threaded, and arc-swap already ships arc_swap::Cache, a per-thread cached handle that 'only cheaply revalidates' and whose docs report 10-25x under read-heavy load; genswap does not compare against it. Its own table also shows it 1.4x slower than load_full at 90% hit rate and 13x slower when every read misses.

**Why tier C:** First-party Criterion benches are in the repository, but the machine is given only as macOS (Darwin 25.0.0) with no CPU, and the strongest competitor in the same crate is left out.

## Use it when

- Read-mostly shared configuration where you already hand out per-thread handles

## Skip it when

- You use arc-swap already: try arc_swap::Cache or plain load() guards first
- Values that update often: below about 99% hit rate it was slower than load_full

## How it is fast

Each reader keeps its own Arc clone and a generation number; a read is one atomic load and compare, so there is no reference-count traffic and no cache-line contention until the value is replaced.

## What it costs

- Each cached reader keeps the old value alive until it next checks the generation

## Problems with the evidence

- Baseline is load_full(), not load() or arc_swap::Cache
- No multi-threaded numbers for ArcSwap::load()
- No CPU model; single release

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> - **5.8x faster** than `ArcSwap::load_full()` on cache hits - **0.72ns per read** vs 4.2ns for `load_full()`
>
> — [github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bd…](https://github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bdb316c6f4f/README.md)

> - **1548x faster** than `ArcSwap::load_full()` - **0.40ns per read** vs 619ns for `load_full()`
>
> — [github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bd…](https://github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bdb316c6f4f/README.md)

> **Test Environment:** macOS (Darwin 25.0.0), Rust 1.85+, Criterion 0.5
>
> — [github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bd…](https://github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bdb316c6f4f/BENCHMARK_RESULTS.md)

> | **cached_reader_hit** | **0.721 ns** | **5.7x faster** | | arcswap_load | 2.99 ns | 1.4x faster |
>
> — [github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bd…](https://github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bdb316c6f4f/BENCHMARK_RESULTS.md)

> | Every 1 op | 0% | 54.0 ns | 4.13 ns | ArcSwap 13x faster | | Every 10 ops | 90% | 5.65 ns | 4.13 ns | ArcSwap 1.4x faster |
>
> — [github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bd…](https://github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bdb316c6f4f/BENCHMARK_RESULTS.md)

> | Every 1000 ops | 99.9% | 0.764 ns | 4.11 ns | **GenSwap 5.4x faster** |
>
> — [github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bd…](https://github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bdb316c6f4f/BENCHMARK_RESULTS.md)

> - **ArcSwap:** Every `load_full()` does atomic refcount increment/decrement → cache line ping-pong between cores
>
> — [github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bd…](https://github.com/temporalxyz/genswap/blob/2932232569ef375b3e67b4a80ec28bdb316c6f4f/BENCHMARK_RESULTS.md)

> Upon request it only cheaply revalidates it is up to date. If it is, access is significantly faster.
>
> — [docs.rs/arc-swap/1.7.1/arc_swap/cache/struct.Cache.html](https://docs.rs/arc-swap/1.7.1/arc_swap/cache/struct.Cache.html)

> Under a read-heavy loads, the measured speedup are 10-25 times, depending on the architecture.
>
> — [docs.rs/arc-swap/1.7.1/arc_swap/cache/struct.Cache.html](https://docs.rs/arc-swap/1.7.1/arc_swap/cache/struct.Cache.html)

</details>

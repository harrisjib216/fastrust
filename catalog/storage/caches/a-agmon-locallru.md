# local_lru (thread-local LRU cache, against moka)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [In-memory caches](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Per-thread LRU cache claimed 'nearly twice as fast as moka', but each thread has a private cache while moka shares one; chart only.

| | |
|---|---|
| **Beats** | moka, a shared concurrent cache, accessed from the same 10 threads |
| **Claimed result** | 'nearly twice as fast as Moka' at 1 million iterations per thread x 10 threads; Moka faster below 'around 250,000 iterations per thread' |
| **Workload** | 10 threads each doing N random get-or-insert operations over 10,000 key-value pairs, N from 1K to 1M |
| **Metric** | total time (chart) |
| **Last commit** | 2025-02-06 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add local_lru |
| **Links** | [repository](https://github.com/a-agmon/LocalLRU) · [documentation](https://docs.rs/local_lru) · [benchmark](https://github.com/a-agmon/LocalLRU/blob/9c30bafbc686141731d047e601b028da75f6ba8b/README.md) |

## Verdict

The README says local_lru becomes 'nearly twice as fast as Moka' at 1 million iterations per thread on 10 threads, but the evidence is a chart with no numbers or published harness, and the two sides do different jobs: local_lru gives every thread its own private cache (an item inserted on one thread is invisible to the others), while moka is one cache shared by all threads. Avoiding cross-thread coordination by not sharing is the whole difference, so the comparison says little about which is faster for a shared cache. By the author's own chart, moka is faster below about 250,000 iterations per thread.

**Why tier D:** First-party chart only; no table, hardware or benchmark code is published.

## Use it when

- Per-thread memoisation where duplicating entries across threads is acceptable

## Skip it when

- You need one cache shared by all threads, which is what moka provides
- Memory is tight: each thread holds its own copy

## How it is fast

Keeps a separate LRU (HashMap plus linked list in Rc/RefCell) in thread-local storage, so lookups never take locks or touch shared memory.

## What it costs

- Hit rate drops with more threads because entries are not shared

## Problems with the evidence

- Chart only, no numbers or harness
- Compares a private per-thread cache with a shared cache
- Moka faster at lower iteration counts

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Using thread-local storage means that each thread has its own cache, and the cache is not shared between threads. This means that a cache item that is added to the cache using one thread will not be accessible to other threads.
>
> — [github.com/a-agmon/LocalLRU/blob/9c30bafbc686141731d047e601b028da75…](https://github.com/a-agmon/LocalLRU/blob/9c30bafbc686141731d047e601b028da75f6ba8b/README.md)

> I created 10,000 key-value pairs, and then I measured the time it took for 10 threads to run N iterations, where each iteration consists of randomly picking a key-value pair and then either getting the value from the cache or adding the value to the cache if it doesn't exist.
>
> — [github.com/a-agmon/LocalLRU/blob/9c30bafbc686141731d047e601b028da75…](https://github.com/a-agmon/LocalLRU/blob/9c30bafbc686141731d047e601b028da75f6ba8b/README.md)

> As shown in the results, Moka initially outperforms local_lru until around 250,000 iterations per thread. Beyond that point, local_lru becomes faster, and by the time iterations reach 1 million per thread (totaling 10 million), local_lru is nearly twice as fast as Moka.
>
> — [github.com/a-agmon/LocalLRU/blob/9c30bafbc686141731d047e601b028da75…](https://github.com/a-agmon/LocalLRU/blob/9c30bafbc686141731d047e601b028da75f6ba8b/README.md)

</details>

# fast-counter (sharded concurrent counter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Atomics and concurrent counters](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Sharded atomic counter; 59x faster than a single AtomicIsize when 16 threads increment it at once, no faster with one thread.

| | |
|---|---|
| **Beats** | A single AtomicIsize incremented with fetch_add(1, Relaxed) from every thread |
| **Claimed result** | 1024 * 1024 increments spread over a rayon pool, single atomic vs fast-counter: 1 thread 1.5311 ms vs 1.5795 ms; 2 threads 8.3089 ms vs 824.81 us; 8 threads 10.131 ms vs 242.92 us; 16 threads 12.393 ms vs 210.24 us; the docs call it nearly 60x faster with 16 cores. At 16 threads that is 59x, and 0.97x at 1 thread (derived from page data). |
| **Workload** | rayon par_iter over 1024 * 1024 items, each doing one counter add, with thread pools of 1 to 16 threads; the sum is read once at the end |
| **Metric** | time per batch and throughput (criterion) |
| **Toolchain** | criterion; release profile with lto = "fat", codegen-units = 1 (rustc version not stated) |
| **Measured** | 2022-11 |
| **Last commit** | 2023-08-29 |
| **Platforms** | Any Rust target with std threads |
| **Install** | cargo add fast-counter |
| **Links** | [repository](https://github.com/jackthomson2/fast-counter) · [documentation](https://docs.rs/fast-counter) · [benchmark](https://github.com/jackthomson2/fast-counter/blob/88b2e438b60c102b640fe7bb8ef82fe012f6e30a/README.md) |

## Verdict

With 16 threads hammering one counter, the sharded counter took 210.24 us vs 12.393 ms for a single atomic, the 'nearly 60x' the docs claim; at 1 thread the two are equal. The cost moves to sum(), which reads every shard.

**Why tier C:** First-party criterion bench in the repo (with fat LTO and codegen-units=1 in the release profile); no CPU, OS or rustc version stated.

## Use it when

- Many threads update the same statistic (request counts, bytes processed) and reads are rare
- You see cache-line contention on a hot atomic counter in a profile

## Skip it when

- Updates come from one or two threads, or you read the total often: sum() walks every shard
- You need an exact snapshot consistent with other state at a point in time

## How it is fast

The count is split across cache-padded atomic cells (rounded up to a power of two); each thread adds to its own cell, so cores stop fighting over one cache line, and sum() adds the cells up.

## What it costs

- Memory grows with the shard count, each shard cache-padded
- sum() is O(shards) and not a linearizable snapshot

## Problems with the evidence

- Synthetic worst case: every iteration does nothing but increment the shared counter
- No hardware or toolchain given; results from November 2022
- Unmaintained since 2023

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> This approach appears to scale well to a higher number of cores as shown here compared to a single atomic number which is being updated:  ``` atomic_counter/1        time:   [1.5215 ms 1.5311 ms 1.5414 ms]                         thrpt:  [680.28 Melem/s 684.86 Melem/s 689.19 Melem/s]  atomic_counter/2        time:   [8.1665 ms 8.3089 ms 8.4518 ms]                         thrpt:  [124.07 Melem/s 12…
>
> — [github.com/jackthomson2/fast-counter/blob/88b2e438b60c102b640fe7bb8…](https://github.com/jackthomson2/fast-counter/blob/88b2e438b60c102b640fe7bb8ef82fe012f6e30a/README.md)

> fast_counter_stable/1   time:   [1.5678 ms 1.5795 ms 1.5913 ms]                         thrpt:  [658.92 Melem/s 663.88 Melem/s 668.81 Melem/s]  fast_counter_stable/2   time:   [820.95 us 824.81 us 828.56 us]                         thrpt:  [1.2655 Gelem/s 1.2713 Gelem/s 1.2773 Gelem/s]  fast_counter_stable/4   time:   [429.10 us 430.62 us 432.17 us]                         thrpt:  [2.4263 Gelem/s …
>
> — [github.com/jackthomson2/fast-counter/blob/88b2e438b60c102b640fe7bb8…](https://github.com/jackthomson2/fast-counter/blob/88b2e438b60c102b640fe7bb8ef82fe012f6e30a/README.md)

> machine with 16 cores attempting to update the value it can be nearly 60x faster
>
> — [github.com/jackthomson2/fast-counter/blob/88b2e438b60c102b640fe7bb8…](https://github.com/jackthomson2/fast-counter/blob/88b2e438b60c102b640fe7bb8ef82fe012f6e30a/src/lib.rs)

> const ITER: isize = 1024 * 1024;
>
> — [github.com/jackthomson2/fast-counter/blob/88b2e438b60c102b640fe7bb8…](https://github.com/jackthomson2/fast-counter/blob/88b2e438b60c102b640fe7bb8ef82fe012f6e30a/benches/incrementer.rs)

> lto = "fat"
>
> — [github.com/jackthomson2/fast-counter/blob/88b2e438b60c102b640fe7bb8…](https://github.com/jackthomson2/fast-counter/blob/88b2e438b60c102b640fe7bb8ef82fe012f6e30a/Cargo.toml)

</details>

# fast-ordered-buffer (ordered stream buffering, against futures' buffered)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Async combinators](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Order-preserving alternative to futures' buffered that avoids head-of-line stalls, 1.3-1.55x faster wall time on uneven futures at the cost of unbounded buffering.

| | |
|---|---|
| **Beats** | futures::StreamExt::buffered (with buffer_unordered as the unordered lower bound) |
| **Claimed result** | Random 0-5 ms futures, MacBook Pro M2: 10k items, concurrency 50: fast_ordered_buffer 755ms vs buffered 1169ms (buffer_unordered 734ms); 1k items, concurrency 10: 399ms vs 514ms (366ms) |
| **Workload** | Collecting a stream of 1k or 10k futures that each sleep a random 0-5 ms, with order preserved |
| **Metric** | mean wall time (Criterion) |
| **Hardware** | MacBook Pro M2 |
| **OS** | macOS |
| **Measured** | 2025-03 |
| **Last commit** | 2025-03-17 |
| **Platforms** | Any async runtime |
| **Install** | cargo add fast-ordered-buffer |
| **Links** | [repository](https://github.com/JosiahBull/fast-ordered-buffer) · [documentation](https://docs.rs/fast-ordered-buffer) · [benchmark](https://github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf4a73c42e7fabd175603a/README.md) |

## Verdict

With futures that sleep a random 0-5 ms, collecting 10k results at concurrency 50 took 755 ms against 1169 ms for buffered, and 1k at concurrency 10 took 399 ms against 514 ms (1.55x and 1.29x, derived from page data), close to buffer_unordered (734 and 366 ms). The win comes from a semantic change, not faster polling: buffered counts finished-but-not-yet-yielded results against its limit, so one slow future stalls new work, while this crate parks finished results in an unbounded heap and keeps the limit for in-flight futures only.

**Why tier C:** First-party Criterion bench in the repository comparing all three adapters on a Tokio runtime, hardware named; the workload is timer sleeps, so it measures scheduling, not CPU cost.

## Use it when

- Ordered fan-out over futures with very uneven latencies (HTTP requests, RPCs) where buffered leaves capacity idle

## Skip it when

- You need backpressure or bounded memory: finished results are buffered without limit
- Order does not matter: buffer_unordered is as fast

## How it is fast

Runs up to n futures in a FuturesUnordered and puts results that finish out of order into a priority queue keyed by sequence number, so a slow head-of-line future does not stop new futures from starting.

## What it costs

- Unbounded memory for results waiting behind a slow future

## Problems with the evidence

- Synthetic sleep-based workload on one machine
- Version 0.1.0, single release

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | `fast_ordered_buffer` | 755ms                                 | 399ms                                | | `unordered_buffer`    | 734ms                                 | 366ms                                | | `buffer`              | 1169ms                                | 514ms                                |
>
> — [github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf…](https://github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf4a73c42e7fabd175603a/README.md)

> - 10k Random Futures (Concurrency = 50) - 1k Random Futures (Concurrency = 10)
>
> — [github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf…](https://github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf4a73c42e7fabd175603a/README.md)

> All benchmarks taken on a Macbook Pro M2, standard YMMV disclaimer applies.
>
> — [github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf…](https://github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf4a73c42e7fabd175603a/README.md)

> In the case of `.buffered` it will wait for a slow future to complete to retain ordering - even if there are more futures waiting to be spawned concurrently.
>
> — [github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf…](https://github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf4a73c42e7fabd175603a/README.md)

> This crate does not provide any form of backpressure
>
> — [github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf…](https://github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf4a73c42e7fabd175603a/README.md)

> let delay = rng.random_range(0..=max_delay_ms);
>
> — [github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf…](https://github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf4a73c42e7fabd175603a/benches/fast_ordered_buffer_bench.rs)

> let stream = stream_of_random_delayed_futures(items, 5);
>
> — [github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf…](https://github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf4a73c42e7fabd175603a/benches/fast_ordered_buffer_bench.rs)

> this.pending_release.push(Pending { id, output });
>
> — [github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf…](https://github.com/JosiahBull/fast-ordered-buffer/blob/1a5788f71db26d2715cf4a73c42e7fabd175603a/src/lib.rs)

</details>

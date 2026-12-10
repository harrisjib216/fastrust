# lfqueue (SCQ/LSCQ lock-free queues)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Concurrent and work-stealing queues](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Rust implementation of Nikolaev's SCQ and LSCQ lock-free MPMC queues; beats Mutex<VecDeque> under heavy contention in its own table but trails crossbeam-queue there.

| | |
|---|---|
| **Beats** | Mutex<VecDeque> from std; crossbeam-queue 0.3 SegQueue and ArrayQueue and lockfree 0.5.1 are the other columns |
| **Claimed result** | Time, 100 threads each enqueuing then dequeuing 10000 items (t=100,o=10000): lfqueue UnboundedQueue 144.09ms vs Mutex<VecDequeue> 234.65ms and crossbeam SegQueue 41.886ms; bounded at capacity 32, lfqueue AllocBoundedQueue 114.89ms and ConstBoundedQueue 129.34 ms vs crossbeam ArrayQueue 99.484ms (unbounded: about 1.6x faster than the mutex, 3.4x slower than SegQueue) (ratios derived from page data). Lighter loads are close: t=1,o=100 lfqueue 99.721µs to 107.90µs vs Mutex<VecDequeue> 100.49µs. |
| **Workload** | benches/syncqueue.rs: t threads (1, 10 or 100) each enqueue o integers (100 or 10000) and then dequeue o, timed including thread spawn and join; bounded queues silently drop items when full. |
| **Metric** | time |
| **Measured** | 2025-06 |
| **Last commit** | 2025-08-03 |
| **Platforms** | All targets with the needed atomics; no_std option |
| **Install** | cargo add lfqueue |
| **Links** | [repository](https://github.com/DiscordJim/lfqueue) · [documentation](https://docs.rs/lfqueue) · [benchmark](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md) |

## Verdict

In the author's table the unbounded queue is 1.6x faster than Mutex<VecDeque> with 100 threads doing 10000 operations each and within noise of it at lighter loads, but crossbeam's SegQueue is 3.4x faster than lfqueue on that same heaviest test, and crossbeam's ArrayQueue beats lfqueue's bounded queues there too. Most rows are dominated by spawning up to 100 threads per iteration.

**Why tier C:** First-party README table with the criterion benchmark code in the repository; no CPU, OS or rustc version is given.

## Use it when

- A Mutex<VecDeque> work queue shared by many threads shows lock contention and you want a no_std-capable drop-in
- You want a bounded MPMC queue with a capacity fixed at compile time

## Skip it when

- crossbeam-queue is already available: SegQueue and ArrayQueue were faster at the heaviest load in lfqueue's own table
- Light or moderate contention, where the table shows no clear gain over Mutex<VecDeque>
- Capacities that are not a power of two, which the bounded queues do not support

## How it is fast

A bounded queue is two SCQ index rings, one of free slots and one of filled slots, so threads claim slots with fetch-and-add on ring positions rather than compare-and-swap loops on a shared node. The unbounded LSCQ links such bounded rings together and only allocates when a ring fills.

## What it costs

- Bounded sizes must be powers of two.
- The unbounded queue needs a per-thread handle for the fast path and allocates new segments as it grows.

## Problems with the evidence

- First-party benchmark with no hardware, OS or toolchain stated.
- Each timed iteration spawns and joins up to 100 threads, which dominates the 100-operation rows.
- Bounded queues ignore failed enqueues, so at o=10000 with capacity 32 most items are dropped; only the unbounded queue, SegQueue and Mutex<VecDeque> rows move all the items. The README labels AllocBoundedQueue as capacity 32, but the benchmark code creates it with 1024.
- A young crate (first release June 2025) built on a recent algorithm; it is tested with loom, fuzzing and Miri, and the README says the loom tests are not exhaustive.
- The author of the competing nure-queue crate benchmarked lfqueue's AllocBoundedQueue (a vendored 0.8 copy with a one-line compile fix) against crossbeam-queue ArrayQueue and Mutex<VecDeque> in September 2026 with criterion on Linux (CPU not stated), passing 100k u64 values through a 1024-slot queue: lfqueue was the fastest of the four with 4 producers and 4 consumers (10.666 ms against 13.631 ms for ArrayQueue and 17.821 ms for the mutex), but with one producer and one consumer it was 6x slower than ArrayQueue (7.930 ms against 1.308 ms) and barely ahead of the mutex; the same README says lfqueue 0.5.1 and 0.8.1 do not compile on current toolchains.

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-10</summary>

> very fast performance characteristics under high & low contentions.
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md)

> | lfqueue | `ConstBoundedQueue` (32) | t=1,o=100 | 99.721µs |
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md)

> | lfqueue | `ConstBoundedQueue` (32) | t=100,o=10000 | 129.34 ms |
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md)

> | lfqueue | `AllocBoundedQueue` (32) | t=100,o=10000 | 114.89ms |
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md)

> | lfqueue | `UnboundedQueue` (seg=1024) | t=1,o=100 |  107.90µs |
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md)

> | lfqueue | `UnboundedQueue` (seg=1024) | t=100,o=10000 | 144.09ms |
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md)

> | crossbeam | `SegQueue` | t=100,o=10000 | 41.886ms |
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md)

> | crossbeam | `ArrayQueue` (32) | t=100,o=10000 | 99.484ms |
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md)

> | std | `Mutex<VecDequeue>` | t=1,o=100 | 100.49µs |
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md)

> | std | `Mutex<VecDequeue>` | t=100,o=10000 | 234.65ms |
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md)

> pub const PARAM_CONFIGS: &[(usize, usize)] = &[(1, 100), (10, 100), (100, 100), (100, 10000)];
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/benches/syncqueue.rs)

> || Arc::new(AllocBoundedQueue::new(1024)),
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/benches/syncqueue.rs)

> let _ = queue.enqueue(item);
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/benches/syncqueue.rs)

> 100k `u64` messages, capacity 1024, Criterion, release, Linux numbers (Windows runs consistent within run-to-run noise).
>
> — [github.com/AxellGS/nure-queue/blob/cb1dc1036cce7df48c5d1a6953777519…](https://github.com/AxellGS/nure-queue/blob/cb1dc1036cce7df48c5d1a69537775194e70004d/README.md)

> | spsc FIFO | 1.334 ms · 75.0 Melem/s | 1.308 ms · 76.5 Melem/s | 7.930 ms · 12.6 Melem/s | 8.676 ms · 11.5 Melem/s | | mpmc 4p4c | 11.382 ms · 8.79 Melem/s | 13.631 ms · 7.34 Melem/s | 10.666 ms · 9.38 Melem/s | 17.821 ms · 5.61 Melem/s |
>
> — [github.com/AxellGS/nure-queue/blob/cb1dc1036cce7df48c5d1a6953777519…](https://github.com/AxellGS/nure-queue/blob/cb1dc1036cce7df48c5d1a69537775194e70004d/README.md)

> `lfqueue` 0.5.1/0.8.1 does not compile on current toolchains (dead const-generic alias); benches use a vendored copy with a 1-line compile fix under `third-party/`, wired via `[patch.crates-io]` — algorithm code untouched.
>
> — [github.com/AxellGS/nure-queue/blob/cb1dc1036cce7df48c5d1a6953777519…](https://github.com/AxellGS/nure-queue/blob/cb1dc1036cce7df48c5d1a69537775194e70004d/README.md)

> //! - `crossbeam-queue` `ArrayQueue` (Vyukov, heap on construction) //! - `lfqueue` `AllocBoundedQueue` (SCQ paper, heap segments;
>
> — [github.com/AxellGS/nure-queue/blob/cb1dc1036cce7df48c5d1a6953777519…](https://github.com/AxellGS/nure-queue/blob/cb1dc1036cce7df48c5d1a69537775194e70004d/benches/mpmc.rs)

</details>

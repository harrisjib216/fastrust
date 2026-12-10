# futures-buffered (FuturesUnorderedBounded and friends)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Async combinators](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Fixed-capacity FuturesUnordered with one allocation instead of one per future; 4 vs 1,024,004 allocator calls, but only 1.07x faster on its timer test.

| | |
|---|---|
| **Beats** | futures::stream::FuturesUnordered, BufferUnordered and future::join_all (futures-util 0.3.30 in the July 2024 run), on a single-threaded Tokio 1.39.1 runtime |
| **Claimed result** | README, 65536 100us timers with 256 concurrent jobs: FuturesUnorderedBounded 364.7 ms mean (339.9 to 380.6) vs futures::FuturesUnordered 391.4 ms (377.4 to 406.3). Older crate docs: 367.54 vs 422.21 ms; growable crate::FuturesUnordered 414.69 vs 414.47 ms; BufferUnordered 365.59 vs 422.57 ms; join_all of 256 timers 2.6616 vs 3.3904 ms. Memory, 512000 Ready<i32> futures: 4 vs 1,024,004 alloc/dealloc calls and 8.28 KB vs 40.96 MB allocated; growable FuturesUnordered 9 calls and 15840 B; join_all of 256 ready futures 6 vs 512 calls, 10312 B vs 26744 B. Speed ratios 1.07x (README), 1.15x, 1.00x, 1.16x and 1.27x (ratios derived from page data). |
| **Workload** | Timer test: 65,536 futures that each sleep 100 µs on tokio::time::sleep, run through the set with 256 in flight at a time on a current-thread Tokio runtime, refilling as each completes; join_all variant with 256 timers. Memory test: 512,000 Ready<i32> futures through the set with 256 in flight, counting allocator calls and bytes. |
| **Metric** | time (divan, min/mean/max; criterion in older docs); allocator calls and bytes |
| **Toolchain** | divan 0.1.14, futures-util 0.3.30, tokio 1.39.1 (README run, July 2024); rustc not stated |
| **Measured** | 2024-07-25 |
| **Last commit** | 2026-11-05 |
| **Platforms** | All Rust targets; no_std with alloc; runtime-agnostic |
| **Install** | cargo add futures-buffered |
| **Links** | [repository](https://github.com/conradludgate/futures-buffered) · [documentation](https://docs.rs/futures-buffered) · [benchmark](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/README.md) |

## Verdict

The memory claim holds: on 512,000 ready futures the bounded set made 4 allocator calls against 1,024,004 for futures' FuturesUnordered. The speed gain is small. The README's July 2024 run has the bounded set 1.07x faster than FuturesUnordered, with overlapping min-max ranges. The 1.15x in the crate docs is from 2022, and the growable FuturesUnordered matched futures' speed exactly (414.69 vs 414.47 ms). The timer benchmark mostly measures Tokio's millisecond timer, not queue overhead.

**Why tier C:** First-party results; the divan benchmark code for the timer test is in the repository and the Cargo.lock of the July 2024 run pins the dependencies, but no CPU, OS or rustc version is given, and the allocation benchmark's code is not in the repository.

## Use it when

- Long-running loops that push and complete many futures with a fixed concurrency limit, where per-future allocations add up
- Memory- or allocator-constrained services, or no_std targets with alloc, that need a FuturesUnordered-style set

## Skip it when

- You expect a large speedup: the README run showed 1.07x with overlapping ranges, and the growable variant matched futures exactly
- The concurrency limit is unknown: the bounded set panics on push when full (try_push returns the future instead)
- You only join a few futures once; allocations are not your bottleneck

## How it is fast

futures' FuturesUnordered allocates a reference-counted task node for every pushed future, which holds the future and serves as its waker. FuturesUnorderedBounded instead stores futures in a pinned slot array allocated once at a fixed capacity, and gives each slot a waker that points into one shared allocation of slot indexes, so waking pushes an index onto an intrusive MPSC queue and only woken slots are polled. The growable FuturesUnordered chains bounded sets of increasing capacity, and join_all and the buffered stream adapters are built on the same primitive.

## What it costs

- Fixed capacity for FuturesUnorderedBounded: pushing into a full set panics.
- Substantial unsafe code: a hand-laid-out shared waker list, raw wakers and a pinned slot map.
- Wakeups take a spin lock in the shared waker list.

## Problems with the evidence

- First-party results without CPU, OS or rustc version; the only outside run is by a competing crate (see below).
- The timer test sleeps 100 µs per future, but Tokio's sleep has millisecond granularity, so most of each run is waiting on timers and the queue's own overhead is a small part of the total.
- The README's speed numbers (July 2024) and the crate docs' numbers (from late 2022 and early 2023, still shown on docs.rs) disagree: 1.07x vs 1.15x, and the docs still call the gain significant while the README calls it small.
- The 512,000 Ready<i32> allocation test is not in the repository's benchmark file, which only uses timers.
- The author of the competing slotpoller crate timed futures-buffered 0.2.12 against futures' FuturesUnordered in a February 2026 release (criterion, Intel i7-10710U, Debian 11, single-threaded smol runtime, pools of futures sleeping for random durations): FuturesUnorderedBounded finished 1.01x faster with 32 futures (193.12 against 195.08 µs) and 1.07x faster with 256 (519.95 against 558.76 µs) (derived from page data), in line with the README's small speed gain; slotpoller was faster than both.

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-10</summary>

> Running 65536 100us timers with 256 concurrent jobs in a single threaded tokio runtime:
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/README.md)

> FuturesUnorderedBounded    [339.9 ms  364.7 ms  380.6 ms] futures::FuturesUnordered  [377.4 ms  391.4 ms  406.3 ms]                            [min         mean         max]
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/README.md)

> Running 512000 `Ready<i32>` futures with 256 concurrent jobs.
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/README.md)

> futures::FuturesUnordered     count:    1,024,004     alloc:    40.96 MB     dealloc:  40.96 MB
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/README.md)

> FuturesUnorderedBounded     count:    4     alloc:    8.28 KB     dealloc:  8.28 KB
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/README.md)

> As you can see, `FuturesUnorderedBounded` massively reduces you memory overhead while providing a small performance gain.
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/README.md)

> //! FuturesUnordered         time:   [420.47 ms 422.21 ms 423.99 ms] //! FuturesUnorderedBounded  time:   [366.02 ms 367.54 ms 369.05 ms]
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/src/lib.rs)

> As you can see, `FuturesUnorderedBounded` massively reduces you memory overhead while providing a significant performance gain.
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/src/lib.rs)

> /// futures::FuturesUnordered time:   [412.52 ms 414.47 ms 416.41 ms] /// crate::FuturesUnordered   time:   [412.96 ms 414.69 ms 416.65 ms]
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/src/futures_unordered.rs)

> /// crate::FuturesUnordered ///     count:    9 ///     alloc:    15840 B
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/src/futures_unordered.rs)

> /// futures::stream::BufferUnordered    time:   [420.33 ms 422.57 ms 424.83 ms]     /// futures_buffered::BufferUnordered   time:   [363.39 ms 365.59 ms 367.78 ms]
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/src/buffered/unordered.rs)

> /// futures::future::join_all   time:   [3.3207 ms 3.3904 ms 3.4552 ms] /// futures_buffered::join_all  time:   [2.6058 ms 2.6616 ms 2.7189 ms]
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/src/join_all.rs)

> /// futures::future::join_all ///     count:    512 ///     alloc:    26744 B ///     dealloc:  26744 B /// /// futures_buffered::join_all ///     count:    6 ///     alloc:    10312 B
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/src/join_all.rs)

> tokio::time::sleep(Duration::from_micros(100)).await
>
> — [github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd…](https://github.com/conradludgate/futures-buffered/blob/aba6155e4c672f6787cd6720860f8dab076d0055/benches/batch.rs)

> name = "futures-util" version = "0.3.30"
>
> — [github.com/conradludgate/futures-buffered/blob/2384ae2170edfa32a0bf…](https://github.com/conradludgate/futures-buffered/blob/2384ae2170edfa32a0bf4b2ba116bcfce39dbae7/Cargo.lock)

> name = "tokio" version = "1.39.1"
>
> — [github.com/conradludgate/futures-buffered/blob/2384ae2170edfa32a0bf…](https://github.com/conradludgate/futures-buffered/blob/2384ae2170edfa32a0bf4b2ba116bcfce39dbae7/Cargo.lock)

> name = "divan" version = "0.1.14"
>
> — [github.com/conradludgate/futures-buffered/blob/2384ae2170edfa32a0bf…](https://github.com/conradludgate/futures-buffered/blob/2384ae2170edfa32a0bf4b2ba116bcfce39dbae7/Cargo.lock)

> Sleep operates at millisecond granularity and should not be used for tasks that require high-resolution timers.
>
> — [docs.rs/tokio/latest/tokio/time/fn.sleep.html](https://docs.rs/tokio/latest/tokio/time/fn.sleep.html)

> I ran these tests on a Debian 11-based OS after a fresh boot on Intel i7-10710U (12) @ 4.700GHz, with 16GB of DDR4 RAM, using wall power.
>
> — [docs.rs/crate/slotpoller/0.2.1/source/performance.md](https://docs.rs/crate/slotpoller/0.2.1/source/performance.md)

> Each future sleeps for a short sequence of randomly generated durations.
>
> — [docs.rs/crate/slotpoller/0.2.1/source/performance.md](https://docs.rs/crate/slotpoller/0.2.1/source/performance.md)

> with smol; latency of 1-thread 32-sized pool/futures                         time:   [195.05 µs 195.08 µs 195.11 µs]
>
> — [docs.rs/crate/slotpoller/0.2.1/source/performance.md](https://docs.rs/crate/slotpoller/0.2.1/source/performance.md)

> with smol; latency of 1-thread 32-sized pool/futures-buffered                         time:   [193.10 µs 193.12 µs 193.14 µs]
>
> — [docs.rs/crate/slotpoller/0.2.1/source/performance.md](https://docs.rs/crate/slotpoller/0.2.1/source/performance.md)

> with smol; latency of 1-thread 256-sized pool/futures                         time:   [558.55 µs 558.76 µs 558.97 µs]
>
> — [docs.rs/crate/slotpoller/0.2.1/source/performance.md](https://docs.rs/crate/slotpoller/0.2.1/source/performance.md)

> with smol; latency of 1-thread 256-sized pool/futures-buffered                         time:   [519.58 µs 519.95 µs 520.38 µs]
>
> — [docs.rs/crate/slotpoller/0.2.1/source/performance.md](https://docs.rs/crate/slotpoller/0.2.1/source/performance.md)

> futures-buffered = "0.2.12"
>
> — [docs.rs/crate/slotpoller/0.2.1/source/Cargo.toml.orig](https://docs.rs/crate/slotpoller/0.2.1/source/Cargo.toml.orig)

</details>

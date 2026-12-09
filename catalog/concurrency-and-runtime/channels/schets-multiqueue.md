# MultiQueue (broadcast/MPMC bounded queue)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> An LMAX Disruptor-style bounded broadcast and MPMC queue with futures support; its 2017 README claims 5-6x std channel throughput for SPSC with busy-waiting.

| | |
|---|---|
| **Beats** | std::sync::mpsc channel/sync_channel as of January 2017 (the pre-1.67 implementation) |
| **Claimed result** | Xeon E3-1240 v5, busy-wait: single producer single consumer 50-70 million ops per second vs ~8-11 million for channels; multi producer single consumer 9 million vs ~8-9 million; broadcast to two streams 28 million (no channel counterpart); about 5-6x for SPSC and parity for MPSC (derived from page data) |
| **Workload** | Pushing integers through the queue between threads, single and multiple producers, single consumer and broadcast to two or three streams |
| **Metric** | Throughput (ops per second) |
| **Hardware** | Intel Xeon E3-1240 v5 |
| **Measured** | 2017-01 |
| **Last commit** | 2018-02-18 |
| **Platforms** | Any with std (works on 32-bit per the README) |
| **Install** | cargo add multiqueue |
| **Links** | [repository](https://github.com/schets/multiqueue) · [documentation](https://docs.rs/multiqueue) · [benchmark](https://github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d611f3c1/Readme.md) |

## Verdict

The README reports 50-70 million ops/s single-producer single-consumer against ~8-11 million for std channels on a Xeon E3-1240 v5, but MultiQueue was measured with busy-waiting receivers, the channel side of the comparison has no code in the repository, and with multiple producers the two are level (9 against ~8-9 million). The baseline is std's mpsc from 2017, which Rust 1.67 replaced with a port of crossbeam-channel, and the crate has had no release since February 2017.

**Why tier C:** First-party throughput numbers with the CPU named and a throughput binary for MultiQueue in the repository, but no channel benchmark code, no rustc version and only ranges.

## Use it when

- You need broadcast (every consumer stream sees every item) with backpressure from the slowest stream
- Legacy code already built on it

## Skip it when

- Plain MPSC or MPMC messaging: std::sync::mpsc (crossbeam-based since Rust 1.67) or crossbeam-channel are maintained and were level with it for multiple producers even in 2017
- You need select over several queues, which it does not support
- New projects: the crate is unmaintained (the multiqueue2 fork exists)

## How it is fast

A preallocated ring buffer in the style of the LMAX Disruptor: no allocation per push or pop, single-producer/single-consumer fast paths detected at runtime, readers that view data in place, and an optional busy-wait instead of parking.

## What it costs

- Bounded only; senders cannot block, only fail
- Busy-wait mode burns a core
- A stalled writer that claimed a slot blocks readers (not strictly lock-free, per the README)

## Problems with the evidence

- MultiQueue numbers used the busywait method; std channels block
- No channel benchmark code in the repository
- The author says the broadcast figures varied widely and the upper bound was reported
- January 2017 numbers against std's pre-1.67 mpsc

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> More are coming, but here are some basic throughput becnhmarks done on a Intel(R) Xeon(R) CPU E3-1240 v5.
>
> — [github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d…](https://github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d611f3c1/Readme.md)

> These were done using the busywait method to block, but using a blocking wait on receivers in practice will be more than fast enough for most use cases.
>
> — [github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d…](https://github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d611f3c1/Readme.md)

> Single Producer Single Consumer: 50-70 million ops per second. In this case, channels do ~8-11 million ops per second
>
> — [github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d…](https://github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d611f3c1/Readme.md)

> Single Producer Single Consumer, broadcasted to two different streams: 28 million ops per second
>
> — [github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d…](https://github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d611f3c1/Readme.md)

> Multi Producer Single Consumer: 9 million ops per second. In this case, channels do ~8-9 million ops per second.
>
> — [github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d…](https://github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d611f3c1/Readme.md)

> These benchmarks had extremely varying benchmarks so I took the upper bound.
>
> — [github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d…](https://github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d611f3c1/Readme.md)

> MultiQueue does not allocate on push/pop unlike channel, leading to much more predictable latencies
>
> — [github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d…](https://github.com/schets/multiqueue/blob/a99a54e31bf36f82c7bc8333944dc5d0d611f3c1/Readme.md)

</details>

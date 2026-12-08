# crossfire (lock-free async and blocking channels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Lock-free channels for async and blocking code; 5-15x Tokio mpsc's throughput in its author's runs, ahead of crossbeam on bounded but not unbounded channels.

| | |
|---|---|
| **Beats** | tokio::sync::mpsc (Tokio 1.49.0) in async code; crossbeam-channel 0.5 in blocking code, the design std::sync::mpsc has copied since Rust 1.67 (std's channel itself was not measured); also kanal 0.1.1, flume 0.11.1 and async-channel 2.5 |
| **Claimed result** | Author's v3.0.0 run (Intel i7-8550U, rust 1.92), million messages/s at 1x1 to 16x1 senders x receivers. Async on Tokio 1.49.0, bounded(100): crossfire::mpsc 59.721 to 38.981 vs tokio 6.4089 to 2.6008 (9.3x to 15x) and kanal 10.549 to 10.462; unbounded: 38.789 to 39.984 vs tokio 5.1505 to 7.9821 (7.5x to 5.0x) and kanal 36.054 to 31.057. Blocking, against crossbeam: bounded(100) 66.271 to 43 vs 30.81 to 33.278 (2.2x to 1.3x); bounded(1) 5.7645 vs 4.8877 at 1x1 but 5.0576 vs 5.8586 at 16x1; unbounded 40.259 vs 28.095 at 1x1 (1.4x) but 39.197 vs 41.119 at 2x1 and 37.871 vs 39.771 at 16x1; unbounded MPMC at 16x16 29.941 vs 38.949 (ratios derived from page data). |
| **Workload** | test-suite criterion benchmarks: one million usize messages per iteration (ten thousand for bounded(1)) through SPSC, MPSC and MPMC channels, bounded (capacity 1 and 100) and unbounded, with 1 to 16 senders and 1 to 16 receivers, in blocking threads and in Tokio tasks; plus a 4-channel select test against crossbeam. |
| **Metric** | throughput |
| **Hardware** | Intel Core i7-8550U, 4 cores / 8 threads, turbo boost on |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | rust 1.92; criterion2 3.0.2 via cargo bench |
| **Measured** | 2026-01-18 |
| **Last commit** | 2026-11-18 |
| **Platforms** | All std targets; async side runtime-agnostic (tested on Tokio, async-std, smol), CI on x86_64 and arm |
| **Install** | cargo add crossfire |
| **Links** | [repository](https://github.com/frostyplanet/crossfire-rs) · [documentation](https://docs.rs/crossfire) · [benchmark](https://github.com/frostyplanet/crossfire-rs/wiki/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018) |

## Verdict

In the author's v3.0.0 tables crossfire is 5x to 15x faster than Tokio's mpsc and ahead of kanal, flume and async-channel in every async test. In blocking code the lead over crossbeam-channel, the design std::sync::mpsc now uses, is 1.3x to 2.2x on bounded(100) channels but mostly gone on unbounded ones: crossbeam is level or ahead from 2 senders to 1 receiver up, and 1.3x faster at 16x16 MPMC, though crossfire leads unbounded MPMC at 4x4 and 8x8. All of it comes from one 4-core laptop, with no independent run.

**Why tier A:** Public criterion benchmarks in the repository's test-suite, run by the author with CPU, OS, rustc and every competitor's version stated; results are text tables on the project wiki.

## Use it when

- Async producers and consumers on a multi-core machine, where its tables put it far ahead of tokio::sync::mpsc, flume and async-channel
- Bounded channels between threads, or one channel shared between async tasks and blocking threads

## Skip it when

- Unbounded channels between blocking threads, where crossbeam-channel and so std::sync::mpsc were level or faster in the same run
- Single-core machines and small VMs, where the README says spinning hurts unless you call detect_backoff_cfg()
- A dependency policy that rules out complex unsafe lock-free code

## How it is fast

Queues are modified versions of crossbeam-queue's ArrayQueue and SegQueue, with dedicated SPSC and MPSC flavors that drop atomic operations an MPMC queue needs. Senders and receivers spin and yield before parking, and wake each other through a lighter waker registry than crossbeam-channel's, so one type serves Tokio tasks and blocking threads. Version 3.0 replaced enum dispatch with generic flavor types, which the author credits for much of the async gain.

## What it costs

- Spinning and yielding spend CPU while waiting; on VMs the README recommends detect_backoff_cfg() and says it gives a 2x boost there.
- Cancelled async sends and receives leave waker entries that are cleaned up lazily, a small memory overhead in MPMC use.
- The API was rewritten in v2.0 and again in v3.0 (a compat module covers v2 code).

## Problems with the evidence

- First-party results on one 4-core / 8-thread laptop with turbo boost on; the 8- and 16-thread rows run more threads than the CPU has, which favors whichever channel copes best with oversubscription.
- std::sync::mpsc was not benchmarked; crossbeam-channel stands in for it because std copied crossbeam's implementation in Rust 1.67.
- Measured on v3.0.0 (January 2026); the current release is 3.1.23 and the wiki has no newer x86 run. No independent benchmark found, and kanal's rust-channel-benchmarks suite does not include crossfire.
- Messages are a single usize; larger payloads were not tested.
- v3.0.0 disabled the direct-copy path after Miri reported a race, and the README tells arm users of Tokio to upgrade to 1.48 for a fix there, so the lock-free code is still settling.

## Evidence

<details>
<summary>34 quotes from the sources, checked 2026-12-08</summary>

> Being a lockless channel, crossfire outperforms other async-capable channels.
>
> — [github.com/frostyplanet/crossfire-rs/blob/2165a8e096c5bffc5dc46123c…](https://github.com/frostyplanet/crossfire-rs/blob/2165a8e096c5bffc5dc46123cc542ee17ff1d6b7/README.md)

> And thanks to a lighter notification mechanism, in a blocking context, most cases are even better than the original crossbeam-channel,
>
> — [github.com/frostyplanet/crossfire-rs/blob/2165a8e096c5bffc5dc46123c…](https://github.com/frostyplanet/crossfire-rs/blob/2165a8e096c5bffc5dc46123cc542ee17ff1d6b7/README.md)

> the algorithm relies on spinning and yielding. Spinning is good on multi-core systems, but not friendly to single-core systems (like virtual machines).
>
> — [github.com/frostyplanet/crossfire-rs/blob/2165a8e096c5bffc5dc46123c…](https://github.com/frostyplanet/crossfire-rs/blob/2165a8e096c5bffc5dc46123cc542ee17ff1d6b7/README.md)

> will get a 2x performance boost on VPS.
>
> — [github.com/frostyplanet/crossfire-rs/blob/2165a8e096c5bffc5dc46123c…](https://github.com/frostyplanet/crossfire-rs/blob/2165a8e096c5bffc5dc46123cc542ee17ff1d6b7/README.md)

> SHOULD UPGRADE tokio to 1.48
>
> — [github.com/frostyplanet/crossfire-rs/blob/2165a8e096c5bffc5dc46123c…](https://github.com/frostyplanet/crossfire-rs/blob/2165a8e096c5bffc5dc46123cc542ee17ff1d6b7/README.md)

> Intel(R) Core(TM) i7-8550U 4 cores with 8 hyper-threads, turbo boost on
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> - Ubuntu 24.04 - rust 1.92 - tokio 1.49.0 - crossbeam v0.8.4 - flume 0.11.1 - kanal 0.1.1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> unit: million/s  mpsc bounded size 100 tokio | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossfire::mpsc | 59.721 | 57.473 | 51.182 | 41.003 | 38.981
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> kanal | 10.549 | 10.767 | 10.381 | 10.186 | 10.462
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> tokio | 6.4089 | 5.9596 | 4.847 | 3.4356 | 2.6008
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc unbounded_async | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossfire::mpsc | 38.789 | 39.228 | 38.446 | 40.208 | 39.984
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> kanal | 36.054 | 38.284 | 32.155 | 28.497 | 31.057
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> tokio | 5.1505 | 5.8724 | 8.1421 | 8.1421 | 7.9821
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc bounded size 100 blocking | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossfire::mpsc | 66.271 | 66.502 | 54.369 | 44.274 | 43
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam | 30.81 | 31.817 | 28.523 | 33.881 | 33.278
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc bounded size 1 blocking | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossfire::mpsc | 5.7645 | 5.7612 | 6.3827 | 5.7732 | 5.0576
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam | 4.8877 | 4.7712 | 5.5047 | 5.5022 | 5.8586
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpsc unbounded blocking | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossfire(mpsc) | 40.259 | 39.197 | 38.479 | 37.964 | 37.871
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam | 28.095 | 41.119 | 38.08 | 39.705 | 39.771
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> mpmc unbounded blocking | | 2x2 | 4x4 | 8x8 | 16x16
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossfire(mpmc) | | 40.509 | 43.256 | 45.009 | 29.941
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> crossbeam | | 40.445 | 37.37 | 39.01 | 38.949
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> SPSC and MPSC has been greatly improved (+70%/ +30%  compared to beta version), thanks to reduced atomic ops and CPU cache affinity
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> Direct-copy mechanism has been disabled due to miri report of race
>
> — [raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-…](https://raw.githubusercontent.com/wiki/frostyplanet/crossfire-rs/benchmark-v3.0.0-2026%E2%80%9001%E2%80%9018.md)

> pub const ONE_MILLION: usize = 1000000;
>
> — [github.com/frostyplanet/crossfire-rs/blob/280e680ae8df6ec580151133a…](https://github.com/frostyplanet/crossfire-rs/blob/280e680ae8df6ec580151133a3e33a034bf5caa7/test-suite/benches/common.rs)

> crossbeam-channel = "0.5"
>
> — [github.com/frostyplanet/crossfire-rs/blob/280e680ae8df6ec580151133a…](https://github.com/frostyplanet/crossfire-rs/blob/280e680ae8df6ec580151133a3e33a034bf5caa7/test-suite/Cargo.toml)

> async-channel = {version="2.5.0"}
>
> — [github.com/frostyplanet/crossfire-rs/blob/280e680ae8df6ec580151133a…](https://github.com/frostyplanet/crossfire-rs/blob/280e680ae8df6ec580151133a3e33a034bf5caa7/test-suite/Cargo.toml)

> criterion2 = { version="3.0.2", features = ["async"]}
>
> — [github.com/frostyplanet/crossfire-rs/blob/280e680ae8df6ec580151133a…](https://github.com/frostyplanet/crossfire-rs/blob/280e680ae8df6ec580151133a3e33a034bf5caa7/test-suite/Cargo.toml)

> in this release the implementation is switched out to be based on crossbeam-channel
>
> — [blog.rust-lang.org/2023/01/26/Rust-1.67.0/](https://blog.rust-lang.org/2023/01/26/Rust-1.67.0/)

</details>

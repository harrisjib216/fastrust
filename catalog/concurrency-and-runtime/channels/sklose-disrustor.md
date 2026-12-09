# disrustor (LMAX Disruptor port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Rust port of the LMAX Disruptor ring buffer; only about 1.1x std mpsc per message, and the 27x headline needs batched publishing that mpsc doesn't offer.

| | |
|---|---|
| **Beats** | std::sync::mpsc::channel (unbounded), in its pre-1.67 implementation |
| **Claimed result** | A million i32-sized messages, one producer and one consumer: mpsc channel 34.894 Melem/s; disrustor spinning batch 1 38.260 Melem/s, batch 10 941.39 Melem/s; blocking batch 1 7.0191 Melem/s, batch 1000 1.0032 Gelem/s |
| **Workload** | Send 1,000,000 integers from one producer thread to one consumer thread, including thread spawn and join per iteration |
| **Metric** | Throughput (Criterion, elements per second) |
| **Measured** | 2019-07 |
| **Last commit** | 2023-06-05 |
| **Platforms** | Any Rust target with std threads (MSRV 1.59) |
| **Install** | cargo add disrustor |
| **Links** | [repository](https://github.com/sklose/disrustor) · [documentation](https://docs.rs/disrustor) · [benchmark](https://github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b36d141/README.md) |

## Verdict

With one message per publish, disrustor's spinning ring moved 38.260 Melem/s against 34.894 Melem/s for std mpsc, only about 1.1x (derived from page data). The roughly 27x figures (941.39 Melem/s and up) need batches of 10 or more messages per publish, which mpsc cannot do, so they compare batched against unbatched sends rather than two channels. The table dates from the initial July 2019 commit; std's mpsc was replaced with a port of crossbeam-channel in Rust 1.67 (2023) and the baseline was never re-measured.

**Why tier C:** Public Criterion code (the repository pins Rust 1.68.2 now), first-party; no hardware, OS or date given for the table, which predates the current bench code.

## Use it when

- One producer can publish messages in batches and the consumer can handle them as a batch
- You want a fixed, preallocated buffer and busy-spinning consumers for latency

## Skip it when

- Messages are sent one at a time: std mpsc (crossbeam-based since 1.67), crossbeam-channel or flume are as fast and safer
- You cannot afford a spinning core

## How it is fast

A preallocated power-of-two ring of slots with sequence counters: the producer claims a range of slots, writes in place and publishes the whole range with one release store, and the consumer processes every available slot in one batch. No per-message allocation or queue node.

## What it costs

- The producer writes slots through an unsafe get_mut; the README lists multi-producer and worker pools as unfinished
- Spinning wait strategy burns a core

## Problems with the evidence

- The batch-1 comparison is the like-for-like one: 38.260 vs 34.894 Melem/s
- No hardware or toolchain stated; the table is from the July 2019 initial commit
- std::sync::mpsc was reimplemented on crossbeam-channel in Rust 1.67; never re-measured
- Each iteration includes thread spawn and, for disrustor, allocating a 65,536-slot ring

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Preliminary benchmark results for sending i32-sized messages from a producer to a consumer.
>
> — [github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b…](https://github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b36d141/README.md)

> | mpsc channel | 1<sup>[1](#mpsc-footnote)</sup> | 34.894 Melem/s | | disrustor spinning | 1 | 38.260 Melem/s | | disrustor spinning | 10 | 941.39 Melem/s |
>
> — [github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b…](https://github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b36d141/README.md)

> | disrustor blocking | 1 | 7.0191 Melem/s |
>
> — [github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b…](https://github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b36d141/README.md)

> | disrustor blocking | 1000 | 1.0032 Gelem/s |
>
> — [github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b…](https://github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b36d141/README.md)

> mpsc channels do not support batching
>
> — [github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b…](https://github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b36d141/README.md)

> const N: u64 = 1_000_000;
>
> — [github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b…](https://github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b36d141/benches/u64_channels.rs)

> let t = std::thread::spawn(move || loop {         let next = rx.recv().unwrap();
>
> — [github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b…](https://github.com/sklose/disrustor/blob/e6a3e9226aa262fd916bb476b1c9c1d33b36d141/benches/u64_channels.rs)

> Version 1.67.0 (2023-01-26)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> - [Merge `crossbeam-channel` into `std::sync::mpsc`.](https://github.com/rust-lang/rust/pull/93563/)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

</details>

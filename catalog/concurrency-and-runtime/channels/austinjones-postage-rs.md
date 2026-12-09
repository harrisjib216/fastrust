# postage (async channels: broadcast, dispatch, mpsc, watch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> A feature-rich, executor-agnostic async channel library whose own benchmarks show it no faster than tokio's channels and twice as slow as async-std's on a round trip.

| | |
|---|---|
| **Beats** | tokio::sync broadcast, mpsc and watch channels (tokio 1.x) and async-std's channel, each measured beside the matching postage channel |
| **Claimed result** | Criterion, time per operation, postage vs peer (send/recv round trip; send on a full channel; recv on an empty channel): broadcast 114 ns vs tokio 98 ns (-14%), 7 ns vs 54 ns, 8 ns vs 37 ns; dispatch 80 ns vs async_std 41 ns (-48%), 26 ns vs 10 ns, 25 ns vs 11 ns; mpsc 83 ns vs tokio 85 ns (+1%), 27 ns vs 2 ns, 30 ns vs 35 ns; watch 96 ns vs tokio 73 ns (-23%), recv empty 7 ns vs 75 ns |
| **Workload** | Single items through each channel type: the total time to send and receive one item, the time for a send to return Poll::Pending on a full channel, and the time for a receive to return Poll::Pending on an empty one |
| **Metric** | time per operation (lower is better) |
| **Toolchain** | criterion 0.3; tokio 1.x and async-std 1.9 as dev-dependencies |
| **Measured** | 2022-04 |
| **Last commit** | 2022-04-14 |
| **Platforms** | Any Rust target; executor-agnostic (tested with tokio and async-std) |
| **Install** | cargo add postage |
| **Links** | [repository](https://github.com/austinjones/postage-rs) · [documentation](https://docs.rs/postage) · [benchmark](https://github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1afd7605e0017e7/README.md) |

## Verdict

postage's own table does not show it faster than the runtime channels it would replace: on a full send-and-receive round trip it is 14% slower than tokio's broadcast, 23% slower than tokio's watch and about twice as slow as async-std's channel, and level with tokio's mpsc (+1%). It only wins the cheap Poll::Pending cases (send on a full channel, receive on an empty one) for broadcast and watch, and loses send-full to tokio's mpsc (27 ns vs 2 ns).

**Why tier C:** First-party criterion benchmarks whose code is in the repository's benches directory, but the README gives no hardware, OS or rustc version.

## Use it when

- You want one channel API with Sink/Stream combinators that works the same under any executor, and channel overhead is not your bottleneck

## Skip it when

- You are choosing a channel for speed: tokio::sync and async-std's channels were as fast or faster on every send-and-receive round trip in postage's own table
- You need a maintained crate; the last release was 0.5.0 in 2022

## How it is fast

It is not presented as a speed pick: the README sells channel variety (barrier, broadcast, dispatch, mpsc, oneshot, watch), executor independence and Sink/Stream combinators. Its Pending paths are cheap, which is where it beats tokio's broadcast and watch.

## What it costs

- Portability across executors and the combinator API, at round-trip costs equal to or above the runtime-native channels

## Problems with the evidence

- No hardware, OS or compiler is given, and the figures were published in April 2022 against tokio 1.x and async-std 1.9 of that time
- Single-item microbenchmarks with no contention between tasks
- The dispatch comparison is against async-std's channel, a multi-consumer queue with different semantics

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> Benchmarks of postage channels, and comparable async-std/tokio channels.
>
> — [github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1af…](https://github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1afd7605e0017e7/README.md)

> | broadcast | postage   | 114ns       | 7ns       | 8ns        | | broadcast | tokio     | 98ns (-14%) | 54ns      | 37ns       |
>
> — [github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1af…](https://github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1afd7605e0017e7/README.md)

> | dispatch  | postage   | 80ns        | 26ns      | 25ns       | | dispatch  | async_std | 41ns (-48%) | 10ns      | 11ns       |
>
> — [github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1af…](https://github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1afd7605e0017e7/README.md)

> | mpsc      | postage   | 83ns        | 27ns      | 30ns       | | mpsc      | tokio     | 85ns (+1%)  | 2ns       | 35ns       |
>
> — [github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1af…](https://github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1afd7605e0017e7/README.md)

> | watch     | postage   | 96ns        | -         | 7ns        | | watch     | tokio     | 73ns (-23%) | -         | 75ns       |
>
> — [github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1af…](https://github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1afd7605e0017e7/README.md)

> All benchmarks were taken with criterion and are in the `benches` directory.
>
> — [github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1af…](https://github.com/austinjones/postage-rs/blob/61fd1d8a78bf69a322026e4cc1afd7605e0017e7/README.md)

</details>

# stream-future

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Async combinators](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Proc-macro for async streams with a return value built on nightly coroutines; claims 7x faster than async-stream with no published timings.

| | |
|---|---|
| **Beats** | async-stream (the stream! macro) |
| **Claimed result** | 7x faster than async-stream, according to our benchmark |
| **Workload** | Yielding 0..10,000 from a stream and consuming it with StreamExt::next on a current-thread Tokio runtime |
| **Metric** | Time per full stream drain (libtest bench) |
| **Toolchain** | nightly (rust-toolchain file) |
| **Measured** | 2022-08 |
| **Last commit** | 2024-05-21 |
| **Platforms** | Any; no_std compatible; nightly Rust only |
| **Install** | cargo add stream-future (nightly toolchain with #![feature(coroutines)]) |
| **Links** | [repository](https://github.com/Berrysoft/stream-future) · [documentation](https://docs.rs/stream-future) · [benchmark](https://github.com/Berrysoft/stream-future/blob/2119813216bb6978ee7a08820174bdc48e668062/stream-future/benches/stream.rs) |

## Verdict

The README says "7x faster than async-stream, according to our benchmark" but publishes no timings. The benchmark is a tight loop yielding 10,000 integers on a current-thread Tokio runtime, which measures per-item yield overhead: real streams that do I/O or work per item will see little of it. The crate also needs a nightly compiler for the coroutines feature, so it is not a drop-in replacement on stable Rust.

**Why tier C:** First-party; the libtest benchmark code is in the repository, but no figures, hardware or toolchain date are published.

## Use it when

- You already build on nightly and want a stream that also returns a final value
- Streams whose per-item cost is tiny, where yield overhead dominates

## Skip it when

- Stable Rust: it needs #![feature(coroutines)]
- Streams doing I/O per item, where per-yield overhead is noise

## How it is fast

The macro turns the async fn body into a native coroutine that yields directly through the Stream impl, instead of async-stream passing each item through a thread-local or shared slot between a generated future and the stream wrapper.

## What it costs

- Nightly-only feature gates that can change or break
- Proc-macro dependency

## Problems with the evidence

- No numbers published, only the 7x figure
- Microbenchmark of yielding integers

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> This library is 7x faster than `async-stream`, according to our benchmark.
>
> — [github.com/Berrysoft/stream-future/blob/2119813216bb6978ee7a0882017…](https://github.com/Berrysoft/stream-future/blob/2119813216bb6978ee7a08820174bdc48e668062/README.md)

> A nightly feature `coroutines` is required.
>
> — [github.com/Berrysoft/stream-future/blob/2119813216bb6978ee7a0882017…](https://github.com/Berrysoft/stream-future/blob/2119813216bb6978ee7a08820174bdc48e668062/README.md)

> const ITER_MAX: i32 = 10000;
>
> — [github.com/Berrysoft/stream-future/blob/2119813216bb6978ee7a0882017…](https://github.com/Berrysoft/stream-future/blob/2119813216bb6978ee7a08820174bdc48e668062/stream-future/benches/stream.rs)

> async_stream::stream! {             for i in 0..ITER_MAX {                 yield i;             }
>
> — [github.com/Berrysoft/stream-future/blob/2119813216bb6978ee7a0882017…](https://github.com/Berrysoft/stream-future/blob/2119813216bb6978ee7a08820174bdc48e668062/stream-future/benches/stream.rs)

</details>

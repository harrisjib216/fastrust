# splaycast (stream broadcast for many subscribers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> A Stream broadcast built for huge subscriber counts: 12.27 ms vs 43.6 ms for tokio::sync::broadcast at 16,384 subscribers, from Momento, with tokio still better below ~128.

| | |
|---|---|
| **Beats** | tokio::sync::broadcast |
| **Claimed result** | At 16384 subscribers (queue depth 4): splaycast 12.27ms vs tokio::sync::broadcast 43.6ms, 3.6x (derived from page data). Inflection at about 128 subscribers; no meaningful difference at or below 256, increasingly pronounced from 512. |
| **Workload** | Broadcasting messages through a queue of depth 4 to N subscribers (up to 16,384) across varying thread counts, with a benchmark core generic over both channels. |
| **Metric** | time |
| **Hardware** | 64 GB Apple M1 laptop |
| **OS** | macOS |
| **Toolchain** | criterion 0.5, tokio 1.33; rustc not stated |
| **Measured** | 2023-11 |
| **Last commit** | 2024-10-22 |
| **Platforms** | Any target with an async runtime (Stream-based) |
| **Install** | cargo add splaycast |
| **Links** | [repository](https://github.com/momentohq/splaycast) · [documentation](https://docs.rs/splaycast) · [benchmark](https://github.com/momentohq/splaycast/blob/93580a6c69b96be1776e9023655f9dc87a0edd78/README.md) |

## Verdict

Written after Momento saw tokio broadcast channels with 10,000-200,000 subscribers produce polls and delivery delays of hundreds of milliseconds. In its own benchmark splaycast pulls ahead from about 128 subscribers and is 3.6x faster at 16,384 (12.27 ms vs 43.6 ms); the README is explicit that tokio's broadcast remains the better choice for few subscribers and that the absolute numbers come from a laptop.

**Why tier C:** First-party criterion benchmark (in benches/) run on an M1 laptop, with one data point quoted in text and the rest in charts; no toolchain stated.

## Use it when

- You fan one stream out to thousands of async subscribers and see slow polls or delivery latency on tokio::sync::broadcast

## Skip it when

- You have tens or a few hundred subscribers: tokio::sync::broadcast was as good or better there
- Senders and receivers are few and short-lived, where a general-purpose channel is simpler

## How it is fast

A single Engine future consumes the upstream and does all publishing inside its own poll, with no lock shared with receivers. The current buffer is published to receivers through an ArcSwap; each receiver reads item by item to the end of that buffer before registering its waker on a crossbeam queue, and the Engine wakes every parked receiver in one pass when a new item arrives.

## What it costs

- More application-specific than tokio's broadcast: an Engine future must be spawned to drive delivery, and it is built around Streams

## Problems with the evidence

- Only the 16,384-subscriber figure is given in text; the curves are charts
- Measured on a laptop, and the README itself says to be skeptical of absolute measurements

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> This tool was developed to solve a problem with high contention observed on a `tokio::sync::broadcast` with 10,000 - 200,000 subscribers.
>
> — [github.com/momentohq/splaycast/blob/93580a6c69b96be1776e9023655f9dc…](https://github.com/momentohq/splaycast/blob/93580a6c69b96be1776e9023655f9dc87a0edd78/README.md)

> There is an inflection point at about 128 subscribers where splaycast begins to pull away, and by 16384 subscribers the difference is 12.27ms versus on Splaycast versus 43.6ms on `tokio::sync::broadcast`. These tests were done on a 64gb M1 laptop, so while relative differences are relevant, you should be skeptical of absolute measurements.
>
> — [github.com/momentohq/splaycast/blob/93580a6c69b96be1776e9023655f9dc…](https://github.com/momentohq/splaycast/blob/93580a6c69b96be1776e9023655f9dc87a0edd78/README.md)

> At very low subscriber counts, `tokio::sync::broadcast` is still the better choice.
>
> — [github.com/momentohq/splaycast/blob/93580a6c69b96be1776e9023655f9dc…](https://github.com/momentohq/splaycast/blob/93580a6c69b96be1776e9023655f9dc87a0edd78/README.md)

> see that at or below 256 subscribers it doesn't make much of a difference which Stream splitter you use. But at 512 and greater subscriber counts, the difference is increasingly pronounced.
>
> — [github.com/momentohq/splaycast/blob/93580a6c69b96be1776e9023655f9dc…](https://github.com/momentohq/splaycast/blob/93580a6c69b96be1776e9023655f9dc87a0edd78/README.md)

> With queue depth=4, "input size" along X is 4 times subscriber count.
>
> — [github.com/momentohq/splaycast/blob/93580a6c69b96be1776e9023655f9dc…](https://github.com/momentohq/splaycast/blob/93580a6c69b96be1776e9023655f9dc87a0edd78/README.md)

</details>

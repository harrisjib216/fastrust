# bounded-spsc-queue

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> A bounded single-producer single-consumer ring buffer; its 2016 README reports 20x to 300x over std's sync_channel while describing the gain as small.

| | |
|---|---|
| **Beats** | std::sync::mpsc::sync_channel as of 2016 (the pre-1.67 implementation) |
| **Claimed result** | MacBook Air (dual-core 1.7 GHz Core i7): single-threaded send()/recv() pair ~200ns for sync_channel vs ~10ns; threaded push ~6μs vs ~20ns; ~50m vs ~170k operations per second; README also calls it 'a small but consistent speedup'; about 20x single-threaded and roughly 300x threaded (derived from page data) |
| **Workload** | u8 values through a queue of capacity 500: send+recv on one thread, and a producer pushing while a listener thread drains |
| **Metric** | Time per operation (ns) and operations per second |
| **Hardware** | MacBook Air, dual-core 1.7 GHz Intel Core i7 |
| **OS** | macOS |
| **Measured** | 2016-05 |
| **Last commit** | 2018-07-12 |
| **Platforms** | Any with std |
| **Install** | cargo add bounded-spsc-queue |
| **Links** | [repository](https://github.com/polyfractal/bounded-spsc-queue) · [documentation](https://docs.rs/bounded-spsc-queue) · [benchmark](https://github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586aca11e62906328136dc06/README.md) |

## Verdict

The README's 2016 MacBook Air numbers put a single-threaded send/recv pair at ~10 ns against ~200 ns for sync_channel and a threaded push at ~20 ns against ~6 μs (~50m against ~170k ops/s), while the same README calls the gain 'a small but consistent speedup'. The threaded test lets the SPSC consumer spin while sync_channel parks and wakes threads, the numbers are read off distribution plots, and sync_channel was rewritten in Rust 1.67 on crossbeam-channel's array queue, so the comparison no longer describes std.

**Why tier C:** First-party benchmark with the machine named and benchmark code in the repository (rewritten with Criterion in 2018, after the README numbers), but no rustc version and approximate figures.

## Use it when

- Exactly one producer and one consumer thread, and a spinning consumer is acceptable
- Legacy code already using it

## Skip it when

- New code: rtrb or ringbuf are maintained SPSC ring buffers, and std's sync_channel has used crossbeam-channel's design since Rust 1.67
- You need more than one producer or consumer, or blocking receives

## How it is fast

One contiguous, preallocated ring buffer with head and tail indices that only the producer or consumer writes, so a push or pop is a couple of atomic loads and stores with no lock, allocation or thread parking.

## What it costs

- SPSC only
- Fixed capacity set at creation

## Problems with the evidence

- 2016 numbers against std's pre-1.67 sync_channel
- The README explains the gap by sync_channel using 'an unbounded linked-list', but std's old sync_channel kept a fixed buffer under a mutex; the linked list belonged to the unbounded channel
- Figures are approximate values read from latency distribution plots
- sqa-bounded-spsc-queue on crates.io (January 2017) is a temporary republish of this crate

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Compared to a `sync_channel`, this queue provides a small but consistent speedup.
>
> — [github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586a…](https://github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586aca11e62906328136dc06/README.md)

> `sync_channel` utilizes an unbounded linked-list data structure under the covers,
>
> — [github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586a…](https://github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586aca11e62906328136dc06/README.md)

> On my Macbook Air (dual-core 1.7 GHz Intel Core i7), `sync_channel` can perform single threaded `send()/recv()` paired operations in ~200ns.
>
> — [github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586a…](https://github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586aca11e62906328136dc06/README.md)

> `spsc` performs the same test in ~10ns.
>
> — [github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586a…](https://github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586aca11e62906328136dc06/README.md)

> `sync_channel` scores ~6μs on this test:
>
> — [github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586a…](https://github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586aca11e62906328136dc06/README.md)

> While `spsc` scores ~20ns:
>
> — [github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586a…](https://github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586aca11e62906328136dc06/README.md)

> SPSC performs ~50m push operations per second
>
> — [github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586a…](https://github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586aca11e62906328136dc06/README.md)

> Sync Channel performs ~170k operations per second
>
> — [github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586a…](https://github.com/polyfractal/bounded-spsc-queue/blob/e73d4adc13952d1a586aca11e62906328136dc06/README.md)

</details>

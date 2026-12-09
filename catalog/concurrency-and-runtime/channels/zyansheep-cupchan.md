# cupchan (overwriting triple-buffer channel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `LGPL-2.1 AND MIT AND BSD-2-Clause` · 🔴 abandoned

> Wait-free single-slot channel that hands the latest value from one thread to another by swapping three buffers; faster than crossbeam only when skipping intermediate values is acceptable.

| | |
|---|---|
| **Beats** | crossbeam-channel 0.5 (bounded 3 and 10) and flume 0.10 |
| **Claimed result** | 5_000 64-bit integers sent between two threads: cupchan lazy 102,177 ns, cupchan greedy 404,699 ns, crossbeam bounded(10) 227,330 ns, crossbeam bounded(3) 406,431 ns, flume 725,894 ns. |
| **Workload** | One writer thread publishing 0..5,000 while the reader polls until it sees the last value (cupchan) or receives every value (crossbeam, flume) |
| **Metric** | time per run (ns/iter) |
| **Toolchain** | nightly (cargo bench with #[bench]) |
| **Measured** | 2022-03 |
| **Last commit** | 2022-03-20 |
| **Platforms** | Any Rust target with std threads |
| **Install** | cargo add cupchan |
| **Links** | [repository](https://github.com/zyansheep/cupchan) · [documentation](https://docs.rs/cupchan) · [benchmark](https://github.com/zyansheep/cupchan/blob/3f13ce97640c79dda133b12283f1813aeacc2745/README.md) |

## Verdict

The lazy reader finishes the 5,000-value run in 102,177 ns against 227,330 ns for crossbeam bounded(10), but it is an overwriting slot: the reader just waits for the last value and may skip intermediate ones, while crossbeam and flume deliver all 5,000. In greedy mode cupchan is no faster than crossbeam bounded(3) and slower than bounded(10). The README itself says to use crossbeam or flume to move every message.

**Why tier C:** First-party nightly bencher output with benchmark code in the repository; no hardware or rustc version stated.

## Use it when

- Publishing the latest state (a config, a frame, a sensor reading) from one thread to another where only the newest value matters

## Skip it when

- Every message must be delivered: use crossbeam-channel, flume or std::sync::mpsc
- More than one reader or writer

## How it is fast

Three buffers ('cups') are relabelled writer/storage/reader with one atomic fetch_update on a u8, so neither side ever blocks or copies a queue; the reader always sees the newest flushed value and older ones are overwritten.

## What it costs

- Intermediate values are dropped by design
- Single producer, single consumer

## Problems with the evidence

- The benchmark compares a lossy latest-value slot with lossless queues
- No hardware or compiler details
- The triple_buffer crate solves the same problem and was not compared

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Each benchmark represents 5_000 64-bit integers being sent.
>
> — [github.com/zyansheep/cupchan/blob/3f13ce97640c79dda133b12283f1813ae…](https://github.com/zyansheep/cupchan/blob/3f13ce97640c79dda133b12283f1813aeacc2745/README.md)

> test tests::bench_crossbeam_chan_cap_10 ... bench:     227,330 ns/iter (+/- 53,862) test tests::bench_crossbeam_chan_cap_3  ... bench:     406,431 ns/iter (+/- 73,856) test tests::bench_cupchan_greedy        ... bench:     404,699 ns/iter (+/- 36,296) test tests::bench_cupchan_lazy          ... bench:     102,177 ns/iter (+/- 10,770) test tests::bench_flume_chan            ... bench:     725,894 n…
>
> — [github.com/zyansheep/cupchan/blob/3f13ce97640c79dda133b12283f1813ae…](https://github.com/zyansheep/cupchan/blob/3f13ce97640c79dda133b12283f1813aeacc2745/README.md)

> This crate is faster than crossbeam & flume for what it is supposed to do (stream updated values lazily). If you just need to move and consume data as fast as possible, use those crates instead.
>
> — [github.com/zyansheep/cupchan/blob/3f13ce97640c79dda133b12283f1813ae…](https://github.com/zyansheep/cupchan/blob/3f13ce97640c79dda133b12283f1813aeacc2745/README.md)

> while current < MAX - 1 { 			thread::yield_now(); 			current = *reader; 		}
>
> — [github.com/zyansheep/cupchan/blob/3f13ce97640c79dda133b12283f1813ae…](https://github.com/zyansheep/cupchan/blob/3f13ce97640c79dda133b12283f1813aeacc2745/src/lib.rs)

> let mut current = 0; 		for _ in 0..MAX { 			current = rx.recv().unwrap(); 		}
>
> — [github.com/zyansheep/cupchan/blob/3f13ce97640c79dda133b12283f1813ae…](https://github.com/zyansheep/cupchan/blob/3f13ce97640c79dda133b12283f1813aeacc2745/src/lib.rs)

</details>

# thingbuf (async MPSC channel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Lock-free bounded MPSC channel that reuses slot allocations; 1.8-2.3x faster than Tokio 1.14's mpsc in its own 2021 benchmark, but behind async-channel under contention.

| | |
|---|---|
| **Beats** | tokio::sync::mpsc from Tokio 1.14.0 (parking_lot feature, cooperative budgeting turned off), bounded to 100 messages on a Tokio multi-threaded runtime |
| **Claimed result** | Mean time to receive 1000 i32s, thingbuf vs tokio::sync::mpsc: 10 senders 218.06 vs 493.91 us (2.3x), 50 senders 516.10 vs 947.00 us (1.8x), 100 senders 612.59 us vs 1.0744 ms (1.8x). async-channel (async_std::channel::bounded): 227.60, 296.41 and 384.49 us, so thingbuf was 1.04x faster at 10 senders and 1.7x and 1.6x slower at 50 and 100 (ratios derived from page data). |
| **Workload** | async/mpsc_integer: a bounded channel of capacity 100 with 10, 50 or 100 sender tasks sending i32s in a loop; the receiver takes 1000 messages per iteration. thingbuf uses send_ref/recv_ref, the others send by value; futures::channel::mpsc was also measured. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 3900X, 12 cores / 24 threads |
| **OS** | NixOS, Linux 5.14.9 |
| **Toolchain** | rustc 1.57.0 (2021-11-29), cargo bench (criterion 0.3.5); Tokio 1.14.0, futures-channel 0.3.18 |
| **Measured** | 2021-12-24 |
| **Last commit** | 2024-04-18 |
| **Platforms** | Any Rust target; no_std with the alloc feature, or without an allocator using the static feature |
| **Install** | cargo add thingbuf |
| **Links** | [repository](https://github.com/hawkw/thingbuf) · [documentation](https://docs.rs/thingbuf) · [benchmark](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/mpsc_perf_comparison.md) |

## Verdict

In its author's 2021 benchmark thingbuf received messages 1.8x to 2.3x faster than tokio::sync::mpsc at 10, 50 and 100 senders. It was not the fastest channel tested: async-channel tied it at 10 senders and beat it by 1.6x to 1.7x at 50 and 100. The baseline is Tokio 1.14, and nothing was published for the blocking channel against std::sync::mpsc or crossbeam-channel.

**Why tier A:** Public criterion benchmark in the repository with the raw criterion output committed, and CPU, kernel and rustc version stated; first-party.

## Use it when

- An async MPSC channel where you want more throughput than tokio::sync::mpsc and memory fixed at creation
- Messages that own buffers (String, Vec) that can be reused in place through send_ref and recv_ref
- no_std or allocation-free targets that need a channel in a static

## Skip it when

- Raw throughput under heavy contention is all that matters: async-channel was faster at 50 and 100 senders in the same benchmark
- Sync channels on Rust 1.67+: no numbers compare thingbuf's blocking channel with std::sync::mpsc or crossbeam-channel
- You need an unbounded channel, select, or a very large bound that is rarely reached (the whole array is allocated up front)

## How it is fast

Messages live in a fixed array allocated when the channel is created, managed with Dmitry Vyukov's bounded MPMC queue algorithm, so a send with capacity left is lock-free and never allocates. send_ref and recv_ref hand out a reference to the slot itself, so a String or Vec in a slot can be cleared and reused instead of allocated per message. Senders waiting for capacity sit in an intrusive wait list, so waiting adds no allocations either.

## What it costs

- The full capacity is allocated when the channel is created, even if it is rarely used.
- Bounded only; no unbounded variant and no select on the blocking channel.
- Lock-free unsafe code (checked with loom in the repository's tests).

## Problems with the evidence

- First-party benchmark from December 2021 (thingbuf at commit 8c882b0, before 0.1.0) against Tokio 1.14.0; Tokio's channel and semaphore have changed since and no newer comparison was found.
- One microbenchmark with i32 messages; the receiver does no work, which the author notes no real application does.
- The bench crate has a sync_spsc benchmark against std and crossbeam, but no results for it were published.
- The chart embedded in mpsc_perf_comparison.md points to a path that does not exist; the numbers come from the committed criterion HTML reports.
- The thingbuf mean at 50 senders has a wide confidence interval (477.56 to 576.47 us).
- No commits since 2024-04-18; the last release is 0.1.6.

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-05</summary>

> The following benchmark measures the time taken to send 1000 `i32`s on an asynchronous channel, as the number of sending tasks increases.
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/mpsc_perf_comparison.md)

> In the benchmark, however, we see that `tokio::sync::mpsc` offers the worst throughput at medium (50 senders) and high (100 senders) levels of contention, and the second-worst at low (10 senders) contention.
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/mpsc_perf_comparison.md)

> In the benchmark, `async-channel` was the fastest implementation tested in the medium (50 senders) and high (100 senders) contention tests, and performed very similarly to `thingbuf` in the low contention (10 senders) test.
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/mpsc_perf_comparison.md)

> v1.14.0, with the "parking_lot" feature flag enabled
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/mpsc_perf_comparison.md)

> rustc 1.57.0 (f1edd0429 2021-11-29)
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/mpsc_perf_comparison.md)

> Linux noctis 5.14.9 #1-NixOS SMP Thu Sep 30 08:13:08 UTC 2021 x86_64 GNU/Linux
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/mpsc_perf_comparison.md)

> AMD Ryzen 9 3900X 12-Core Processor
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/mpsc_perf_comparison.md)

> Mean 213.73 us 218.06 us 222.39 us
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/assets/async-mpsc-integer-8c882b0/ThingBuf/10/report/index.html)

> Mean 482.94 us 493.91 us 504.83 us
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/assets/async-mpsc-integer-8c882b0/tokio__sync__mpsc/10/report/index.html)

> Mean 221.13 us 227.60 us 234.19 us
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/assets/async-mpsc-integer-8c882b0/async_std__channel__bounded/10/report/index.html)

> Mean 477.56 us 516.10 us 576.47 us
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/assets/async-mpsc-integer-8c882b0/ThingBuf/50/report/index.html)

> Mean 934.30 us 947.00 us 958.10 us
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/assets/async-mpsc-integer-8c882b0/tokio__sync__mpsc/50/report/index.html)

> Mean 286.56 us 296.41 us 310.30 us
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/assets/async-mpsc-integer-8c882b0/async_std__channel__bounded/50/report/index.html)

> Mean 600.79 us 612.59 us 625.83 us
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/assets/async-mpsc-integer-8c882b0/ThingBuf/100/report/index.html)

> Mean 1.0596 ms 1.0744 ms 1.0884 ms
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/assets/async-mpsc-integer-8c882b0/tokio__sync__mpsc/100/report/index.html)

> Mean 366.22 us 384.49 us 406.17 us
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/assets/async-mpsc-integer-8c882b0/async_std__channel__bounded/100/report/index.html)

> It would be nice to do this while reusing those allocations.
>
> — [github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b…](https://github.com/hawkw/thingbuf/blob/3cccebfbc3f7cc01cebd23f78f1de8e1109b1d4b/README.md)

</details>

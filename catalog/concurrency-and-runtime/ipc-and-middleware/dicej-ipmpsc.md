# ipmpsc (shared-memory inter-process channel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Inter-process communication and messaging middleware](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> A shared-memory, multi-producer single-consumer IPC channel that moved 4K video frames between processes 11.6x faster than ipc-channel in its author's 2020 benchmark.

| | |
|---|---|
| **Beats** | ipc-channel (Servo's IPC crate, over Unix domain sockets on Linux): its typed serde channel and its raw bytes channel |
| **Claimed result** | bench_ipc_channel 16,013,621 ns/iter, bench_ipc_channel_bytes 4,777,240 ns/iter, bench_ipmpsc 1,380,406 ns/iter. ipmpsc 11.6x faster than ipc-channel's typed channel and 3.5x faster than its bytes channel (derived from page data). |
| **Workload** | Sending a serialized 3840-wide YUV frame (Y, U and V planes as serde_bytes) from a forked sender process to a receiver, per iteration. |
| **Metric** | time per message |
| **Hardware** | An Ubuntu laptop (CPU not stated) |
| **OS** | Ubuntu |
| **Toolchain** | Nightly Rust with libtest #[bench]; version not stated |
| **Measured** | 2020-12 |
| **Last commit** | 2022-06-10 |
| **Platforms** | Linux, macOS and other POSIX systems; Windows (added in 0.5 with semaphore-based condition variables) |
| **Install** | cargo add ipmpsc |
| **Links** | [repository](https://github.com/dicej/ipmpsc) · [documentation](https://docs.rs/ipmpsc) · [benchmark](https://github.com/dicej/ipmpsc/blob/eb1c8db311ca49bf0454eff4e4c055075a3b9595/README.md) |

## Verdict

Sending a 4K YUV video frame between processes took 1.38 ms with ipmpsc against 16.0 ms through ipc-channel's serde channel and 4.78 ms through its bytes channel, about 11.6x and 3.5x. The mechanism (a memory-mapped ring buffer with zero-copy deserialization, against socket transfers) supports the result, but it is one 2020 run on an unnamed laptop with large frames, the case most favourable to shared memory.

**Why tier C:** First-party libtest bench numbers from an "Ubuntu laptop" with no CPU or toolchain; the ipc-benchmarks crate is in the repository (nightly #[bench]).

## Use it when

- You stream large payloads (uncompressed frames, buffers) between processes on one machine and copies through sockets dominate

## Skip it when

- Processes do not trust each other: any process that can open the backing file can read or corrupt the ring buffer
- You need channels between machines, file descriptor passing or many receivers

## How it is fast

Senders and the receiver share a memory-mapped file used as a ring buffer, synchronised with interprocess mutexes and condition variables, and Receiver::zero_copy_context lets serde_bytes fields borrow straight from the mapping, so a large payload is written once and read in place rather than copied through a socket.

## What it costs

- Zero-copy reads hand out references into the shared file, which are only sound if every process obeys Rust's aliasing rules
- The ring buffer has a fixed capacity chosen at creation

## Problems with the evidence

- One run from December 2020 on an unnamed laptop, with large frames only; small-message latency is not compared
- Unmaintained since 2022

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> See the ipc-benchmarks subcrate for a few simple benchmarks that compare `ipmpsc` to `ipc_channel`'s high- and low-level interfaces. Here are the results from my Ubuntu laptop:
>
> — [github.com/dicej/ipmpsc/blob/eb1c8db311ca49bf0454eff4e4c055075a3b95…](https://github.com/dicej/ipmpsc/blob/eb1c8db311ca49bf0454eff4e4c055075a3b9595/README.md)

> test tests::bench_ipc_channel       ... bench:  16,013,621 ns/iter (+/- 932,033) test tests::bench_ipc_channel_bytes ... bench:   4,777,240 ns/iter (+/- 242,369) test tests::bench_ipmpsc            ... bench:   1,380,406 ns/iter (+/- 62,038)
>
> — [github.com/dicej/ipmpsc/blob/eb1c8db311ca49bf0454eff4e4c055075a3b95…](https://github.com/dicej/ipmpsc/blob/eb1c8db311ca49bf0454eff4e4c055075a3b9595/README.md)

> `ipmpsc::Receiver::zero_copy_context`, used in combination with [serde_bytes](https://github.com/serde-rs/bytes), is capable of supporting very high bandwidth, low latency transfers (e.g. uncompressed video frames).
>
> — [github.com/dicej/ipmpsc/blob/eb1c8db311ca49bf0454eff4e4c055075a3b95…](https://github.com/dicej/ipmpsc/blob/eb1c8db311ca49bf0454eff4e4c055075a3b9595/README.md)

> const LARGE: (usize, usize) = (3840, 2160);
>
> — [github.com/dicej/ipmpsc/blob/eb1c8db311ca49bf0454eff4e4c055075a3b95…](https://github.com/dicej/ipmpsc/blob/eb1c8db311ca49bf0454eff4e4c055075a3b9595/ipc-benchmarks/src/lib.rs)

</details>

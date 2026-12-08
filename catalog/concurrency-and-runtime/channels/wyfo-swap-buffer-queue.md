# swap-buffer-queue

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Buffering MPSC queue whose consumer takes the whole buffer at once; beat crossbeam-channel in four of five bounded tests on the author's fork of crossbeam's benchmark.

| | |
|---|---|
| **Beats** | crossbeam-channel bounded channels, in the author's fork of crossbeam's channel benchmarks (std::sync::mpsc has used the same implementation since Rust 1.67; it was not run separately) |
| **Claimed result** | Total time, crossbeam vs swap-buffer-queue: bounded1_mpsc 1.545s vs 1.763s, bounded1_spsc 1.652s vs 1.000s, bounded_mpsc 0.362s vs 0.137s, bounded_seq 0.190s vs 0.114s, bounded_spsc 0.115s vs 0.092s (about 0.88x, 1.65x, 2.6x, 1.67x and 1.25x) (ratios derived from page data). |
| **Workload** | crossbeam-channel's benchmark suite: 5_000_000 messages sent sequentially from one thread (seq), between one producer and one consumer (spsc) or from several producers to one consumer (mpsc), with capacity 1 or capacity equal to the message count. The swap-buffer-queue variant uses 20 producer threads for mpsc; crossbeam-channel's uses 4. |
| **Metric** | time |
| **Measured** | 2023-06 |
| **Last commit** | 2025-12-03 |
| **Platforms** | no_std core; std needed for the blocking and async SynchronizedQueue |
| **Install** | cargo add swap-buffer-queue |
| **Links** | [repository](https://github.com/wyfo/swap-buffer-queue) · [documentation](https://docs.rs/swap-buffer-queue) · [benchmark](https://github.com/wyfo/swap-buffer-queue/blob/46b23c3d0382b6b7ad50bb99ddba5f0a83c0a220/README.md) |

## Verdict

On a fork of crossbeam's own benchmark, swap-buffer-queue 0.1 beat crossbeam-channel in four of five bounded tests, by about 1.25x to 2.6x, and lost the capacity-1 MPSC test. The largest win, MPSC, ran 20 producer threads against crossbeam's 4, so that row is not like for like. The author adds that small capacities are penalised under high contention, and no hardware is given.

**Why tier C:** First-party table; the benchmark code is public in the author's crossbeam fork, but no CPU, OS, rustc version or date is stated beyond the June 2023 commit.

## Use it when

- A single consumer that processes messages in batches, such as a writer flushing to a socket or file
- Many producers sending into a queue with a large capacity

## Skip it when

- Very small capacities with several producers: it lost bounded1_mpsc (1.763s vs 1.545s) and the README warns high contention is penalised
- You need multiple consumers, or fairness between blocked producers: the README says SynchronizedQueue does not ensure the oldest blocked enqueuer goes first

## How it is fast

Producers reserve space in the current buffer through a single atomic integer and write into it in place; the consumer swaps in a second buffer and drains the first in one go, so per-message synchronization on the receive side disappears. Buffer types such as a Vec or a contiguous byte slice let the consumer write a batch straight to IO.

## What it costs

- Single consumer only, and all contention falls on one atomic integer.
- Consumers receive buffers rather than single messages, which changes the API compared with a channel.

## Problems with the evidence

- The swap-buffer-queue MPSC run used 20 producer threads, the crossbeam-channel one 4; only the seq and spsc rows compare the same work.
- Measured with swap-buffer-queue 0.1 in June 2023; the current release is 0.2.1. No hardware, OS or rustc version given.
- Only five of crossbeam's benchmark rows were run; MPMC, select and unbounded cases are not covered.

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> swap-buffer-queue is very performant – it's actually the fastest MPSC queue I know.
>
> — [github.com/wyfo/swap-buffer-queue/blob/46b23c3d0382b6b7ad50bb99ddba…](https://github.com/wyfo/swap-buffer-queue/blob/46b23c3d0382b6b7ad50bb99ddba5f0a83c0a220/README.md)

> | bounded1_mpsc | 1.545s    | 1.763s            | | bounded1_spsc | 1.652s    | 1.000s            | | bounded_mpsc  | 0.362s    | 0.137s            | | bounded_seq   | 0.190s    | 0.114s            | | bounded_spsc  | 0.115s    | 0.092s            |
>
> — [github.com/wyfo/swap-buffer-queue/blob/46b23c3d0382b6b7ad50bb99ddba…](https://github.com/wyfo/swap-buffer-queue/blob/46b23c3d0382b6b7ad50bb99ddba5f0a83c0a220/README.md)

> However, a large enough capacity is required to reach maximum performance; otherwise, high contention scenario may be penalized.
>
> — [github.com/wyfo/swap-buffer-queue/blob/46b23c3d0382b6b7ad50bb99ddba…](https://github.com/wyfo/swap-buffer-queue/blob/46b23c3d0382b6b7ad50bb99ddba5f0a83c0a220/README.md)

> const MESSAGES: usize = 5_000_000; const THREADS: usize = 20;
>
> — [github.com/wyfo/crossbeam/blob/427b91b4eaa9f799a9887091f191446b361a…](https://github.com/wyfo/crossbeam/blob/427b91b4eaa9f799a9887091f191446b361a4cbb/crossbeam-channel/benchmarks/swap-buffer-queue.rs)

> const MESSAGES: usize = 5_000_000; const THREADS: usize = 4;
>
> — [github.com/wyfo/crossbeam/blob/427b91b4eaa9f799a9887091f191446b361a…](https://github.com/wyfo/crossbeam/blob/427b91b4eaa9f799a9887091f191446b361a4cbb/crossbeam-channel/benchmarks/crossbeam-channel.rs)

> swap-buffer-queue = "0.1"
>
> — [github.com/wyfo/crossbeam/blob/427b91b4eaa9f799a9887091f191446b361a…](https://github.com/wyfo/crossbeam/blob/427b91b4eaa9f799a9887091f191446b361a4cbb/crossbeam-channel/benchmarks/Cargo.toml)

</details>

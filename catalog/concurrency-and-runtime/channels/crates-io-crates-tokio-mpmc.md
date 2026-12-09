# tokio-mpmc (async MPMC channel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · ⚪ unknown

> Async MPMC channel on crossbeam's ArrayQueue and tokio::sync::Notify, billed as 21x faster than tokio's mpsc on a single-threaded benchmark.

| | |
|---|---|
| **Beats** | tokio::sync::mpsc (bounded), with flume 0.11 alongside |
| **Claimed result** | non-io: tokio-mpsc-channel 1.39 ms, tokio-mpmc-channel 65.38 us (21.21x faster), tokio-mpmc-queue 168.86 us (8.21x faster), flume 773.68 us (1.79x faster); io: tokio-mpsc-channel 197.97 ms, tokio-mpmc-channel 46.32 ms (4.27x faster), tokio-mpmc-queue 46.83 ms (4.23x faster), flume 197.76 ms. |
| **Workload** | Criterion: 4 producer tasks send 10,000 u32 values in total through a channel of capacity 10,000 to 4 consumer tasks (1 consumer for tokio's mpsc), all spawned inside tokio_test::block_on; the io variant has each consumer open a file in append mode and write every message with blocking std::fs calls. |
| **Metric** | time per run of 10,000 messages |
| **Toolchain** | criterion 0.6, tokio-test 0.4, flume 0.11.1; rustc not stated |
| **Measured** | 2025-06 |
| **Platforms** | Any target Tokio supports |
| **Install** | cargo add tokio-mpmc |
| **Links** | [documentation](https://docs.rs/tokio-mpmc) · [benchmark](https://docs.rs/crate/tokio-mpmc/0.2.4/source/README.md) |

## Verdict

The README's 21.21x over tokio's mpsc (65.38 us vs 1.39 ms for 10,000 messages) comes from a benchmark that runs everything on tokio_test::block_on, a fresh current-thread runtime per iteration, so there is no parallelism or cross-thread contention; the mpsc case also has one consumer task while the tokio-mpmc case has four, and the capacity equals the message count, so no producer ever waits. The 'io' variant times blocking std::fs file opens and writes inside async tasks. Against flume, run the same way with four consumers, the gap is 11.8x.

**Why tier C:** First-party; the Criterion benchmark ships in the published crate, but no hardware, OS or compiler is given and the repository the crate names is not public.

## Use it when

- You need several async consumers pulling from one queue, which tokio::sync::mpsc does not offer without wrapping the receiver in a Mutex

## Skip it when

- You expect the 21x figure on a multi-threaded runtime: the benchmark never ran one
- A single consumer is enough: tokio's mpsc is maintained with Tokio itself and its behaviour under contention is well understood
- You need a maintained dependency: the source repository is not public

## How it is fast

Messages go into a bounded lock-free crossbeam ArrayQueue; tasks only touch a tokio Notify when the queue is full or empty, so a send or receive on a non-empty, non-full queue is a single CAS-based push or pop with no semaphore permit or waker bookkeeping. Tokio's bounded mpsc acquires a semaphore permit per send and links values through a block list.

## What it costs

- Bounded only, with the buffer preallocated by ArrayQueue at full capacity
- Wakeups go through Notify, so fairness between waiting producers or consumers differs from tokio's FIFO semaphore

## Problems with the evidence

- All variants run on a current-thread runtime created per iteration by tokio_test::block_on, so the numbers include runtime construction and exclude parallel contention
- tokio's mpsc gets one consumer task and tokio-mpmc four, so the work is split differently
- Channel capacity equals the number of messages, so backpressure is never exercised
- The io variant measures blocking filesystem calls made from async tasks, which is not representative of async I/O
- No hardware, OS or compiler is stated

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> | **`non-io`** | `1.39 ms` (✅ **1.00x**)       | `65.38 us` (🚀 **21.21x faster**)
>
> — [docs.rs/crate/tokio-mpmc/0.2.4/source/README.md](https://docs.rs/crate/tokio-mpmc/0.2.4/source/README.md)

> `168.86 us` (🚀 **8.21x faster**)
>
> — [docs.rs/crate/tokio-mpmc/0.2.4/source/README.md](https://docs.rs/crate/tokio-mpmc/0.2.4/source/README.md)

> `773.68 us` (✅ **1.79x faster**)
>
> — [docs.rs/crate/tokio-mpmc/0.2.4/source/README.md](https://docs.rs/crate/tokio-mpmc/0.2.4/source/README.md)

> | **`io`**     | `197.97 ms` (✅ **1.00x**)     | `46.32 ms` (🚀 **4.27x faster**)
>
> — [docs.rs/crate/tokio-mpmc/0.2.4/source/README.md](https://docs.rs/crate/tokio-mpmc/0.2.4/source/README.md)

> `46.83 ms` (🚀 **4.23x faster**)
>
> — [docs.rs/crate/tokio-mpmc/0.2.4/source/README.md](https://docs.rs/crate/tokio-mpmc/0.2.4/source/README.md)

> `197.76 ms` (✅ **1.00x faster**)
>
> — [docs.rs/crate/tokio-mpmc/0.2.4/source/README.md](https://docs.rs/crate/tokio-mpmc/0.2.4/source/README.md)

> use tokio_test::block_on;
>
> — [docs.rs/crate/tokio-mpmc/0.2.4/source/benches/queue_benchmark.rs](https://docs.rs/crate/tokio-mpmc/0.2.4/source/benches/queue_benchmark.rs)

> block_on(benchmark::run_non_io_mpsc_channel_benchmark::<
>
> — [docs.rs/crate/tokio-mpmc/0.2.4/source/benches/queue_benchmark.rs](https://docs.rs/crate/tokio-mpmc/0.2.4/source/benches/queue_benchmark.rs)

> queue_size: 10_000,             num_producers: 4,             num_consumers: 4,
>
> — [docs.rs/crate/tokio-mpmc/0.2.4/source/benches/benchmark/mod.rs](https://docs.rs/crate/tokio-mpmc/0.2.4/source/benches/benchmark/mod.rs)

> pub async fn run_non_io_mpsc_channel_benchmark<Q: QueueBenchmark>(config: &BenchmarkConfig) {     let (tx, mut rx) = mpsc::channel(config.queue_size);
>
> — [docs.rs/crate/tokio-mpmc/0.2.4/source/benches/benchmark/mod.rs](https://docs.rs/crate/tokio-mpmc/0.2.4/source/benches/benchmark/mod.rs)

> let _ = std::fs::OpenOptions::new()                         .append(true)                         .create(true)                         .open("bench_output.txt")
>
> — [docs.rs/crate/tokio-mpmc/0.2.4/source/benches/benchmark/mod.rs](https://docs.rs/crate/tokio-mpmc/0.2.4/source/benches/benchmark/mod.rs)

> pub fn block_on<F: std::future::Future>(future: F) -> F::Output {     use tokio::runtime;      let rt = runtime::Builder::new_current_thread()
>
> — [docs.rs/crate/tokio-test/0.4.4/source/src/lib.rs](https://docs.rs/crate/tokio-test/0.4.4/source/src/lib.rs)

> use crossbeam_queue::ArrayQueue; use tokio::sync::Notify;
>
> — [docs.rs/crate/tokio-mpmc/0.2.4/source/src/channel.rs](https://docs.rs/crate/tokio-mpmc/0.2.4/source/src/channel.rs)

</details>

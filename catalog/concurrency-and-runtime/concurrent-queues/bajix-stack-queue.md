# stack-queue (TaskQueue auto-batching)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Concurrent and work-stealing queues](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Thread-local auto-batching queue for Tokio that batched 16 echo tasks in 255 ns against 551 to 657 ns for crossbeam, flume and tokio::mpsc batching loops.

| | |
|---|---|
| **Beats** | Hand-built batching loops over crossbeam-deque, flume and tokio::sync::mpsc, each answering through a tokio oneshot |
| **Claimed result** | Batching 16 tasks: crossbeam 576.33 ns (1.00x), flume 656.54 ns (1.14x slower), TaskQueue 255.33 ns (2.26x faster), tokio::mpsc 551.48 ns (1.05x faster). TaskQueue vs tokio::mpsc is 2.16x (derived from page data) |
| **Workload** | join_all over 16 async calls that each enqueue a u64 and await the echoed value, on a Tokio current_thread runtime |
| **Metric** | time per batch (ns, Criterion) |
| **Hardware** | Apple M3 Max (from a commit message; not stated in the README) |
| **Toolchain** | cargo bench with Criterion 0.5, fat LTO, codegen-units=1, jemalloc as global allocator |
| **Measured** | 2024-03 |
| **Last commit** | 2024-11-16 |
| **Platforms** | Tokio only; best with the async-local barrier-protected runtime |
| **Install** | cargo add stack-queue |
| **Links** | [repository](https://github.com/Bajix/stack-queue) · [documentation](https://docs.rs/stack-queue) · [benchmark](https://github.com/Bajix/stack-queue/blob/d38df875fc3876e993c73f7f984ab3d9583f4352/README.md) |

## Verdict

The published table holds: batching 16 echo tasks took 255 ns with TaskQueue against 551 to 657 ns for the channel-based loops. But it is a single row (batch size 16) on a current-thread Tokio runtime with a no-op batch body, the baselines are the author's own reactor loops rather than any standard batching library, and the crate has had no commit since November 2024.

**Why tier C:** First-party; the Criterion harness and all four baselines are in the repository, but the README states no hardware, OS or rustc version (a 2024-03-29 commit titled "Update benchmarks (M3 Max)" suggests an Apple M3 Max) and shows only one of the seven batch sizes measured.

## Use it when

- You batch many small async requests per worker thread (DataLoader-style database or RPC batching) on Tokio
- You can adopt the local_queue macro and, ideally, the async-local barrier-protected runtime

## Skip it when

- You are not on Tokio, or cannot use thread-local queues
- Your batch work is dominated by I/O, where a few hundred nanoseconds of queueing overhead does not matter

## How it is fast

Each worker thread owns a fixed circular buffer; tasks are written into slots and the first task in a range negotiates exclusive access to batch everything enqueued so far, so there is no channel hop, no separate collector task and no per-batch Vec allocation.

## What it costs

- Tied to Tokio and thread-local storage; tasks must not outlive worker threads unless the barrier-protected runtime is used, otherwise it falls back to Box::leak
- Fixed-capacity per-thread buffers

## Problems with the evidence

- One batch size (16) of the seven benchmarked is published, with a no-op batch body
- All baselines are the author's own batching loops built on channels plus tokio oneshot, not established batching crates
- Measured on a single-threaded current_thread runtime; multi-threaded behaviour is not shown
- Hardware comes only from a commit message; no OS or rustc version
- No commits since November 2024

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> ## Benchmark results // batching 16 tasks
>
> — [github.com/Bajix/stack-queue/blob/d38df875fc3876e993c73f7f984ab3d95…](https://github.com/Bajix/stack-queue/blob/d38df875fc3876e993c73f7f984ab3d9583f4352/README.md)

> | `576.33 ns` (✅ **1.00x**) | `656.54 ns` (❌ *1.14x slower*)   | `255.33 ns` (🚀 **2.26x faster**) | `551.48 ns` (✅ **1.05x faster**)  |
>
> — [github.com/Bajix/stack-queue/blob/d38df875fc3876e993c73f7f984ab3d95…](https://github.com/Bajix/stack-queue/blob/d38df875fc3876e993c73f7f984ab3d9583f4352/README.md)

> let rt = Builder::new_current_thread().build().unwrap();
>
> — [github.com/Bajix/stack-queue/blob/d38df875fc3876e993c73f7f984ab3d95…](https://github.com/Bajix/stack-queue/blob/d38df875fc3876e993c73f7f984ab3d9583f4352/crates/bencher/src/bench.rs)

> static GLOBAL: jemallocator::Jemalloc = jemallocator::Jemalloc;
>
> — [github.com/Bajix/stack-queue/blob/d38df875fc3876e993c73f7f984ab3d95…](https://github.com/Bajix/stack-queue/blob/d38df875fc3876e993c73f7f984ab3d9583f4352/crates/bencher/src/bench.rs)

> let (tx, mut rx) = mpsc::unbounded_channel::<(u64, oneshot::Sender<u64>)>();
>
> — [github.com/Bajix/stack-queue/blob/d38df875fc3876e993c73f7f984ab3d95…](https://github.com/Bajix/stack-queue/blob/d38df875fc3876e993c73f7f984ab3d9583f4352/crates/bencher/src/tokio.rs)

</details>

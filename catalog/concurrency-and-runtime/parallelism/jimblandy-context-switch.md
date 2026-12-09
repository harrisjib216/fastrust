# context-switch (Tokio async tasks vs kernel threads)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Data parallelism](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · No open-source license · `Rust` · 🟡 stale

> Benchmarks of Tokio async tasks against kernel threads: 0.2 vs 1.7 µs switches and 20x less memory, but only 30% faster end to end on a pipe brigade.

| | |
|---|---|
| **Beats** | One std::thread per task blocking on pipes (Linux kernel threads) |
| **Claimed result** | Context switch 'around 0.2µs between async tasks, versus 1.7µs between kernel threads'; task creation '~0.3µs' vs '~17µs'; 500-task brigade 18.19s vs 26.91s elapsed ('a 30% speedup'), threads pinned to one core 17.37s; memory about 0.4KiB vs 9.5KiB per task |
| **Workload** | 500 tasks connected by pipes passing one byte along a bucket brigade for 10,000 iterations, plus task-creation and memory-per-task measurements |
| **Metric** | Elapsed time, per-switch and per-creation time, resident memory per task |
| **Hardware** | Laptop with 4 cores, two-way hyper-threading, 32 GiB RAM |
| **OS** | Linux (Fedora) |
| **Measured** | 2020-05 |
| **Last commit** | 2024-11-15 |
| **Platforms** | Linux |
| **Install** | Benchmark repository; cargo run --release in each directory |
| **Links** | [repository](https://github.com/jimblandy/context-switch) · [benchmark](https://github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe31a74b4118de14/README.md) |

## Verdict

Jim Blandy's microbenchmarks show async tasks switching in about 0.2 µs against 1.7 µs for kernel threads and spawning in about 0.3 µs against 17 µs, but end to end a 500-task pipe brigade ran only 30% faster async (18.19 s vs 26.91 s), the gap vanished when the threaded version was pinned to one core (17.37 s), and both converge at 1.7 µs when switches are driven by I/O readiness. The clearer win is memory: about 0.4 KiB per async task against 9.5 KiB per thread.

**Why tier B:** Independent of the Tokio authors, with public code and the laptop described (4 cores, 32 GiB, Linux), but no CPU model or rustc version, and the timings date from 2020 (Tokio 0.2).

## Use it when

- Tens or hundreds of thousands of mostly idle connections, where per-task memory and creation cost dominate

## Skip it when

- A few hundred I/O-bound workers: threads are within about 30% and simpler
- CPU-bound work, which neither model speeds up

## How it is fast

Async tasks switch in user space inside the executor and their futures are sized exactly, so there is no kernel context switch or thread stack per task; when readiness must come from epoll, the kernel cost returns.

## What it costs

- Async adds executor overhead, colouring of functions and harder debugging

## Problems with the evidence

- 2020 measurements with Tokio 0.2 on an unspecified laptop CPU
- The author could not explain why pinning threads to one core removed the async advantage
- No licence file, so the code is reference-only

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> A context switch takes around 0.2µs between async tasks, versus 1.7µs between kernel threads. But this advantage goes away if the context switch is due to I/O readiness: both converge to 1.7µs.
>
> — [github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe…](https://github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe31a74b4118de14/README.md)

> Creating a new task takes ~0.3µs for an async task, versus ~17µs for a new kernel thread.
>
> — [github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe…](https://github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe31a74b4118de14/README.md)

> The programs `thread-brigade` and `async-brigade` each create 500 tasks connected by pipes (like a “bucket brigade”) and measure how long it takes to propagate a single byte from the first to the last.
>
> — [github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe…](https://github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe31a74b4118de14/README.md)

> 9.83user 8.33system 0:18.19elapsed 99%CPU
>
> — [github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe…](https://github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe31a74b4118de14/README.md)

> 9.14user 27.88system 0:26.91elapsed 137%CPU
>
> — [github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe…](https://github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe31a74b4118de14/README.md)

> In these runs, I'm seeing 18.19s / 26.91s ≅ 0.68 or a 30% speedup from going async.
>
> — [github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe…](https://github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe31a74b4118de14/README.md)

> 4.81user 12.50system 0:17.37elapsed 99%CPU
>
> — [github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe…](https://github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe31a74b4118de14/README.md)

> Per-thread resident memory use in `thread-brigade` is about 9.5KiB, whereas per-async-task memory use in `async-brigade` is around 0.4KiB, a factor of ~20.
>
> — [github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe…](https://github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe31a74b4118de14/README.md)

> laptop to run 80,000 threads (4 core, two way HT, 32GiB)
>
> — [github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe…](https://github.com/jimblandy/context-switch/blob/692fcf07024861fecf1c08bfbe31a74b4118de14/README.md)

</details>

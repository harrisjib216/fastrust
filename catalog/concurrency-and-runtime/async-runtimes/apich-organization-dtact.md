# Dtact

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Async runtimes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with assembly context switchers); C FFI` · `MIT OR Apache-2.0` · 🟢 active

> Stackful-fiber async runtime; spawns batches of tasks 2.6-6.3x faster than Tokio in its own microbenchmarks, but yields about 4.4x slower.

| | |
|---|---|
| **Beats** | Tokio's multi-threaded runtime |
| **Claimed result** | Spawn and run a batch of tasks, mean: 1M tasks 104.92 ms vs Tokio 662.11 ms (6.31x faster); 100k 11.807 ms vs 63.067 ms (5.34x); 10k 2.0144 ms vs 5.2986 ms (2.63x); 1k 157.731 µs vs 750.891 µs (4.76x). Work deflection (hot core): 10M 1.6792 s vs 6.9386 s (4.13x); 2.31x-2.84x at 10k and 100k. Yield, 10 tasks × 100 yield_now: 827.511 µs vs 187.731 µs (~4.41x slower) |
| **Workload** | Microbenchmarks: spawn and complete N tasks; dispatch under a deliberate load imbalance across cores; 10 tasks each calling yield_now 100 times |
| **Metric** | wall time (mean with lower and upper bounds) |
| **Measured** | 2026-05 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Native context switching on x86_64, AArch64, RISC-V 64 and LoongArch64; Linux is the primary target; MSRV 1.98.1 |
| **Install** | cargo add dtact |
| **Links** | [repository](https://github.com/Apich-Organization/dtact) · [documentation](https://dtact.apich.org/) · [benchmark](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278) |

## Verdict

The numbers are microbenchmarks of scheduler mechanics: spawning batches of empty tasks (2.63x-6.31x faster than Tokio) and a synthetic hot-core dispatch test (2.31x-4.13x). Yield is about 4.41x slower than Tokio, and the README itself recommends its Tokio-backed mode for workloads with many short-lived connections. No I/O or application benchmark, no hardware stated, the figures come from the v0.2.2 announcement (crate now 0.3.1), and the runtime leans heavily on unsafe and naked assembly.

**Why tier C:** First-party figures from a CI run with min/mean/max bounds; the machine, toolchain and benchmark code version are not stated in the post.

## Use it when

- Workloads that spawn very large numbers of tasks, where spawn cost dominates
- You need stackful coroutines that C or C++ code can launch and await through FFI

## Skip it when

- Yield-heavy code or many short-lived connections: yield was about 4.4x slower than Tokio, and the README points such workloads to its Tokio mode
- You need the maturity and ecosystem of Tokio
- You cannot accept extensive unsafe code and naked assembly

## How it is fast

Fiber stacks come from a pre-allocated lock-free context arena, so spawning does not hit the heap, and small futures are placed directly on the fiber's stack. Workers exchange work through bounded lock-free mailboxes in a peer-to-peer mesh instead of a global work-stealing queue.

## What it costs

- Each task has its own stack, so memory per task is higher than Tokio's state machines
- A full register context switch on every yield

## Problems with the evidence

- Measured on v0.2.2 in a CI run; hardware not stated and no newer numbers published
- Microbenchmarks only; no network or file I/O workload
- The authors describe the project as highly experimental

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-09</summary>

> A detailed benchmark report and CI run links can also be found on the official website
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> Dtact 103.92 ms 104.92 ms 105.94 ms 6.31x faster
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 662.11 ms
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 1M
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 11.807 ms
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 63.067 ms
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 5.34x faster
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 2.0144 ms
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 5.2986 ms
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 2.63x faster
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 157.731 µs
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 750.891 µs
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 4.76x faster
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> This test measures the time taken for 10 concurrent tasks to perform 100 cooperative yield_now operations each.
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 827.511 µs
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 187.731 µs
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> ~4.41x slower
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 1.6792 s
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 6.9386 s
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 4.13x faster
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 2.84x faster
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> 2.31x faster
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> The extensive use of unsafe and naked assembly in dtact may cause some doubt about this project
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> This means that raw yield efficiency is naturally heavier compared to stackless runtimes like Tokio.
>
> — [github.com/Apich-Organization/dtact/blob/3b8c83d408d18dd4e4eafa1129…](https://github.com/Apich-Organization/dtact/blob/3b8c83d408d18dd4e4eafa1129c23bf7fa31b146/README.md)

> Prefer this when your workload is dominated by **large numbers of short-lived connections**: Tokio's centralized, stackless reactor amortizes connection churn more efficiently than a decentralized, stackful design.
>
> — [github.com/Apich-Organization/dtact/blob/3b8c83d408d18dd4e4eafa1129…](https://github.com/Apich-Organization/dtact/blob/3b8c83d408d18dd4e4eafa1129c23bf7fa31b146/README.md)

</details>

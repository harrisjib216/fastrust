# swap-queue (buffer-swapping batch queue, against crossbeam-deque and tokio mpsc)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Concurrent and work-stealing queues](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Thread-owned queue whose stealer takes the whole buffer at once; its own published data shows a 4-8% batching win over crossbeam-deque, not 11-19%.

| | |
|---|---|
| **Beats** | crossbeam_deque::Worker (FIFO) and tokio::sync::mpsc unbounded channels, used to batch async requests |
| **Claimed result** | README: batching ~11-19% faster than crossbeam_deque::Worker and ~28-45% faster than tokio::sync::mpsc. Published Criterion means (derived from page data): 64 tasks 23.34 vs 24.77 (crossbeam) vs 26.36 us (tokio), and 1024 tasks 703.2 vs 730.8 vs 743.6 us, i.e. 1.04-1.08x over crossbeam (derived from page data) |
| **Workload** | Async request batching: N tasks each push a (value, oneshot sender) into a thread-local queue; one spawned task takes the whole batch and answers every request (batch sizes 1 to 4096) |
| **Metric** | Criterion mean time per batch round-trip |
| **Hardware** | AWS t4g.medium (2 vCPU Graviton2, ARM) |
| **OS** | Linux (AMI ami-06391d741144b83c2) |
| **Toolchain** | jemalloc global allocator; Rust version not stated |
| **Measured** | 2021-11 |
| **Last commit** | 2022-06-10 |
| **Platforms** | Any platform with std (lock-free atomics) |
| **Install** | cargo add swap-queue |
| **Links** | [repository](https://github.com/Bajix/swap-queue-rs) · [documentation](https://docs.rs/swap-queue) · [benchmark](https://github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea02e12cb32203de626/Batching/swap-queue/64/new/estimates.json) |

## Verdict

The README says batching is ~11-19% faster than crossbeam-deque and ~28-45% faster than tokio mpsc, but the Criterion estimates the author published for the same benchmark show about 4-8% over crossbeam and 7-17% over tokio for 64 to 1024 tasks (derived from page data). The win is real but small, measured on one 2-vCPU ARM instance, and the crate has not been released since November 2021.

**Why tier C:** First-party: the benchmark code is in the repo and raw Criterion output is in a companion repo, and the instance type is named, but no toolchain is stated and the README's percentages don't match the published estimates.

## Use it when

- You batch requests per thread (e.g. a DataLoader-style database batcher) and want the whole batch taken in one step

## Skip it when

- General work-stealing or MPMC queues: push alone is slower than crossbeam_deque::Worker per the README
- You need a maintained crate

## How it is fast

The stealer swaps out the entire buffer in one atomic step, so taking a batch is constant time regardless of size, instead of stealing items one by one.

## What it costs

- Worker is !Sync and must be thread-local

## Problems with the evidence

- README percentages are larger than the Criterion estimates in the companion benchmark repo
- At 4096 tasks tokio mpsc's mean (7373.9 us) was below swap-queue's (7473.9 us) in the same data
- One 2-vCPU ARM instance; most of each measured round-trip is oneshot and scheduler overhead shared by all variants

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> overall batching performance is around ~11-19% faster than [`crossbeam_deque::Worker`](https://docs.rs/crossbeam-deque/0.8.1/crossbeam_deque/struct.Worker.html), and ~28-45% faster than [`tokio::sync::mpsc`](https://docs.rs/tokio/1.14.0/tokio/sync/mpsc/index.html) on ARM
>
> — [github.com/Bajix/swap-queue-rs/blob/3a3fafdfb85e20c9c0da74dc01978eb…](https://github.com/Bajix/swap-queue-rs/blob/3a3fafdfb85e20c9c0da74dc01978eb07e8305d9/README.md)

> Benchmarks ran on t4g.medium using ami-06391d741144b83c2
>
> — [github.com/Bajix/swap-queue-rs/blob/3a3fafdfb85e20c9c0da74dc01978eb…](https://github.com/Bajix/swap-queue-rs/blob/3a3fafdfb85e20c9c0da74dc01978eb07e8305d9/README.md)

> "point_estimate":23343.48242047745
>
> — [github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea…](https://github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea02e12cb32203de626/Batching/swap-queue/64/new/estimates.json)

> "point_estimate":24773.76990539958
>
> — [github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea…](https://github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea02e12cb32203de626/Batching/crossbeam/64/new/estimates.json)

> "point_estimate":26364.653544847526
>
> — [github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea…](https://github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea02e12cb32203de626/Batching/tokio__mpsc/64/new/estimates.json)

> "point_estimate":703170.4893991883
>
> — [github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea…](https://github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea02e12cb32203de626/Batching/swap-queue/1024/new/estimates.json)

> "point_estimate":730776.4739033498
>
> — [github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea…](https://github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea02e12cb32203de626/Batching/crossbeam/1024/new/estimates.json)

> "point_estimate":7373869.593333331
>
> — [github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea…](https://github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea02e12cb32203de626/Batching/tokio__mpsc/4096/new/estimates.json)

> "point_estimate":7473916.753333334
>
> — [github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea…](https://github.com/Bajix/swap-queue-benchmarks/blob/81e676ed51c78f2bb2accea02e12cb32203de626/Batching/swap-queue/4096/new/estimates.json)

> // crossbeam_deque::Worker could be patched to return slot written, so we're going to give this the benefit of that potential optimization
>
> — [github.com/Bajix/swap-queue-rs/blob/3a3fafdfb85e20c9c0da74dc01978eb…](https://github.com/Bajix/swap-queue-rs/blob/3a3fafdfb85e20c9c0da74dc01978eb07e8305d9/benches/bench.rs)

</details>

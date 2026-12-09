# affinitypool (sharded blocking-task pool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Thread pools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> SurrealDB's pool for blocking work from async code; up to 6.9x tokio's spawn_blocking with several producers, but rayon wins single-task round trips.

| | |
|---|---|
| **Beats** | tokio::task::spawn_blocking and the threadpool crate it was forked from (blocking::unblock and rayon::ThreadPool::spawn also measured) |
| **Claimed result** | Criterion midpoints, affinitypool vs tokio spawn_blocking vs threadpool: multi_producer/2p_4w 195.9 µs vs 1.35 ms vs 444.3 µs; multi_producer/8p_4w 1.08 ms vs 3.92 ms vs 4.18 ms; spawn_overhead/1w/10000 1.46 ms vs 1.81 ms vs 1.55 ms; spawn_overhead/4w/10000 2.20 ms vs 6.44 ms vs 2.02 ms; multi_producer/8p_1w 2.06 ms vs 4.47 ms vs 1.62 ms; round_trip/1w 6.71 µs vs 7.11 µs vs 7.72 µs, with rayon at 965 ns. The README states a 6.9× lead over tokio on multi_producer/2p_4w. |
| **Workload** | Submitting N closures and awaiting each (spawn_overhead), submit-and-await one at a time (round_trip), and P concurrent producers each pushing 1k tasks (multi_producer), with 1, 4 or 8 workers |
| **Metric** | total time per batch (Criterion midpoint estimate) |
| **Hardware** | "a quiet Linux bench machine" (not specified) |
| **OS** | Linux |
| **Last commit** | 2026-09-26 |
| **Platforms** | Any Rust target with std threads |
| **Install** | cargo add affinitypool |
| **Links** | [repository](https://github.com/surrealdb/affinitypool) · [documentation](https://docs.rs/affinitypool) · [benchmark](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md) |

## Verdict

The current README's run has affinitypool ahead of tokio's spawn_blocking in 16 of 17 rows, by up to 6.9x with two producers feeding four workers, but rayon wins single-task round trips by 7x and threadpool wins two rows (derived from page data). The figures are Criterion --quick runs on an unnamed machine, and the README published with the same 0.8.0 crate on crates.io reported an earlier run in which tokio still led the single-task four-worker cases.

**Why tier C:** First-party Criterion comparison with the workloads described, but --quick runs, no CPU, rustc version or date, and two README revisions with different numbers.

## Use it when

- Several async tasks or threads hand blocking work, such as file or storage I/O, to a dedicated pool at the same time
- You want a bounded, dedicated pool for blocking work instead of tokio's shared one

## Skip it when

- Work is submitted one task at a time and awaited before the next: rayon's pool returned in 965 ns against 6.71 µs
- A single producer fans out large batches to four workers, where threadpool's single queue was faster

## How it is fast

Tasks go through a sharded lock-free queue: each producer thread hashes its thread ID once and always pushes to the same shard, so concurrent producers do not contend on one queue head, while each worker prefers its own shard and steals from the others before parking. A task spawned from a worker goes straight to that worker's local deque.

## What it costs

- Producers pay for shard routing; workers scan other shards before parking

## Problems with the evidence

- Criterion --quick runs on an unnamed machine, by the crate's maintainers
- The README shipped with the published 0.8.0 crate reports an earlier run with different numbers, in which tokio led the single-task four-worker cases

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Numbers are criterion midpoint estimates from `--quick` runs on a quiet Linux bench machine.
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> | Benchmark | affinitypool | tokio | blocking† | rayon | threadpool |
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> **195.9 µs** | 1.35 ms | 5.47 ms | 388.5 µs | 444.3 µs |
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> **1.08 ms** | 3.92 ms | 29.03 ms | 2.34 ms | 4.18 ms |
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> **1.46 ms** | 1.81 ms | 27.43 ms | 7.85 ms | 1.55 ms |
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> | `spawn_overhead/4w/10000` | 2.20 ms | 6.44 ms | 27.43 ms | 8.76 ms |
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> **2.02 ms** |
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> | `multi_producer/8p_1w` | 2.06 ms | 4.47 ms | 29.03 ms | 5.44 ms |
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> **1.62 ms** |
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> | `round_trip/1w` | 6.71 µs | 7.11 µs | 6.98 µs |
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> **965 ns** | 7.72 µs |
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> with up to a 6.9× lead on multi-producer contention (`multi_producer/2p_4w`)
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> Tasks are delivered through a sharded, lock-free queue. Each producer thread routes consistently to its own shard, so concurrent producers' traffic stays isolated and contention stays low, while idle workers steal across shards to stay busy.
>
> — [github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a7…](https://github.com/surrealdb/affinitypool/blob/3c123ead2011a7e91c7c88adf2a744188446218c/README.md)

> affinitypool wins or ties on most workloads, including a 3.4× lead on <code>multi_producer/8p_4w</code>. Tokio still leads on the single-task <code>4w</code> cases.
>
> — [static.crates.io/readmes/affinitypool/affinitypool-0.8.0.html](https://static.crates.io/readmes/affinitypool/affinitypool-0.8.0.html)

</details>

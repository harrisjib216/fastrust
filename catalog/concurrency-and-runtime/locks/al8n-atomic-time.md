# atomic-time (AtomicDuration, AtomicInstant, AtomicSystemTime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Atomic Duration, Instant and SystemTime on 128-bit atomics; loads 2x to 4x faster than std's RwLock alone and hundreds of times faster beside other readers.

| | |
|---|---|
| **Beats** | std::sync::RwLock<Duration>, RwLock<Instant> and RwLock<SystemTime> (parking_lot::RwLock and ArcSwap also measured) |
| **Claimed result** | AtomicDuration vs std::sync::RwLock: single-thread load 1.04 ns vs 4.44 ns, store 0.72 ns vs 2.26 ns, read with 4 other readers 1.08 ns vs 411.2 ns, load under 4 writers 4.44 ns vs 89.0 ns, store under 4 writers 10.7 ns vs 36.8 ns. AtomicInstant: load 2.16 ns vs 4.48 ns, store 3.52 ns vs 2.28 ns, contended read 2.17 ns vs 422.3 ns, contended store 22.7 ns vs 76.9 ns. AtomicSystemTime: store 3.41 ns vs 2.31 ns, contended read 1.28 ns vs 554.2 ns. ArcSwap<Duration> stores took 86.5 ns. Loads alongside 4 readers are 195x to 433x faster than std's RwLock (derived from page data). |
| **Workload** | Criterion micro-benchmarks of load and store on one thread, a load while 4 background threads read, a load while 4 background threads write, and a store while 4 background threads write |
| **Metric** | time per operation |
| **Hardware** | Apple M4 Pro |
| **Last commit** | 2026-11-10 |
| **Platforms** | Lock-free where the target has native 128-bit atomics; elsewhere portable-atomic may fall back to a global lock. AtomicDuration works in no_std |
| **Install** | cargo add atomic-time |
| **Links** | [repository](https://github.com/al8n/atomic-time) · [documentation](https://docs.rs/atomic-time) · [benchmark](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/README.md) |

## Verdict

On the author's Apple M4 Pro the atomic types beat std's RwLock in 13 of the 15 measured cells, by 2.1x to 4.3x on uncontended loads, 195x to 433x on loads alongside 4 reading threads and 5.9x to 20x on loads while 4 threads write (derived from page data). The two losses are single-threaded stores of Instant and SystemTime, where std's RwLock took about 2.3 ns against about 3.5 ns.

**Why tier C:** First-party Criterion benchmarks with the bench code in the repository and the CPU named, but no OS, rustc version or date, and only one machine.

## Use it when

- A timestamp or timeout is shared between threads and read often, such as a last-seen time, a deadline or a configurable interval
- Readers must not stall behind a writer

## Skip it when

- The target has no native 128-bit atomics, where portable-atomic may take a global lock
- The time value has to change together with other fields; a lock around the whole struct keeps them consistent

## How it is fast

Each time value is packed into one 128-bit integer and kept in portable-atomic's AtomicU128, so a load or store is a single atomic instruction where the target has one, with no lock word for readers and writers to fight over. Readers never write shared memory, so concurrent readers do not bounce a cache line the way RwLock's reader count does.

## What it costs

- 128-bit atomics only; compound updates go through compare_exchange or fetch_update loops
- AtomicInstant values use a process-local base and cannot be serialized

## Problems with the evidence

- One machine, an aarch64 Apple M4 Pro with native 128-bit atomics; x86-64 needs cmpxchg16b, which the README does not benchmark
- The author's own benchmarks, with no OS, rustc version or date
- Single-threaded stores of Instant and SystemTime were slower than std's RwLock

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Run with `cargo bench` in the `benchmark/` directory. Apple M4 Pro.
>
> — [github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f7…](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/README.md)

> | Implementation | Single-thread load | Single-thread store | Contended read | Load under write contention | Contended store |
>
> — [github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f7…](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/README.md)

> | `AtomicDuration` | 1.04 ns | 0.72 ns | 1.08 ns | 4.44 ns | 10.7 ns |
>
> — [github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f7…](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/README.md)

> | `ArcSwap<Duration>` | 2.30 ns | 86.5 ns | 2.38 ns | 15.5 ns | 1,400 ns |
>
> — [github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f7…](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/README.md)

> | `std::sync::RwLock` | 4.44 ns | 2.26 ns | 411.2 ns | 89.0 ns | 36.8 ns |
>
> — [github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f7…](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/README.md)

> | `AtomicInstant` | 2.16 ns | 3.52 ns | 2.17 ns | 14.97 ns | 22.7 ns |
>
> — [github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f7…](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/README.md)

> | `std::sync::RwLock` | 4.48 ns | 2.28 ns | 422.3 ns | 87.7 ns | 76.9 ns |
>
> — [github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f7…](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/README.md)

> | `AtomicSystemTime` | 1.26 ns | 3.41 ns | 1.28 ns | 8.89 ns | 27.1 ns |
>
> — [github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f7…](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/README.md)

> | `std::sync::RwLock` | 4.69 ns | 2.31 ns | 554.2 ns | 84.4 ns | 38.7 ns |
>
> — [github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f7…](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/README.md)

> > **Contended read** = 4 background threads also reading; **Load under write contention** = 4 background threads writing, load measured on main thread; **Contended store** = 4 background threads writing, store measured on main thread. All numbers from Apple M4 Pro.
>
> — [github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f7…](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/README.md)

> They are lock-free on platforms with native `AtomicU128` support; otherwise, [`portable-atomic`](https://crates.io/crates/portable-atomic) may fall back to a global lock.
>
> — [github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f7…](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/README.md)

> let sr = std::sync::RwLock::new(INIT);
>
> — [github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f7…](https://github.com/al8n/atomic-time/blob/8c16d66c39646534ca3ee8046b0aec54f748da6f/benchmark/benches/duration.rs)

</details>

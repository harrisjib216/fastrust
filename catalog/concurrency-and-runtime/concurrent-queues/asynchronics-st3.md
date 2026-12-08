# St3 (bounded work-stealing queues)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Concurrent and work-stealing queues](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Fixed-capacity lock-free work-stealing queues (FIFO and a novel LIFO) that match or beat crossbeam-deque in the author's 2022 benchmarks, mostly in LIFO mode and on larger batches.

| | |
|---|---|
| **Beats** | crossbeam-deque 0.8 (unbounded Chase-Lev deque) Worker/Stealer in FIFO and LIFO mode; a vendored copy of Tokio's bounded run queue is the other column |
| **Claimed result** | Intel i5-7200U, criterion: 64 pushes then 64 pops, St³ FIFO 841 ns and LIFO 830 ns vs Crossbeam Deque FIFO 835 ns and LIFO 1346 ns; 256 items, St³ FIFO 3383 ns and LIFO 3370 ns vs Crossbeam Deque FIFO 5282 ns and LIFO 7306 ns; toy executor with 4 workers, St³ FIFO 216 µs and LIFO 222 µs vs Crossbeam Deque FIFO 321 µs and LIFO 301 µs (FIFO about 1.0x, 1.56x and 1.49x; LIFO about 1.6x, 2.2x and 1.36x) (ratios derived from page data). Tokio's queue: 834 ns, 3280 ns and 254 µs. |
| **Workload** | Single-threaded push of 64 (or 256) usize items followed by as many pops, with no stealing; and a synthetic executor where 4 workers each start with 1 to 256 pseudo-randomly chosen tasks, each re-injected 1 to 100 times, stealing half of a victim's queue up to 32 tasks. |
| **Metric** | time |
| **Hardware** | Intel Core i5-7200U |
| **Measured** | 2022-11 |
| **Last commit** | 2024-09-08 |
| **Platforms** | Targets with 32-bit or 64-bit atomics; no_std-compatible core with crossbeam-utils |
| **Install** | cargo add st3 |
| **Links** | [repository](https://github.com/asynchronics/st3) · [documentation](https://docs.rs/st3) · [benchmark](https://github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4ea389cd/README.md) |

## Verdict

In the author's 2022 tables St3 ties crossbeam-deque FIFO on a 64-item push/pop batch and is about 1.6x to 2.2x faster in LIFO mode or with 256 items. In a toy 4-worker executor it is about 1.4x to 1.5x faster, a benchmark the author says must be taken with a grain of salt. Part of the win comes from being bounded: St3 never grows its buffer, so it is not a drop-in replacement for crossbeam-deque. Tokio's queue, the design St3 builds on, is as fast in every row.

**Why tier C:** First-party README tables with the CPU named and the criterion benchmarks in the repository; no rustc version, OS or flags are stated, and the numbers date from November 2022.

## Use it when

- Writing a scheduler that already has a global injector queue to absorb overflow when a worker's local queue is full
- You want a LIFO local queue (newest task first) with cheap FIFO stealing

## Skip it when

- You need an unbounded deque: St3 rejects pushes once full, and crossbeam-deque grows instead
- Small FIFO batches, where crossbeam-deque was just as fast (835 ns vs 841 ns)
- Mission-critical code: the README warns the LIFO queue is a new algorithm whose soundness issues may not all have been caught

## How it is fast

Like Tokio's run queue, the queues use a fixed ring buffer with no atomic fences: push needs no read-modify-write operation and pop needs one, while a steal needs one (LIFO) or two (FIFO). Stealers book a range of items before copying them out, so there is no epoch-based reclamation or buffer growth as in the Chase-Lev deque.

## What it costs

- Fixed capacity chosen at construction; the caller must handle a full queue, typically by moving half of it to a global queue.
- Uses 16-bit buffer positions on targets with only 32-bit atomics, which the README says carries a very remote ABA risk.

## Problems with the evidence

- First-party numbers from November 2022 on one laptop CPU; no rustc version, OS or flags given, and crossbeam-deque has had releases since.
- The author says the executor figures "must be taken with a grain of salt" and that the benchmark does not model message-passing.
- Bounded vs unbounded is not like for like: the crossbeam deque pays for growth and memory reclamation that St3 avoids by refusing pushes when full.
- The Tokio queue in the tables is a copy vendored into the benchmarks, not a public Tokio API.

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> case: a series of 64 `push` operations (or 256 in the large-batch case) is followed by as many pop operations.
>
> — [github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4e…](https://github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4ea389cd/README.md)

> Test CPU: i5-7200U
>
> — [github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4e…](https://github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4ea389cd/README.md)

> | push_pop-small_batch | St³ FIFO                         |    841 ns    | | push_pop-small_batch | St³ LIFO                         |    830 ns    | | push_pop-small_batch | Tokio (FIFO)                     |    834 ns    | | push_pop-small_batch | Crossbeam Deque (Chase-Lev) FIFO |    835 ns    | | push_pop-small_batch | Crossbeam Deque (Chase-Lev) LIFO |   1346 ns    |
>
> — [github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4e…](https://github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4ea389cd/README.md)

> | push_pop-large_batch | St³ FIFO                         |   3383 ns    | | push_pop-large_batch | St³ LIFO                         |   3370 ns    | | push_pop-large_batch | Tokio (FIFO)                     |   3280 ns    | | push_pop-large_batch | Crossbeam Deque (Chase-Lev) FIFO |   5282 ns    | | push_pop-large_batch | Crossbeam Deque (Chase-Lev) LIFO |   7306 ns    |
>
> — [github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4e…](https://github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4ea389cd/README.md)

> executor which schedules on each of 4 workers an arbitrary number of tasks (from 1 to 256), each task being repeated by re-injection onto its worker an arbitrary number of times (from 1 to 100).
>
> — [github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4e…](https://github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4ea389cd/README.md)

> | executor  | St³ FIFO                         |    216 µs    | | executor  | St³ LIFO                         |    222 µs    | | executor  | Tokio (FIFO)                     |    254 µs    | | executor  | Crossbeam Deque (Chase-Lev) FIFO |    321 µs    | | executor  | Crossbeam Deque (Chase-Lev) LIFO |    301 µs    |
>
> — [github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4e…](https://github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4ea389cd/README.md)

> Given the somewhat simplistic and subjective design of the benchmark, **the figures below must be taken with a grain of salt**.
>
> — [github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4e…](https://github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4ea389cd/README.md)

> The *St³* queues use no atomic fences and very few atomic Read-Modify-Write (RMW) operations.
>
> — [github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4e…](https://github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4ea389cd/README.md)

> crossbeam-deque = "0.8"
>
> — [github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4e…](https://github.com/asynchronics/st3/blob/4b9c99c882a60c583ba8b3a9c0f1841b4ea389cd/Cargo.toml)

</details>

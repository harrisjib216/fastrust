# lockfree (queue, stack, map and channels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Concurrent and work-stealing queues](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Early lock-free queue, stack, map and channels for Rust whose own benchmarks show the queue and stack losing to a Mutex<VecDeque>; unmaintained and flagged unsound.

| | |
|---|---|
| **Beats** | Mutex<VecDeque<u8>> and Mutex<LinkedList<u8>> for the queue and stack, Mutex<HashMap> for the map, and std::sync::mpsc as it was in 2018 (before the crossbeam-based rewrite) for the channels |
| **Claimed result** | Intel Core i5-7200U, Linux 4.19.1, rounds per second, queue: 1 thread mutex vector 46009691.533 r/s vs lockfree 14504967.628 r/s, 16 threads 8258765.613 r/s vs 5764235.033 r/s; stack: 1 thread 48626690.729 r/s vs 19572942.644 r/s, 16 threads 7615925.275 r/s vs 6442273.200 r/s; map get, 8 threads: mutex 2577102.331 r/s vs lockfree 10314698.163 r/s; SPSC channel: Std's MPSC 96.751346ms vs Lockfree SPSC 384.928062ms (queue 3.2x and 1.4x slower; stack 2.5x and 1.2x slower; map get 4x faster; SPSC 4x slower) (ratios derived from page data). lfqueue's later table, 100 threads x 10000 operations: lockfree Queue 496.96ms vs Mutex<VecDequeue> 234.65ms. |
| **Workload** | lockfree's benchmark suite: threads repeatedly pushing and popping one byte on a shared queue or stack for 1.25 s, map insert/get/remove/mixed, MPSC/SPSC/SPMC/MPMC message passing, and small simulated programs; and lfqueue's benches/syncqueue.rs, where each of 100 threads enqueues then dequeues 10000 integers. |
| **Metric** | throughput |
| **Hardware** | Intel Core i5-7200U, 2 cores / 4 threads |
| **OS** | Arch Linux, kernel 4.19.1 |
| **Measured** | 2018-11 |
| **Last commit** | 2020-09-12 |
| **Platforms** | All std targets |
| **Install** | cargo add lockfree |
| **Links** | [repository](https://gitlab.com/bzim/lockfree) · [documentation](https://docs.rs/lockfree) · [benchmark](https://gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b52ab2/BENCHMARKS.md) |

## Verdict

The crate's own 2018 benchmarks show its queue and stack slower than a Mutex<VecDeque> at every thread count from 1 to 16, and its SPSC channel about 4x slower than std::sync::mpsc; the author's verdict is "there is a lot to improve". The map is faster than Mutex<HashMap> for concurrent gets. An independent 2025 benchmark in lfqueue's README has the queue at about half the speed of Mutex<VecDeque> under heavy contention. No release since 2018, and RUSTSEC-2026-0284 reports unsound code with no fix.

**Why tier B:** First-party results with CPU, kernel and benchmark code published, confirmed in direction by the lfqueue author's independent criterion table; no rustc version is given in either.

## Use it when

- Read-heavy concurrent maps, the one structure that beat its mutex baseline, though maintained crates in the concurrent-maps category are better choices

## Skip it when

- Any new code: the crate is unmaintained and RUSTSEC-2026-0284 reports a double free and an uninitialized Arc reachable from safe code
- As a faster queue or stack: Mutex<VecDeque> beat it in its own benchmarks, and crossbeam-queue's SegQueue and ArrayQueue are the usual lock-free choices

## How it is fast

Linked-node stack and queue, and a map made of multi-level hash tables arranged as a tree, all updated with compare-and-swap on heap nodes, with memory reclaimed through the crate's own "incinerator" instead of hazard pointers or epochs. Allocating and freeing a node per operation is what keeps it behind a mutex-protected VecDeque on these tests.

## What it costs

- Every push allocates a node and every pop defers freeing it to the incinerator.
- Thread-local storage built into the crate was slower than std's thread_local in its own benchmark.

## Problems with the evidence

- The first-party numbers are from November 2018 on a 2-core laptop; std::sync::mpsc has since been replaced by a port of crossbeam-channel (Rust 1.67), so the channel comparisons no longer describe std.
- The lfqueue table that includes lockfree was written by a competing crate's author and gives no hardware.
- lockfree's MPSC channel did beat 2018's std::sync::mpsc by about 1.3x (1.544679447s vs 1.973712673s at 33 threads), and its SPMC and MPMC channels beat a mutex-wrapped std receiver; the reject is about the queue and stack the crate is named for.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> Model name:          Intel(R) Core(TM) i5-7200U CPU @ 2.50GHz
>
> — [gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b5…](https://gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b52ab2/BENCHMARKS.md)

> Running on Linux 4.19.1-arch1-1-ARCH #1 SMP PREEMPT Sun Nov 4 16:49:26 UTC 2018 x86_64 GNU/Linux
>
> — [gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b5…](https://gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b52ab2/BENCHMARKS.md)

> More rounds per seconds is better. As you can see, there is a lot to improve!
>
> — [gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b5…](https://gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b52ab2/BENCHMARKS.md)

> ## QUEUE ``` Result for 1 threads: Target 0 (mutex vector): mean of 46009691.533 r/s (57522176 rounds in 1.250 seconds) Target 1 (mutex linked list): mean of 29984570.170 r/s (37487616 rounds in 1.250 seconds) Target 2 (lockfree): mean of 14504967.628 r/s (18134016 rounds in 1.250 seconds)
>
> — [gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b5…](https://gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b52ab2/BENCHMARKS.md)

> Result for 16 threads: Target 0 (mutex vector): mean of 8258765.613 r/s (10331136 rounds in 1.251 seconds) Target 1 (mutex linked list): mean of 4928023.480 r/s (6169600 rounds in 1.252 seconds) Target 2 (lockfree): mean of 5764235.033 r/s (7392256 rounds in 1.282 seconds)
>
> — [gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b5…](https://gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b52ab2/BENCHMARKS.md)

> ## STACK ``` Result for 1 threads: Target 0 (mutex vector): mean of 48626690.729 r/s (60792832 rounds in 1.250 seconds) Target 1 (mutex linked list): mean of 29654579.252 r/s (37074944 rounds in 1.250 seconds) Target 2 (lockfree): mean of 19572942.644 r/s (24470528 rounds in 1.250 seconds)
>
> — [gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b5…](https://gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b52ab2/BENCHMARKS.md)

> Result for 16 threads: Target 0 (mutex vector): mean of 7615925.275 r/s (9525248 rounds in 1.251 seconds) Target 1 (mutex linked list): mean of 4796021.841 r/s (6003712 rounds in 1.252 seconds) Target 2 (lockfree): mean of 6442273.200 r/s (8230912 rounds in 1.278 seconds)
>
> — [gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b5…](https://gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b52ab2/BENCHMARKS.md)

> Result for 8 threads: Target 0 (mutex get): mean of 2577102.331 r/s (3224576 rounds in 1.251 seconds) Target 1 (lockfree get): mean of 10314698.163 r/s (12916736 rounds in 1.252 seconds)
>
> — [gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b5…](https://gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b52ab2/BENCHMARKS.md)

> Std's MPSC (as SPSC) total time: 96.751346ms Lockfree SPSC total time: 384.928062ms
>
> — [gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b5…](https://gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b52ab2/BENCHMARKS.md)

> Std's MPSC with 33 threads total time: 1.973712673s Lockfree MPSC with 33 threads total time: 1.544679447s
>
> — [gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b5…](https://gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b52ab2/BENCHMARKS.md)

> inner: Arc<Mutex<VecDeque<u8>>>,
>
> — [gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b5…](https://gitlab.com/bzim/lockfree/-/raw/858a54cf50f0411af50e81de3388b99d33b52ab2/benchmark/src/queue.rs)

> | lockfree | `Queue` | t=100,o=10000 | 496.96ms |
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md)

> | std | `Mutex<VecDequeue>` | t=100,o=10000 | 234.65ms |
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/README.md)

> pub const PARAM_CONFIGS: &[(usize, usize)] = &[(1, 100), (10, 100), (100, 100), (100, 10000)];
>
> — [github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede7…](https://github.com/DiscordJim/lfqueue/blob/d1e68c08524065443937039d97baede740516295/benches/syncqueue.rs)

> The crate has had no release since 2018-11-18 and the maintainer has not responded to the report.
>
> — [raw.githubusercontent.com/rustsec/advisory-db/35cac1c5054654c38bccc…](https://raw.githubusercontent.com/rustsec/advisory-db/35cac1c5054654c38bccc4e77818412dd03f1f3d/crates/lockfree/RUSTSEC-2026-0284.md)

</details>

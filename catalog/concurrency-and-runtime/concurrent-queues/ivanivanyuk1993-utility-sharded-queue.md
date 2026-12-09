# sharded_queue (ShardedQueue)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Concurrent and work-stealing queues](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Queue split over spin-locked shards; 4x to 8x faster than SegQueue and Mutex<VecDeque> in one push-then-pop test, at the cost of FIFO order and a spinning pop.

| | |
|---|---|
| **Beats** | Mutex<VecDeque> from std, crossbeam-queue 0.3 SegQueue and concurrent-queue 2.2 (unbounded) |
| **Claimed result** | Average time for 24 threads each doing N push-then-pop pairs, ShardedQueue vs concurrent-queue, crossbeam SegQueue and Mutex<VecDeque>: N = 1_000: 1.1344 vs 4.8130, 5.3154 and 6.4846 ms; N = 10_000: 8.1651 vs 44.660, 49.234 and 69.207 ms; N = 100_000: 77.167 vs 445.88, 434.00 and 476.59 ms. That is 5.7x to 8.5x faster than the Mutex<VecDeque> default and 4.2x to 6.0x faster than the lock-free queues (derived from page data). |
| **Workload** | Each of available_parallelism() threads (24 here) runs a loop of push(i) then pop() on one shared queue; the timed region includes spawning and joining the scoped threads. |
| **Metric** | time |
| **Hardware** | 24 hardware threads (CPU not stated) |
| **Toolchain** | criterion 0.5.1, release profile with lto = true; rustc version not stated |
| **Measured** | 2023-08 |
| **Last commit** | 2023-08-17 |
| **Platforms** | Any target with std threads |
| **Install** | cargo add sharded_queue |
| **Links** | [repository](https://github.com/ivanivanyuk1993/utility.sharded_queue) · [documentation](https://docs.rs/sharded_queue) · [benchmark](https://github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e964dcc1fafa021c3ea469039fac/Rust/sharded_queue/readme.md) |

## Verdict

In the README's one benchmark, 24 threads each pushing and immediately popping, ShardedQueue finished 4.2x to 8.5x sooner than Mutex<VecDeque>, SegQueue and concurrent-queue (derived from page data). That does not make it "the fastest concurrent collection": it gives up FIFO order and length tracking, its pop spins until an item arrives, the machine is not named, and no other access pattern or queue was measured.

**Why tier C:** First-party criterion benchmark in the repository; the thread count is shown (24, from available_parallelism) but not the CPU, OS or rustc version.

## Use it when

- A work queue between many threads where order does not matter and every pop is sure to find an item soon, as in the author's NonBlockingMutex
- High-contention producer-consumer loops on many cores, where it beat SegQueue by 4.7x to 6.0x in this test

## Skip it when

- You need FIFO order, a length, or a non-blocking try_pop: pop spins until its shard has an item
- Producers and consumers are unbalanced or bursty, which the benchmark never measured
- Low thread counts, which were not tested

## How it is fast

Instead of one queue it keeps a power-of-two array of shards, each a VecDeque guarded by its own AtomicBool spin lock and padded to a cache line. A push or pop atomically increments a tail or head counter and takes counter & (shards - 1) as its shard, so with at least as many shards as CPUs, concurrent operations usually lock different, uncontended shards.

## What it costs

- No FIFO guarantee and no length tracking
- Shards use spin locks, so a thread preempted while holding one stalls the others that hash to it
- pop_front_or_spin_wait_item busy-waits, burning CPU when the queue is empty

## Problems with the evidence

- One access pattern: every thread alternates push and pop on the same queue, so items rarely wait; queue depth, bursts and separate producer and consumer threads were not measured
- The timed closure spawns and joins 24 threads every iteration
- CPU, OS and rustc version are not given; results are from August 2023
- Only concurrent-queue, SegQueue and a mutex were compared; bounded queues such as crossbeam ArrayQueue and channel crates were not
- No independent benchmark found

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> `ShardedQueue` is currently the fastest concurrent collection which can be used under highest concurrency and load among most popular solutions, like `concurrent-queue` -
>
> — [github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e…](https://github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e964dcc1fafa021c3ea469039fac/Rust/sharded_queue/readme.md)

> - Unlike in other concurrent queues, FIFO order is not guaranteed.
>
> — [github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e…](https://github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e964dcc1fafa021c3ea469039fac/Rust/sharded_queue/readme.md)

> - `ShardedQueue` doesn't track length, since length's increment/decrement logic may change
>
> — [github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e…](https://github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e964dcc1fafa021c3ea469039fac/Rust/sharded_queue/readme.md)

> `ShardedQueue` outperforms other concurrent queues.
>
> — [github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e…](https://github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e964dcc1fafa021c3ea469039fac/Rust/sharded_queue/readme.md)

> | Benchmark name                             | Operation count per thread | Concurrent thread count | average_time | |:-------------------------------------------|---------------------------:|------------------------:|-------------:| | sharded_queue_push_and_pop_concurrently    |                      1_000 |                      24 |    1.1344 ms | | concurrent_queue_push_and_pop_concurrently |   …
>
> — [github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e…](https://github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e964dcc1fafa021c3ea469039fac/Rust/sharded_queue/readme.md)

> `ShardedQueue` uses array of protected by separate `Mutex`-es queues(shards), and atomically increments `head_index` or `tail_index` when `pop` or `push` happens,
>
> — [github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e…](https://github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e964dcc1fafa021c3ea469039fac/Rust/sharded_queue/readme.md)

> for i in 0..operation_count {                     sharded_queue.push_back(i);                     sharded_queue.pop_front_or_spin_wait_item();                 }
>
> — [github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e…](https://github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e964dcc1fafa021c3ea469039fac/Rust/sharded_queue/benches/sharded_queue.rs)

> let max_concurrent_thread_count = available_parallelism().unwrap().get();
>
> — [github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e…](https://github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e964dcc1fafa021c3ea469039fac/Rust/sharded_queue/benches/sharded_queue.rs)

> let queue = SegQueue::new();
>
> — [github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e…](https://github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e964dcc1fafa021c3ea469039fac/Rust/sharded_queue/benches/sharded_queue.rs)

> let queue = ConcurrentQueue::unbounded();
>
> — [github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e…](https://github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e964dcc1fafa021c3ea469039fac/Rust/sharded_queue/benches/sharded_queue.rs)

> unsafe_queue_and_is_locked_list: Vec<CachePadded<(UnsafeCell<VecDeque<Item>>, AtomicBool)>>,
>
> — [github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e…](https://github.com/ivanivanyuk1993/utility.sharded_queue/blob/fdd7d5ca6027e964dcc1fafa021c3ea469039fac/Rust/sharded_queue/src/lib.rs)

</details>

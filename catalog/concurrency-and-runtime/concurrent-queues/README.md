# Concurrent and work-stealing queues

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** Mutex<VecDeque<T>>, or crossbeam-queue (SegQueue/ArrayQueue) and crossbeam-deque.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**lfqueue (SCQ/LSCQ lock-free queues)**](discordjim-lfqueue.md) | Rust implementation of Nikolaev's SCQ and LSCQ lock-free MPMC queues; beats Mutex<VecDeque> under heavy contention in its own table but trails crossbeam-queue there. | C | 🟡 Holds up in part |
| [**sharded_queue (ShardedQueue)**](ivanivanyuk1993-utility-sharded-queue.md) | Queue split over spin-locked shards; 4x to 8x faster than SegQueue and Mutex<VecDeque> in one push-then-pop test, at the cost of FIFO order and a spinning pop. | C | 🟡 Holds up in part |
| [**St3 (bounded work-stealing queues)**](asynchronics-st3.md) | Fixed-capacity lock-free work-stealing queues (FIFO and a novel LIFO) that match or beat crossbeam-deque in the author's 2022 benchmarks, mostly in LIFO mode and on larger batches. | C | 🟡 Holds up in part |
| [**stack-queue (TaskQueue auto-batching)**](bajix-stack-queue.md) | Thread-local auto-batching queue for Tokio that batched 16 echo tasks in 255 ns against 551 to 657 ns for crossbeam, flume and tokio::mpsc batching loops. | C | 🟡 Holds up in part |
| [**swap-queue (buffer-swapping batch queue, against crossbeam-deque and tokio mpsc)**](bajix-swap-queue-rs.md) | Thread-owned queue whose stealer takes the whole buffer at once; its own published data shows a 4-8% batching win over crossbeam-deque, not 11-19%. | C | 🟡 Holds up in part |
| [**takeaway (work-stealing task queue)**](codeberg-org-bal-e-takeaway.md) | A batched, prioritized work-stealing task queue; its author shows it matching or beating crossbeam-deque in charts, with the only text numbers from one compiler's profile. | D | 🟡 Holds up in part |
| [**lockfree (queue, stack, map and channels)**](gitlab-com-bzim-lockfree.md) | Early lock-free queue, stack, map and channels for Rust whose own benchmarks show the queue and stack losing to a Mutex<VecDeque>; unmaintained and flagged unsound. | B | ❌ Doesn't hold up |
| [**utils-atomics (FillQueue)**](aandreba-atomic-utils.md) | Atomic linked-list FillQueue claimed 2-3x faster to drain than Mutex<Vec> or SegQueue; the benchmark only times draining an already-empty queue. | C | ❌ Doesn't hold up |
| [**VelocityX (lock-free queues, maps and stacks, against std::sync and crossbeam)**](m1tsumi-velocityx.md) | Lock-free concurrent collections whose 2-7.6x-over-crossbeam tables have no benchmark code and contradict the README's own measured throughput. | D | ❌ Doesn't hold up |

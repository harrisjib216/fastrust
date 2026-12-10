# Concurrency and runtime

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Locks](locks/README.md)

**The default:** std::sync::Mutex and RwLock.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**active_standby (double-buffered reader-writer lock)**](locks/matanmarkind-active-standby.md) | Lock that keeps two copies of the data so readers never wait on the writer; reads under load are 20-40x cheaper than parking_lot::RwLock, at the price of writes applied twice. | A | ✅ Holds up |
| [**std::sync::Mutex and RwLock (futex-based, Rust 1.62)**](locks/std-sync-mutex.md) | Since Rust 1.62 std's Mutex, RwLock and Condvar on Linux are futex-based; the Mutex ran 2-4x faster than the pthread one it replaced in lock-bench. | B | ✅ Holds up |
| [**atomic-time (AtomicDuration, AtomicInstant, AtomicSystemTime)**](locks/al8n-atomic-time.md) | Atomic Duration, Instant and SystemTime on 128-bit atomics; loads 2x to 4x faster than std's RwLock alone and hundreds of times faster beside other readers. | C | ✅ Holds up |
| [**arc-swap (ArcSwap)**](locks/vorner-arc-swap.md) | Atomic Arc swap with wait-free reads for read-mostly shared state; its edge over RwLock<Arc<T>> is stated in words, never measured in public. | B | 🟡 Holds up in part |
| [**spin (spin::Mutex)**](locks/codeberg-org-zesterer-spin.md) | Spin-based Mutex, RwLock and Once for no_std; with std available it trails std's futex Mutex under contention and ties or wins only when idle. | B | 🟡 Holds up in part |
| [**crossbeam-arccell (epoch-based updatable Arc)**](locks/k3d3-crossbeam-arccell.md) | Read-mostly updatable Arc on crossbeam-epoch: loads 3x faster than std RwLock uncontended, updates 18x slower, and every release is yanked. | C | 🟡 Holds up in part |
| [**genswap (generation-tracked cached reads over ArcSwap)**](locks/temporalxyz-genswap.md) | Per-reader cached Arc with a generation counter on top of ArcSwap; its 5-1600x is measured against load_full(), not against ArcSwap's own Cache, which does the same thing. | C | 🟡 Holds up in part |
| [**hazarc (wait-free AtomicArc with hazard-pointer-style slots)**](locks/wyfo-hazarc.md) | Wait-free atomically swappable Arc that loaded 2.5x and stored 8.2x faster than arc-swap on an Apple M3, but loaded slightly slower than arc-swap on a Ryzen 5800X. | C | 🟡 Holds up in part |
| [**hurdles (spinning counter-based thread barrier, against std::sync::Barrier)**](locks/jonhoo-hurdles.md) | A counter-based spinning thread barrier that took 7x to 50x less time per round than std::sync::Barrier in its 2017 benchmarks. | C | 🟡 Holds up in part |
| [**rw_lease (single-atomic reader-writer lease)**](locks/irrustible-rw-lease.md) | Reader-writer lease packed into one atomic word; its 2020 macOS numbers beat std's then-boxed locks on creation and uncontended reads but lost to std::Mutex under contention. | C | 🟡 Holds up in part |
| [**tokio_rcu (RcuBox)**](locks/roeeshoshani-tokio-rcu.md) | Linux-kernel-style RCU for Tokio: a read is one pointer load, much faster than arc-swap in the author's asymmetric benchmark; writes have long tails. | C | 🟡 Holds up in part |
| [**widerwlock (partitioned RwLock)**](locks/mohrezaei-widerwlock.md) | 8-way partitioned reader-writer lock, about 4.9x faster than std RwLock with 8 readers on Windows but 2.2x slower in a write-heavy mix. | C | 🟡 Holds up in part |
| [**xutex (hybrid sync/async locks, against tokio::sync)**](locks/fereidani-xutex.md) | Mutex, RwLock, Semaphore and friends usable from both sync and async code: 2-6x faster than tokio::sync under contention in its table, on par with std for blocking use. | C | 🟡 Holds up in part |
| [**orx-concurrent-vec (ConcurrentVec)**](locks/orxfun-orx-concurrent-vec.md) | Lock-free growable vector with per-element concurrent access; four times the operations of Arc<Mutex<Vec<T>>> with 2 readers in its README chart. | D | 🟡 Holds up in part |
| [**parking_lot (Mutex and RwLock)**](locks/amanieu-parking-lot.md) | Compact adaptive Mutex and RwLock whose old '5x faster than std' claim predates std's futex locks; today std wins under heavy contention. | B | ❌ Doesn't hold up |
| [**fast-async-mutex (spinning async Mutex/RwLock)**](locks/mnwa-fast-async-mutex.md) | Atomic-flag async mutex that busy-wakes waiting tasks instead of queueing them; its 1.2-1.5x wins come from an uncontended, spawn-dominated benchmark. | C | ❌ Doesn't hold up |
| [**libmcs (MCS lock Mutex)**](locks/topecongiro-libmcs.md) | A std::sync::Mutex-compatible MCS queue lock; its one benchmark (1.23x over the 2017 std Mutex) uses a timer that drops whole seconds. | C | ❌ Doesn't hold up |

## [Channels](channels/README.md)

**The default:** std::sync::mpsc.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**async-unsync (thread-local async channels)**](channels/oliver-giersch-async-unsync.md) | Single-threaded async channels and semaphores with tokio::sync's API; 6-12x faster than Tokio's mpsc when sender and receiver share a task or thread. | C | ✅ Holds up |
| [**splaycast (stream broadcast for many subscribers)**](channels/momentohq-splaycast.md) | A Stream broadcast built for huge subscriber counts: 12.27 ms vs 43.6 ms for tokio::sync::broadcast at 16,384 subscribers, from Momento, with tokio still better below ~128. | C | ✅ Holds up |
| [**std::sync::mpsc (crossbeam-channel implementation, Rust 1.67)**](channels/std-sync-mpsc.md) | Since Rust 1.67 std::sync::mpsc wraps a copy of crossbeam-channel, closing most of the gap that made crossbeam the default recommendation. | D | ✅ Holds up |
| [**crossfire (lock-free async and blocking channels)**](channels/frostyplanet-crossfire-rs.md) | Lock-free channels for async and blocking code; 5-15x Tokio mpsc's throughput in its author's runs, ahead of crossbeam on bounded but not unbounded channels. | A | 🟡 Holds up in part |
| [**nbchan (non-blocking oneshot channel, against std::sync::mpsc)**](channels/sile-nbchan.md) | Lock-free non-blocking oneshot and mpsc channels whose oneshot ran 1.5x to 2.8x faster than std::sync::mpsc for single messages in 2017. | A | 🟡 Holds up in part |
| [**tachyonix (async bounded MPSC channel)**](channels/asynchronics-tachyonix.md) | Async bounded MPSC channel that moved 1.6-2.4x as many messages as tokio::sync::mpsc in its author's 2022 benchmark; behind futures::mpsc only at capacity 1. | A | 🟡 Holds up in part |
| [**thingbuf (async MPSC channel)**](channels/hawkw-thingbuf.md) | Lock-free bounded MPSC channel that reuses slot allocations; 1.8-2.3x faster than Tokio 1.14's mpsc in its own 2021 benchmark, but behind async-channel under contention. | A | 🟡 Holds up in part |
| [**flume**](channels/zesterer-flume.md) | MPMC channel with sync and async APIs and no unsafe code; its 'always faster than std mpsc' chart predates std adopting crossbeam's design. | B | 🟡 Holds up in part |
| [**kanal**](channels/fereidani-kanal.md) | MPMC channel with sync and async APIs that leads most of its own 2025 charts against std mpsc and crossbeam, though not bounded SPSC. | B | 🟡 Holds up in part |
| [**bounded-spsc-queue**](channels/polyfractal-bounded-spsc-queue.md) | A bounded single-producer single-consumer ring buffer; its 2016 README reports 20x to 300x over std's sync_channel while describing the gain as small. | C | 🟡 Holds up in part |
| [**catty (oneshot channel)**](channels/restioson-catty.md) | Minimal oneshot channel that creates and sends about twice as fast as futures::oneshot in an uncontended single-thread microbenchmark. | C | 🟡 Holds up in part |
| [**cupchan (overwriting triple-buffer channel)**](channels/zyansheep-cupchan.md) | Wait-free single-slot channel that hands the latest value from one thread to another by swapping three buffers; faster than crossbeam only when skipping intermediate values is acceptable. | C | 🟡 Holds up in part |
| [**cynosure (RingBuf SPSC queue)**](channels/git-zk2u-com-zk2u-cynosure.md) | Thread-per-core primitives whose SPSC ring buffer beat std::mpsc 2.9x on latency and tokio's mpsc 6x across async threads on an M4 Max. | C | 🟡 Holds up in part |
| [**disruptor (LMAX Disruptor port)**](channels/nicholassm-disruptor-rs.md) | Rust port of the LMAX Disruptor ring buffer; 2x to 8x crossbeam-channel's SPSC throughput in the author's busy-spin benchmark, the top end with batch publication. | C | 🟡 Holds up in part |
| [**disrustor (LMAX Disruptor port)**](channels/sklose-disrustor.md) | Rust port of the LMAX Disruptor ring buffer; only about 1.1x std mpsc per message, and the 27x headline needs batched publishing that mpsc doesn't offer. | C | 🟡 Holds up in part |
| [**fibre (oneshot channels)**](channels/excsn-fibre.md) | Suite of sync/async SPSC, MPSC, SPMC, MPMC and oneshot channels; only its single-sender oneshot is shown beating tokio's, by about 1.3x. | C | 🟡 Holds up in part |
| [**MultiQueue (broadcast/MPMC bounded queue)**](channels/schets-multiqueue.md) | An LMAX Disruptor-style bounded broadcast and MPMC queue with futures support; its 2017 README claims 5-6x std channel throughput for SPSC with busy-waiting. | C | 🟡 Holds up in part |
| [**swap-buffer-queue**](channels/wyfo-swap-buffer-queue.md) | Buffering MPSC queue whose consumer takes the whole buffer at once; beat crossbeam-channel in four of five bounded tests on the author's fork of crossbeam's benchmark. | C | 🟡 Holds up in part |
| [**tokio-mpmc (async MPMC channel)**](channels/crates-io-crates-tokio-mpmc.md) | Async MPMC channel on crossbeam's ArrayQueue and tokio::sync::Notify, billed as 21x faster than tokio's mpsc on a single-threaded benchmark. | C | 🟡 Holds up in part |
| [**whisk (lockless async channels)**](channels/ardaku-whisk.md) | Small zero-dependency no_std async channel that roughly matches flume: a quarter less time per round trip on one thread, 9% more across two. | C | 🟡 Holds up in part |
| [**chenal (bounded MPSC/SPSC/MPMC channels)**](channels/wyfo-chenal.md) | Bounded channels claiming 2x crossbeam_channel and 1.5-10x tachyonix, stated as ratios without published results. | D | 🟡 Holds up in part |
| [**crossbeam-channel**](channels/crossbeam-rs-crossbeam-crossbeam-channel.md) | Multi-producer multi-consumer channels with select!; its speed lead over std::sync::mpsc ended when std adopted its implementation in Rust 1.67. | D | 🟡 Holds up in part |
| [**hel-rs (Hybrid Event Link)**](channels/vladbpython-hel.md) | A sharded bounded MPMC/SPSC channel with one API for sync and async, charted ahead of sharded crossbeam-channel and flume on dedicated cores. | D | 🟡 Holds up in part |
| [**omango (bounded SPSC/MPMC queues)**](channels/tqtrungse-omango.md) | Lock-free bounded and unbounded SPSC/MPMC queues plus WaitGroup and single-flight helpers; chart-only claims of beating std's sync_channel and crossbeam-channel. | D | 🟡 Holds up in part |
| [**postage (async channels: broadcast, dispatch, mpsc, watch)**](channels/austinjones-postage-rs.md) | A feature-rich, executor-agnostic async channel library whose own benchmarks show it no faster than tokio's channels and twice as slow as async-std's on a round trip. | C | ❌ Doesn't hold up |
| [**hopper (disk-backed unbounded mpsc channel)**](channels/postmates-hopper.md) | Unbounded mpsc channel that pages overflow to disk to keep memory bounded; by its own account 30% to 70x slower than std's mpsc. | D | ❌ Doesn't hold up |

## [Concurrent and work-stealing queues](concurrent-queues/README.md)

**The default:** Mutex<VecDeque<T>>, or crossbeam-queue (SegQueue/ArrayQueue) and crossbeam-deque.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**lfqueue (SCQ/LSCQ lock-free queues)**](concurrent-queues/discordjim-lfqueue.md) | Rust implementation of Nikolaev's SCQ and LSCQ lock-free MPMC queues; beats Mutex<VecDeque> under heavy contention in its own table but trails crossbeam-queue there. | C | 🟡 Holds up in part |
| [**sharded_queue (ShardedQueue)**](concurrent-queues/ivanivanyuk1993-utility-sharded-queue.md) | Queue split over spin-locked shards; 4x to 8x faster than SegQueue and Mutex<VecDeque> in one push-then-pop test, at the cost of FIFO order and a spinning pop. | C | 🟡 Holds up in part |
| [**St3 (bounded work-stealing queues)**](concurrent-queues/asynchronics-st3.md) | Fixed-capacity lock-free work-stealing queues (FIFO and a novel LIFO) that match or beat crossbeam-deque in the author's 2022 benchmarks, mostly in LIFO mode and on larger batches. | C | 🟡 Holds up in part |
| [**stack-queue (TaskQueue auto-batching)**](concurrent-queues/bajix-stack-queue.md) | Thread-local auto-batching queue for Tokio that batched 16 echo tasks in 255 ns against 551 to 657 ns for crossbeam, flume and tokio::mpsc batching loops. | C | 🟡 Holds up in part |
| [**swap-queue (buffer-swapping batch queue, against crossbeam-deque and tokio mpsc)**](concurrent-queues/bajix-swap-queue-rs.md) | Thread-owned queue whose stealer takes the whole buffer at once; its own published data shows a 4-8% batching win over crossbeam-deque, not 11-19%. | C | 🟡 Holds up in part |
| [**takeaway (work-stealing task queue)**](concurrent-queues/codeberg-org-bal-e-takeaway.md) | A batched, prioritized work-stealing task queue; its author shows it matching or beating crossbeam-deque in charts, with the only text numbers from one compiler's profile. | D | 🟡 Holds up in part |
| [**lockfree (queue, stack, map and channels)**](concurrent-queues/gitlab-com-bzim-lockfree.md) | Early lock-free queue, stack, map and channels for Rust whose own benchmarks show the queue and stack losing to a Mutex<VecDeque>; unmaintained and flagged unsound. | B | ❌ Doesn't hold up |
| [**utils-atomics (FillQueue)**](concurrent-queues/aandreba-atomic-utils.md) | Atomic linked-list FillQueue claimed 2-3x faster to drain than Mutex<Vec> or SegQueue; the benchmark only times draining an already-empty queue. | C | ❌ Doesn't hold up |
| [**VelocityX (lock-free queues, maps and stacks, against std::sync and crossbeam)**](concurrent-queues/m1tsumi-velocityx.md) | Lock-free concurrent collections whose 2-7.6x-over-crossbeam tables have no benchmark code and contradict the README's own measured throughput. | D | ❌ Doesn't hold up |

## [Memory reclamation for lock-free structures](memory-reclamation/README.md)

**The default:** crossbeam-epoch.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**kovan (wait-free memory reclamation)**](memory-reclamation/vertexclique-kovan.md) | Wait-free safe memory reclamation for lock-free structures; pins 4.9x faster than crossbeam-epoch, but whole-structure workloads gain 1.07x to 1.5x. | C | 🟡 Holds up in part |

## [Atomics and concurrent counters](atomics-and-counters/README.md)

**The default:** A single AtomicUsize/AtomicU64 updated with fetch_add.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**contatori (sharded atomic counters, against a single AtomicU64)**](atomics-and-counters/awgn-contatori.md) | Sharded, cache-line-padded counters and stats: about 100x the throughput of one contended AtomicU64 with 8 writer threads. | C | ✅ Holds up |
| [**fast-counter (sharded concurrent counter)**](atomics-and-counters/jackthomson2-fast-counter.md) | Sharded atomic counter; 59x faster than a single AtomicIsize when 16 threads increment it at once, no faster with one thread. | C | ✅ Holds up |
| [**trc (Trc, a thread-reference-counted smart pointer)**](atomics-and-counters/ericlbuehler-trc.md) | Biased reference counting instead of Arc: up to 8.92x faster on clone-heavy loops, but threads in its benchmark never run concurrently. | C | 🟡 Holds up in part |

## [Thread pools](thread-pools/README.md)

**The default:** The threadpool crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Pyroxide (Rust task engine for Python, isolated processes and WASM, PyPI: pyro3)**](thread-pools/emivvvvv-pyroxide.md) | A Rust task engine for Python that roughly matches the standard executors, beating them only on some batches and on warm WASM calls. | A | ✅ Holds up |
| [**rusty_pool**](thread-pools/robinfriedli-rusty-pool.md) | Self-sizing thread pool on crossbeam channels that took jobs about twice as fast as the threadpool crate in 2021 tests, before std::sync::mpsc adopted crossbeam's design. | B | 🟡 Holds up in part |
| [**affinitypool (sharded blocking-task pool)**](thread-pools/surrealdb-affinitypool.md) | SurrealDB's pool for blocking work from async code; up to 6.9x tokio's spawn_blocking with several producers, but rayon wins single-task round trips. | C | 🟡 Holds up in part |
| [**lagoon (thread pool)**](thread-pools/zesterer-lagoon.md) | Thread pool with scoped and awaitable jobs that ran 100,000 trivial jobs 3.6x sooner than the threadpool crate, in a benchmark where its one apparent rival did not wait for its jobs. | C | 🟡 Holds up in part |
| [**uvth (thread pool)**](thread-pools/crates-io-crates-uvth.md) | Thread-pool alternative to the threadpool crate claiming 9x lower overhead in an unpublished 2019 benchmark; since 3.0.2 its shutdown no longer waits for queued jobs. | D | 🟡 Holds up in part |

## [HPC task runtimes and workflow managers](hpc-task-runtimes/README.md)

**The default:** Dask (dask/distributed, with Dask-JobQueue), or Slurm/PBS job arrays.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**HyperQueue (task runtime for HPC clusters)**](hpc-task-runtimes/it4innovations-hyperqueue.md) | Rust task runtime for HPC clusters; in its author's thesis, 13-50x lower makespan than Dask on 100 000 empty tasks and 5.5x on 76.8 ms tasks, but about even for long tasks. | A | ✅ Holds up |
| [**RSDS (Rust reimplementation of the Dask distributed server and scheduler)**](hpc-task-runtimes/it4innovations-rsds.md) | Rust drop-in for Dask's central server: 1.28x geomean speedup on one node and 1.66x on seven in 2020, but it is no longer developed and needs a patched Dask. | A | 🟡 Holds up in part |
| [**DRust (ownership-based distributed shared memory for Rust programs)**](hpc-task-runtimes/uclasystem-drust.md) | Research distributed shared memory that runs Rust programs across servers; 2.0x GAM and 9.5x Grappa on average in its OSDI 2024 paper, on InfiniBand only. | C | 🟡 Holds up in part |

## [System information and host metrics](system-information/README.md)

**The default:** sysinfo crate (psutil in Python).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**sys_metrics (host CPU, memory, disk and network metrics)**](system-information/martichou-sys-metrics.md) | Synchronous, low-dependency host metrics library for Linux and macOS; its 2021 table beats heim and sysinfo on most single reads, but not on disk partitions, and is AGPL-licensed. | C | 🟡 Holds up in part |

## [Workflow orchestrators and job schedulers](workflow-engines/README.md)

**The default:** Apache Airflow (also Prefect, Temporal).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**OxyMake (content-addressed workflow engine)**](workflow-engines/noogram-oxymake.md) | Content-addressed Rust workflow engine; resolves DAGs 23x faster than Snakemake 7 and rebuilds no-ops 2.5x faster, but cold runs are 1.5x-2.6x slower. | A | 🟡 Holds up in part |
| [**Windmill**](workflow-engines/windmill-labs-windmill.md) | Rust workflow engine and script platform; vendor run shows 8.3 s vs Airflow's 54.7 s on 10 heavy tasks and 4.4 s vs 116 s on 40 light ones, but Temporal and Hatchet edge it. | C | 🟡 Holds up in part |

## [Actor frameworks](actor-frameworks/README.md)

**The default:** actix (ractor or kameo for Tokio-native actors).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**messages (runtime-agnostic async actors)**](actor-frameworks/popzxc-messages-rs.md) | Runtime-agnostic async actor library; beats actix only when actix handlers return boxed futures (1.18x), and stock synchronous actix is 1.84x faster on the same ring benchmark. | C | 🟡 Holds up in part |

## [Inter-process communication and messaging middleware](ipc-and-middleware/README.md)

**The default:** Unix domain sockets or pipes; DDS / ROS 2 rclcpp for robotics.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**busd (D-Bus broker)**](ipc-and-middleware/z-galaxy-busd.md) | Pure-Rust D-Bus broker that ties dbus-broker on method calls and beats it on signals (35% faster burst, 67% faster broadcast), far ahead of dbus-daemon. | A | ✅ Holds up |
| [**shared_memory + raw_sync (hand-rolled shared-memory ping-pong)**](ipc-and-middleware/elast0ny-shared-memory-rs.md) | Named shared-memory segments plus spin events in them; a hand-rolled ping-pong on these beat pipes and sockets by 28-65x for small messages in two independent tests, 2.7x at 1 MB. | B | ✅ Holds up |
| [**ipmpsc (shared-memory inter-process channel)**](ipc-and-middleware/dicej-ipmpsc.md) | A shared-memory, multi-producer single-consumer IPC channel that moved 4K video frames between processes 11.6x faster than ipc-channel in its author's 2020 benchmark. | C | ✅ Holds up |
| [**shmem-ipc (memfd-sealed shared-memory ring buffer for untrusted IPC on Linux)**](ipc-and-middleware/diwic-shmem-ipc.md) | Linux shared-memory SPSC ring for untrusted processes: 3x faster than a Unix socket pair for 64 KiB messages in its own benchmark. | C | ✅ Holds up |
| [**Cerulion (robotics runtime and rmw_cerulion)**](ipc-and-middleware/cerulion-inc-cerulion.md) | A Rust robotics runtime with loaned shared-memory messages and a ROS 2 rmw; it measures 4 µs round trips against stock ROS 2's 311 µs at 64 B and 11 ms at 1 MiB, but stays behind raw iceoryx2. | A | 🟡 Holds up in part |
| [**iceoryx2 (zero-copy shared-memory IPC)**](ipc-and-middleware/eclipse-iceoryx-iceoryx2.md) | Zero-copy shared-memory pub-sub, request-response and events between processes; 10-17x a Unix socket's round-trip speed for small and mid-size messages in an independent test, less for large ones. | B | 🟡 Holds up in part |
| [**Zenoh (pub/sub/query protocol and router)**](ipc-and-middleware/eclipse-zenoh-zenoh.md) | Pub/sub and query protocol with peer, client and router modes; well ahead of MQTT and Kafka, ahead of DDS on throughput and lossy links, behind DDS on latency over wired Ethernet. | B | 🟡 Holds up in part |
| [**dora-rs (dataflow robotics framework)**](ipc-and-middleware/dora-rs-dora.md) | Dataflow framework for robotics with Arrow messages and shared memory; much faster than ROS 2 for multi-megabyte messages in its own benchmark, slower than ROS 2 at 4-40 KB. | C | 🟡 Holds up in part |
| [**HORUS (robotics middleware)**](ipc-and-middleware/softmata-horus.md) | Robotics middleware that swaps DDS for shared-memory rings: 171 ns cross-process and 3.9x faster than iceoryx2 on small round trips, but its 30x over ROS 2 is cited, not measured. | C | 🟡 Holds up in part |
| [**Kaos (Disruptor-style ring buffers, shared-memory IPC and reliable UDP, against Aeron)**](ipc-and-middleware/bugthesystem-kaos.md) | Preview Rust take on Disruptor and Aeron; its UDP numbers against Aeron contradict each other between READMEs, and only driver mode is consistently ahead. | C | 🟡 Holds up in part |
| [**OMQ.rs (pure-Rust ZeroMQ)**](ipc-and-middleware/paddor-omq-rs.md) | Wire-compatible pure-Rust ZeroMQ; its write-up shows 1.9x libzmq on 128 B TCP PUSH/PULL but only 1.03x at 8 B, and the repository now publishes charts only. | D | 🟡 Holds up in part |
| [**zeroq (Rust shared-memory MPMC queue for Python, PyPI: zeroq)**](ipc-and-middleware/idkosilov-zeroq.md) | A Rust shared-memory bytes queue whose 'up to 90x faster than multiprocessing.Queue' is a same-process put/get chart. | D | 🟡 Holds up in part |

## [Embedded and no_std](embedded/README.md)

**The default:** FreeRTOS (C) or bare-metal interrupts with a superloop; core::fmt-based logging such as rprintln! or log.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**RTIC (Real-Time Interrupt-driven Concurrency)**](embedded/rtic-rs-rtic.md) | Interrupt-driven, preemptive concurrency framework for Cortex-M and RISC-V; in a 2022 test it had about 4x lower interrupt-to-task latency than FreeRTOS/C and 3x lower than Embassy. | B | ✅ Holds up |
| [**defmt (deferred-formatting logging for microcontrollers)**](embedded/knurling-rs-defmt.md) | Logging that sends interned format-string IDs and raw arguments and formats on the host; per its authors, about 8.7x less flash than core::fmt for a panic and 37% fewer instructions per log line. | C | ✅ Holds up |
| [**Rust vs C on a Cortex-M7 (rustc/LLVM against arm-none-eabi-gcc, STM32H750B-DK)**](embedded/stiiven-dev-rust-vs-c-on-the-stm32h750b-dk.md) | Controlled Rust-vs-C kernel benchmark on a Cortex-M7: Rust faster in 4 of 6 cases with I-cache on, slower in 2, kernel code 1.2-3x larger; no consistent winner. | A | 🟡 Holds up in part |
| [**Embassy (async executor and HALs for microcontrollers)**](embedded/embassy-rs-embassy.md) | Async/await executor and HALs for microcontrollers; beat FreeRTOS/C on interrupt latency, flash and RAM in one 2022 test, though FreeRTOS switched tasks faster and RTIC beat both. | B | 🟡 Holds up in part |
| [**Ariel OS (embedded Rust OS on Embassy, industrial sensor-streaming firmware)**](embedded/ariel-os-ariel-os.md) | Rust OS for IoT microcontrollers on Embassy; an industrial firmware on it used 42% less RAM than the C version but 10% more flash and had slower interrupt-to-task hops. | C | 🟡 Holds up in part |
| [**Veloxity (Rust UAV flight-control firmware for ROSflight)**](embedded/byu-magicc-veloxity.md) | Rust rewrite of the ROSflight UAV firmware; same flash size and tracking, with about 24% lower mean command round-trip time but slightly worse minimum and 99th-percentile latency. | C | 🟡 Holds up in part |

## [Virtual machine monitors and container runtimes](virtualization-and-containers/README.md)

**The default:** QEMU/KVM for virtual machines, runc (under containerd or Docker) for containers.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Kiri (container runtime with a Docker Engine API)**](virtualization-and-containers/libracoder-kiri.md) | A Docker-API-compatible container engine whose own benchmarks start a container 3.7x faster than Docker Engine on Linux and 80x faster than Docker Desktop on a Mac. | C | ✅ Holds up |
| [**kern (daemonless rootless container runtime and AI-agent sandbox in Rust; kern-sandbox and kern-pi on npm, kern-sandbox on PyPI)**](virtualization-and-containers/getkern-kern.md) | A daemonless rootless container runtime that starts a box in about 3.6-4 ms, 80x faster than docker run but 3.6x faster than rootless runc and level with bubblewrap. | A | 🟡 Holds up in part |
| [**microsandbox (local libkrun microVM sandboxes)**](virtualization-and-containers/superradcompany-microsandbox.md) | Rust microVM sandbox runner on libkrun: a 320 ms cold start vs 463 ms for docker run in the vendor's bare-metal harness; the speed is libkrun's. | A | 🟡 Holds up in part |
| [**Monty (Pydantic's sandboxed Python interpreter in Rust)**](virtualization-and-containers/pydantic-monty.md) | Pydantic's Rust Python-subset sandbox: 0.8 ms to a new pooled sandbox vs 195 ms for a Docker container start, but slower than plain exec() and not full Python. | A | 🟡 Holds up in part |
| [**boxr (daemonless OCI container engine)**](virtualization-and-containers/kchaitanya863-boxr.md) | Rust OCI container engine with a Podman-compatible CLI; starts a trivial container in 134 ms vs Podman's 217 ms in one outside test. | B | 🟡 Holds up in part |
| [**Cloud Hypervisor (Rust VMM)**](virtualization-and-containers/cloud-hypervisor-cloud-hypervisor.md) | Rust VMM on KVM or MSHV with about a tenth of QEMU's per-VM memory overhead in a 2020 measurement; no current HTML benchmark shows it faster than QEMU. | B | 🟡 Holds up in part |
| [**Firecracker (microVM monitor)**](virtualization-and-containers/firecracker-microvm-firecracker.md) | AWS's Rust microVM monitor: about 3MB of VMM overhead vs QEMU's 131MB and a faster boot, but an independent study found slower teardown erasing most of the gain. | B | 🟡 Holds up in part |
| [**Hyperlight (micro-VM sandboxes for function execution)**](virtualization-and-containers/hyperlight-dev-hyperlight.md) | Microsoft's embeddable micro-VM manager: 1-2 ms per VM for no-OS guests first-party; independently, a warm Python start 5.9x faster than docker run but slower than plain python3. | B | 🟡 Holds up in part |
| [**youki (OCI container runtime)**](virtualization-and-containers/youki-dev-youki.md) | Rust OCI runtime that halves runc's create-to-delete time in its own README, but only edged runc by about 6% through containerd in an independent test. | B | 🟡 Holds up in part |
| [**docker-repack (re-layered zstd Docker images, against the original images)**](virtualization-and-containers/orf-docker-repack.md) | Repacks Docker images into deduplicated zstd layers; image copies are 3-8x faster, measured as skopeo downloads without unpacking. | C | 🟡 Holds up in part |
| [**Kuasar (multi-sandbox container runtime for containerd's Sandbox API)**](virtualization-and-containers/kuasar-io-kuasar.md) | containerd sandboxer that replaces per-pod shims with one resident process; in its 2023 benchmark microVM pods started in about a third to half the time of Kata 2.5.2. | C | 🟡 Holds up in part |
| [**Quark (secure container runtime with its own guest kernel and VMM)**](virtualization-and-containers/quarkcontainer-quark.md) | Rust secure container runtime (own guest kernel and VMM); 2.4-4.1x Kata's Redis throughput in its paper, but only with its RDMA networking against Kata over TCP. | C | 🟡 Holds up in part |
| [**runwasi (containerd shims for Wasm workloads)**](virtualization-and-containers/containerd-runwasi.md) | containerd shims that run Wasm modules in-process; ran 1,000 hello-world tasks at 3.9x the rate of runc containers running wasmtime, in one first-party run. | C | 🟡 Holds up in part |
| [**Clone (KVM VMM with copy-on-write VM fork)**](virtualization-and-containers/unixshells-clone.md) | A 25K-line Rust KVM VMM that forks warm template VMs in under 20 ms with shared copy-on-write memory; its speed comparisons cite other VMMs' docs, and Firecracker's snapshot restore is as fast. | D | 🟡 Holds up in part |
| [**Sandlock (unprivileged Landlock and seccomp process sandbox)**](virtualization-and-containers/multikernel-sandlock.md) | Rootless process sandbox built on Landlock and seccomp; its README reports 7 ms startup against Docker's 307 ms and near-bare-metal Redis throughput, from an unspecified workstation. | D | 🟡 Holds up in part |
| [**Mystic Turbo Registry (Docker registry and containerd adapter for AI cold starts)**](virtualization-and-containers/mystic-ai-turbo-registry.md) | Closed Rust registry plus containerd adapter claiming 8-11x faster cold starts for 5-20 GB AI images; the promised open-source release never appeared. | C | ❌ Doesn't hold up |
| [**Pullrun (OCI image runner for containers, Firecracker and Apple Silicon microVMs)**](virtualization-and-containers/pullrun-pullrun.md) | Rust runtime that runs OCI images as containers or microVMs; its 2x-faster-than-Docker table is not backed by the committed benchmark script. | D | ❌ Doesn't hold up |

## [Serverless functions](serverless/README.md)

**The default:** Node.js or Python on AWS Lambda.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**LLRT (Low Latency Runtime, AWS Labs' JavaScript runtime for Lambda)**](serverless/awslabs-llrt.md) | AWS Labs' QuickJS-based JavaScript runtime for Lambda in Rust: cold starts around 10x faster than Node.js for small functions, at the cost of a JIT and Node.js compatibility. | B | ✅ Holds up |
| [**Rust runtime for AWS Lambda (lambda_runtime, cold start)**](serverless/awslabs-aws-lambda-rust-runtime.md) | Rust on Lambda's provided.al2023 runtime spent about 21 ms in the cold-start init phase in an independent daily benchmark, against 79 ms for Python 3.13 and 146 ms for Node.js 22. | B | ✅ Holds up |
| [**Datadog Lambda Extension, next generation (Bottlecap, in Rust)**](serverless/datadog-datadog-lambda-extension.md) | Datadog's Lambda extension rewritten in Rust: cold-start overhead down from about 450 ms to 50-70 ms and memory down 40% against the Go agent-based version. | C | ✅ Holds up |
| [**lambroute (Python Lambda API router with a Rust core)**](serverless/happy-chandru-raju-lambroute.md) | FastAPI-style router for Python Lambda functions; cold-starts in 28.5 ms vs 58.9 ms for Powertools and 177 ms for FastAPI + Mangum, mostly from importing less. | C | ✅ Holds up |

## [Operating-system kernels and drivers](kernels-and-drivers/README.md)

**The default:** The C implementation in Linux (or the platform's C/C++ component).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ixy.rs (user-space Intel 10 GbE driver in Rust)**](kernels-and-drivers/ixy-languages-ixy-rs.md) | Educational user-space 10 GbE NIC driver in Rust. It is not faster than its C twin: 6-11% more cycles per packet, level only at large batch sizes. | C | ✅ Holds up |
| [**rnull (Rust null block driver for Linux)**](kernels-and-drivers/rust-for-linux-com-null-block-driver.md) | Rust rewrite of Linux's null_blk test block device. It is not faster: fio runs put it level with the C driver, within noise. | C | ✅ Holds up |
| [**rnvme (Rust PCI NVMe driver for Linux)**](kernels-and-drivers/rust-for-linux-com-nvme-driver.md) | Out-of-tree Rust NVMe driver for Linux, built to prove Rust's fitness for fast drivers. Not faster: level with C, up to 6% slower on tiny I/O. | D | ✅ Holds up |
| [**Asterinas (Linux ABI-compatible framekernel OS in Rust)**](kernels-and-drivers/asterinas-asterinas.md) | Linux-compatible OS kernel in Rust with a small unsafe core. It is not faster than Linux overall: level on microbenchmarks, mixed on applications, one vCPU only. | A | 🟡 Holds up in part |
| [**Rex (safe Rust kernel extensions in place of eBPF)**](kernels-and-drivers/rex-rs-rex.md) | Kernel extensions in safe Rust instead of verifier-checked eBPF; in its paper performance is on par with eBPF (1.98M vs 1.92M RPS), not a speedup. | C | 🟡 Holds up in part |
| [**RUFS (Rust UFS host controller driver for Linux)**](kernels-and-drivers/samsungds-rufs.md) | A Rust UFS host driver that bypasses the SCSI midlayer; its RFC shows parity on writes and a noisy, low-confidence +17.6% to +47.4% on random reads. | C | 🟡 Holds up in part |
| [**Rust Binder (Android Binder IPC driver in Linux)**](kernels-and-drivers/rust-for-linux-com-android-binder-driver.md) | Rust rewrite of Android's Binder IPC driver, now the only Binder in mainline Linux. It is not faster: published microbenchmarks have it level with C Binder. | C | 🟡 Holds up in part |
| [**Rust XArray (rxarray, a Rust reimplementation of the kernel's XArray)**](kernels-and-drivers/git-kernel-org-pub-scm-linux-kernel-git-da-gomez-linux-git.md) | A Rust rewrite of the kernel XArray whose sequential pointer stores ran about 1.6x faster than the C XArray via bindings, with most XArray features missing. | C | 🟡 Holds up in part |

## [USB and device protocols](usb-and-devices/README.md)

**The default:** libmtp/libusb (C) through bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**mtp-rs (pure-Rust MTP/PTP)**](usb-and-devices/vdavid-mtp-rs.md) | Async pure-Rust MTP library: up to 1.8x faster than libmtp on 1 GB transfers, about even on small files, after an early 4x claim. | A | 🟡 Holds up in part |
| [**mcumgr-client (Rust client for the MCUmgr/SMP firmware-update protocol)**](usb-and-devices/vouch-opensource-mcumgr-client.md) | A Rust replacement for the Go mcumgr CLI that the authors say flashes firmware 5x faster by default and over 10x with larger bootloader buffers, without a published baseline time. | D | 🟡 Holds up in part |

## [Async runtimes](async-runtimes/README.md)

**The default:** Tokio's multi-threaded runtime.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**glommio (io_uring thread-per-core runtime)**](async-runtimes/datadog-glommio.md) | Datadog's thread-per-core io_uring runtime; 1.4-2.3x Tokio's peak QPS at 4-16 cores in a third-party 2021 echo benchmark, slower on one core. | A | 🟡 Holds up in part |
| [**monoio (io_uring thread-per-core runtime)**](async-runtimes/monoio-rs-monoio.md) | Thread-per-core io_uring runtime from ByteDance; 2-3x Tokio's peak QPS on a 4-16 core echo server in its 2021 benchmark. | A | 🟡 Holds up in part |
| [**smol**](async-runtimes/smol-rs-smol.md) | Small async runtime from the smol-rs crates; 2.5-3.6x lower ping-pong latency than Tokio's multi-threaded runtime at high message rates in third-party tests, no gain at low rates. | B | 🟡 Holds up in part |
| [**async-std**](async-runtimes/async-rs-async-std.md) | Discontinued std-like async runtime whose 2019 launch microbenchmarks showed up to 1.95x faster task spawning than Tokio. | C | 🟡 Holds up in part |
| [**Dtact**](async-runtimes/apich-organization-dtact.md) | Stackful-fiber async runtime; spawns batches of tasks 2.6-6.3x faster than Tokio in its own microbenchmarks, but yields about 4.4x slower. | C | 🟡 Holds up in part |
| [**rust-coroutines (coroutines crate: stackful coroutines with libc syscall hooks)**](async-runtimes/losfair-rust-coroutines.md) | Stackful coroutines that hook blocking libc calls so std::net code runs as green threads; in its own 2018 benchmark it matched futures/tokio, 1.6x faster than a thread per connection. | C | 🟡 Holds up in part |
| [**Tokio multi-threaded scheduler rewrite (2019)**](async-runtimes/tokio-rs-tokio-scheduler-2019.md) | Tokio's 2019 scheduler rewrite, the basis of its multi-threaded runtime since 0.2; 12x on one microbenchmark, 34% on a Hyper server. | C | 🟡 Holds up in part |

## [Data parallelism](parallelism/README.md)

**The default:** std::thread with hand-split work.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ForkUnion (NUMA-aware fork-join pool, Rust API over a C++ core, against Rayon)**](parallelism/ashvardanian-forkunion.md) | Fork-join thread pool for OpenMP-style parallel-for loops whose Rust API dispatched about 12x faster than Rayon on 128-192-core servers, but only about 1.5x faster, or slower, on desktops. | A | ✅ Holds up |
| [**context-switch (Tokio async tasks vs kernel threads)**](parallelism/jimblandy-context-switch.md) | Benchmarks of Tokio async tasks against kernel threads: 0.2 vs 1.7 µs switches and 20x less memory, but only 30% faster end to end on a pipe brigade. | B | 🟡 Holds up in part |
| [**rayon (work-stealing data parallelism)**](parallelism/rayon-rs-rayon.md) | Work-stealing parallel iterators and join; its published speedups are against sequential code, not against hand-split std::thread. | B | 🟡 Holds up in part |
| [**chili (heartbeat-scheduled fork-join)**](parallelism/dragostis-chili.md) | Rust port of Spice's heartbeat fork-join; several times faster than rayon::join on very fine-grained recursion, the case rayon handles worst. | C | 🟡 Holds up in part |
| [**DynQueue**](parallelism/haraldh-dynqueue.md) | Rayon add-on that drains a worklist in parallel while callbacks enqueue more items; about 4x faster than a static par_iter split on 4 threads. | C | 🟡 Holds up in part |
| [**orx-concurrent-iter (concurrent iterator over a generic Iterator)**](parallelism/orxfun-orx-concurrent-iter.md) | Thread-safe iterator that many threads pull from; chunked pulls ran 3x to 9x faster than rayon's par_bridge on the author's generic-iterator benchmark. | C | 🟡 Holds up in part |
| [**orx-parallel (parallel iterators on concurrent iterators)**](parallelism/orxfun-orx-parallel.md) | Parallel iterators where workers pull chunks from a shared concurrent iterator; well ahead of rayon on early-exit and fallible pipelines, behind it on recursion and sorting. | C | 🟡 Holds up in part |
| [**parallel_task**](parallelism/jravz-parallel-tasker.md) | Small work-stealing parallel-iterator crate that runs within a few percent of Rayon on uneven micro-jobs; a lighter alternative, not a faster one. | C | 🟡 Holds up in part |
| [**Paralight (parallel iterators over indexed sources)**](parallelism/gendx-paralight.md) | Lightweight parallel iterators for slices, ranges and Vecs; its rayon comparison was run on the precursor inside the author's vote counter, not on the crate. | D | 🟡 Holds up in part |

## [Lazy statics and one-time init](lazy-and-once/README.md)

**The default:** lazy_static.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**per-thread-object (per-object thread-local storage)**](lazy-and-once/quininer-per-thread-object.md) | Per-object thread-local storage built on std::thread_local!; its README's 1.69x lead over the thread_local crate dates from May 2020 and predates thread_local 1.1. | C | 🟡 Holds up in part |
| [**once_cell (sync::Lazy)**](lazy-and-once/matklad-once-cell.md) | Lazy statics without a macro, now mostly in std as OnceLock and LazyLock; access speed matches lazy_static, so pick it for API, not speed. | B | ❌ Doesn't hold up |

## [Interior mutability (cells)](interior-mutability/README.md)

**The default:** std::cell::RefCell (and Cell).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**unchecked-refcell (RefCell without release-mode borrow checks)**](interior-mutability/mcmah309-unchecked-refcell.md) | RefCell look-alike that checks borrows in debug builds and skips them in release: 3-4x faster per borrow, at the price of undefined behaviour if a borrow rule is ever broken. | C | ✅ Holds up |

## [Garbage collection and shared ownership](garbage-collection/README.md)

**The default:** Rc<T>/Arc<T> reference counting (or the Rust-GC gc crate).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**hybrid-rc (biased reference counting, against std Rc and Arc)**](garbage-collection/gitlab-com-cg909-rust-hybrid-rc.md) | Biased reference counting: one allocation usable as a non-atomic Rc on its owner thread and an atomic Arc elsewhere, at std's per-op costs. | C | ✅ Holds up |
| [**wrc (weighted reference counting pointer, against Arc)**](garbage-collection/harton-dev-james-wrc.md) | A thread-safe weighted reference-counting pointer that cloned and dropped about 1.3x faster than Arc in its 2026 single-threaded Criterion run. | C | ✅ Holds up |
| [**Alloy (rustc fork with a tracing garbage-collected Gc<T>)**](garbage-collection/softdevteam-alloy.md) | Research rustc fork adding a tracing Gc<T>; about 5% slower than Rc<T> across its paper's suite, 1.3x faster only on an allocation-heavy microbenchmark. | C | 🟡 Holds up in part |
| [**defer-drop**](garbage-collection/lucretiel-defer-drop.md) | Wrapper that sends values to a background thread to be dropped, cutting a 102 ms drop to 178 µs on the calling thread. | C | 🟡 Holds up in part |

## [Object pools and concurrent slabs](object-pools/README.md)

**The default:** Mutex<Vec<T>> / Mutex<Slab<T>>, or plain allocation.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**obj-pool**](object-pools/artemshein-obj-pool.md) | Typed object arena with 4-byte NonZeroU32 handles; inserts and slot reuse take roughly half slab's time in its own benchmark, with reads and iteration tied. | C | ✅ Holds up |
| [**poolshark (thread-local and global object pools)**](object-pools/estokes-poolshark.md) | Object pools that hand back cleared Vec, String and HashMap allocations; the thread-local pool was up to 6.7x faster than allocating fresh in its report. | C | ✅ Holds up |
| [**sharded-slab (lock-free concurrent slab and pool)**](object-pools/hawkw-sharded-slab.md) | Lock-free sharded slab and object pool; beats a locked Slab under contention in charts only, and lost to plain allocation and Mutex<Vec<T>> when objects cross threads in a competitor's runs. | B | 🟡 Holds up in part |
| [**buffer_sv2 (Stratum V2 BufferPool)**](object-pools/stratum-mining-stratum-buffer-sv2.md) | Thread-safe pool of reusable byte buffers from the Stratum V2 stack; 4x faster than allocating per message when buffers cross threads, 1.4x single-threaded (2021 numbers). | C | 🟡 Holds up in part |
| [**lifeguard (object pool)**](object-pools/zslayton-lifeguard.md) | Single-threaded object pool that hands out recycled Strings and Vecs; 5-9x faster than fresh allocation in a macOS microbenchmark that measures nothing else. | C | 🟡 Holds up in part |
| [**lockfree-object-pool (LinearObjectPool)**](object-pools/evaillant-lockfree-object-pool.md) | Lock-free object pool of 32-slot pages; beats plain allocation and Mutex<Vec<T>> on creation and one-at-a-time hand-off, but was 9x slower than plain allocation with thousands of objects out. | C | 🟡 Holds up in part |
| [**mempool**](object-pools/burntsushi-mempool.md) | A deprecated per-thread value pool whose owner-thread fast path took 1 ns against 46 ns for a Mutex pool in 2016; its author points users to thread_local instead. | C | 🟡 Holds up in part |
| [**object-pool**](object-pools/cjp10-object-pool.md) | Object pool on a parking_lot Mutex<Vec<T>>; a 25 ns pull-and-return beats allocating a buffer by 1.7-3x below 16 MiB, but was 1.38x slower with many buffers out in a third-party run. | C | 🟡 Holds up in part |
| [**recycler**](object-pools/frankmcsherry-recycler.md) | Recycles the owned buffers of nested Vecs and Strings so the next value reuses them; about 2x faster than fresh allocation in its 2015 microbenchmark. | C | 🟡 Holds up in part |
| [**shared_arena (thread-safe memory pool)**](object-pools/sebastiencs-shared-arena.md) | Bitmap-paged free-list pool whose allocations are 6-8x faster than glibc Box::new in an allocation-only microbenchmark from 2020. | C | 🟡 Holds up in part |
| [**refpool (pooled Box and Rc)**](object-pools/bodil-refpool.md) | Box and Rc replacements that recycle memory through a thread-local pool; claimed 2x faster than the system allocator on Linux and 5-6x on Windows, with no published numbers. | D | 🟡 Holds up in part |

## [WebAssembly runtimes](wasm-runtimes/README.md)

**The default:** Wasmtime (Cranelift compiler).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**PolkaVM (RISC-V based sandboxed VM with a recompiler)**](wasm-runtimes/paritytech-polkavm.md) | Sandboxed RISC-V VM built for Polkadot smart contracts whose single-pass recompiler started and ran guests 2.1x to 8.7x faster than Wasmtime end to end, while matching Cranelift on execution alone. | A | ✅ Holds up |
| [**Wasmi (WebAssembly interpreter, 2.0)**](wasm-runtimes/wasmi-labs-wasmi.md) | WebAssembly interpreter with a Wasmtime-like API; starts modules about 45x faster than Wasmtime's Cranelift JIT (850x+ lazily) but runs code 5.6x to 9.2x slower. | A | ✅ Holds up |
| [**Winch (Wasmtime's baseline compiler, Strategy::Winch)**](wasm-runtimes/bytecodealliance-wasmtime-winch.md) | Wasmtime's single-pass baseline compiler: compiles and instantiates modules 5.5x to 6.5x faster than Cranelift, and its code runs 2x to 2.4x slower. | A | ✅ Holds up |
| [**regalloc2 (Cranelift's register allocator)**](wasm-runtimes/bytecodealliance-regalloc2.md) | Backtracking register allocator, ported from IonMonkey, that replaced regalloc.rs in Cranelift in 2022: about 20% faster compiles and up to 10-20% faster generated code. | C | ✅ Holds up |
| [**Stitch (makepad-stitch, threaded-code Wasm interpreter)**](wasm-runtimes/makepad-stitch.md) | Experimental threaded-code Wasm interpreter; starts modules over 100x faster than Wasmtime but runs 8x to 17x slower, and Wasmi 2.0 now outruns it on both counts. | A | 🟡 Holds up in part |
| [**Wasmer (Cranelift, Singlepass and LLVM backends)**](wasm-runtimes/wasmerio-wasmer.md) | Wasm runtime with three backends: ties Wasmtime when both use Cranelift, while Singlepass compiles 10x faster but runs 2.3x to 3.6x slower. | A | 🟡 Holds up in part |
| [**DLR wasm-interpreter (in-place WebAssembly interpreter, on microcontrollers)**](wasm-runtimes/dlr-ft-wasm-interpreter.md) | Minimal no_std in-place Wasm interpreter from DLR; on four MCUs it ran CoreMark 9-13x slower than WAMR's C interpreter, though with a small footprint. | B | 🟡 Holds up in part |
| [**Pulley (Wasmtime's portable bytecode interpreter)**](wasm-runtimes/bytecodealliance-wasmtime-pulley.md) | Wasmtime's portable interpreter: runs where Cranelift has no backend, but executes 16x-21x slower than Cranelift and 2.2x-2.9x slower than Wasmi, and starts up as slowly as Cranelift. | B | 🟡 Holds up in part |
| [**Wizer (WebAssembly pre-initializer)**](wasm-runtimes/bytecodealliance-wizer.md) | Snapshots a Wasm module after its initialization function runs, so startup skips that work; 1.35x to 6x faster instantiation in its two 2020 benchmarks. | B | 🟡 Holds up in part |
| [**aWsm (LLVM-based ahead-of-time WebAssembly compiler and runtime, formerly Silverfish)**](wasm-runtimes/gwsystems-awsm.md) | LLVM-based AOT Wasm compiler that averaged 13.4% over native C on PolyBench/C x86-64 in May 2020, against 28-150% for WAVM, Node.js, Lucet and Wasmer; Wasmtime was not compared. | C | 🟡 Holds up in part |
| [**pa'i (Olin WebAssembly runtime)**](wasm-runtimes/xe-pahi.md) | Rust runtime for the Olin WebAssembly ABI that ran the author's tasks about 54x faster than the Go interpreter it replaced, mostly by compiling with Cranelift. | C | 🟡 Holds up in part |
| [**s1vm (safe-Rust WebAssembly interpreter)**](wasm-runtimes/neopallium-s1vm.md) | Proof-of-concept closure-compiling Wasm interpreter in safe Rust; 2.6x faster than 2021 wasmi on recursive fib, a version of wasmi long since replaced. | C | 🟡 Holds up in part |
| [**Lucet (Fastly's ahead-of-time WebAssembly compiler and runtime)**](wasm-runtimes/bytecodealliance-lucet.md) | Fastly's AOT WebAssembly runtime claimed under 50 µs instantiation versus about 5 ms for V8; it is end-of-life and its tricks now live in Wasmtime. | D | ❌ Doesn't hold up |

## [Embedded scripting](embedded-scripting/README.md)

**The default:** mlua with Lua 5.4/5.5 (rlua is now a deprecated wrapper around mlua).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**nanoexpr (no_std math expression evaluator)**](embedded-scripting/alixanneraud-nanoexpr.md) | A zero-allocation no_std expression evaluator that parses and evaluates formulas 7.7x to 12.7x faster than evalexpr in its own benchmark. | A | ✅ Holds up |
| [**fasteval (algebraic expression evaluator)**](embedded-scripting/likebike-fasteval.md) | Expression evaluator 3x to 13x faster than meval and caldyn to parse and evaluate in 2019 tests; unmaintained since 2020, and evalexpr was never compared. | B | ✅ Holds up |
| [**Luau through mlua (luau and luau-jit features)**](embedded-scripting/luau-lang-luau.md) | Roblox's Lua 5.1 derivative, embedded through mlua; sorted Rust objects 1.3x faster than Lua 5.5 and 1.6x to 2x faster than Lua 5.4 in mlua author's benchmark. | B | ✅ Holds up |
| [**exmex (math expression parser and evaluator)**](embedded-scripting/bertiqwerty-exmex.md) | Math expression parser and evaluator that evaluates parsed expressions 12x to 30x faster than evalexpr, at the cost of slower parsing. | C | ✅ Holds up |
| [**crunch_eval (compiled arithmetic expression evaluator)**](embedded-scripting/redempt-crunch-eval.md) | Expression compiler for numeric formulas with variables, about 7x faster than evalexpr 8.1 at evaluating a small formula with a function call. | C | 🟡 Holds up in part |
| [**luars (pure-Rust Lua 5.5 runtime)**](embedded-scripting/cppcxy-lua-rs.md) | AI-assisted pure-Rust Lua 5.5 runtime and embedding toolkit; faster than C Lua 5.5 on Apple M4, but slower on 9 of 14 scripts on Windows and 20-40% slower on Linux by the authors' account. | C | 🟡 Holds up in part |
| [**Tsuki (Lua 5.4 ported to Rust, with a Cranelift JIT)**](embedded-scripting/ultimaweapon-tsuki.md) | Pure-Rust port of Lua 5.4: the interpreter is 22-40% slower than C Lua on Linux and macOS; a beta JIT is 38-63% faster on one small benchmark. | C | 🟡 Holds up in part |
| [**ulua (Luau reimplemented in Rust, against official C++ Luau through mlua)**](embedded-scripting/webc-site-ulua.md) | Pure-Rust port of Luau (compiler, VM, type checker and JIT) that ran about as fast as C++ Luau through mlua in its author's benchmarks, useful for avoiding a C++ build rather than for speed. | C | 🟡 Holds up in part |
| [**mexe (arithmetic expression evaluator)**](embedded-scripting/yds12-mexe.md) | Tiny LL(1) evaluator for + - * / expressions, said to be 4-10x faster than meval and about 2x faster than fasteval, with no published figures. | D | 🟡 Holds up in part |
| [**Mun (AOT-compiled, hot-reloadable scripting language)**](embedded-scripting/mun-lang-mun.md) | Statically typed, LLVM-compiled, hot-reloadable scripting language; a 2020 chart put it near Rust and about 2.2x faster than LuaJIT on a biased loop benchmark. | D | 🟡 Holds up in part |
| [**Neptune (embeddable scripting language)**](embedded-scripting/srinivasa314-neptune-lang.md) | Embeddable dynamically typed scripting language with async Rust interop; its CI charts show it about 2.5x faster than Lua 5.3 without a JIT, but it was abandoned at 0.1. | D | 🟡 Holds up in part |
| [**Roto (statically typed, Cranelift-JIT scripting language)**](embedded-scripting/codeberg-org-nlnetlabs-roto.md) | Statically typed scripting language JIT-compiled with Cranelift; sorted Rust objects 1.28x faster than Lua 5.5 via mlua but level with Luau's JIT (one chart-only run). | D | 🟡 Holds up in part |
| [**Rhai (embedded scripting, AST interpreter and Grain bytecode VM)**](embedded-scripting/rhaiscript-rhai.md) | Pure-Rust scripting engine built for easy Rust integration; its own book puts it 2-3x slower than Python 3, and it sorted Rust objects 7.2x slower than Lua 5.5 via mlua. | C | ❌ Doesn't hold up |
| [**Koto (embedded scripting language)**](embedded-scripting/koto-lang-koto.md) | Lua-influenced scripting language in pure Rust that claims performance similar to other Rust engines; it sorted Rust objects 3.2x slower than Lua 5.5 via mlua. | D | ❌ Doesn't hold up |
| [**Rune (embeddable dynamic language with a stack VM)**](embedded-scripting/rune-rs-rune.md) | Rust-like dynamic scripting language aiming to be 'comparable to Lua'; the last comparison had it 2.7x slower than Lua 5.4 via mlua, though 1.88x faster than Rhai on its own sieve. | D | ❌ Doesn't hold up |

## [Language interpreters and VMs](language-runtimes/README.md)

**The default:** The reference implementation (CPython, CRuby, V8, PUC Lua).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**jrsonnet (Jsonnet interpreter)**](language-runtimes/certainlach-jrsonnet.md) | Rust Jsonnet interpreter that renders real-world configurations 17-25x faster than go-jsonnet in its author's hyperfine runs and beats it on every listed benchmark. | A | ✅ Holds up |
| [**quickjs-jit (JIT for QuickJS-NG with rquickjs bindings)**](language-runtimes/longbridge-rquickjs.md) | Longbridge's JIT for rquickjs: up to 49x faster than the QuickJS-NG interpreter on scalar, numeric and call-heavy loops, level on strings, JSON and regexp, and slower than Bun throughout. | A | ✅ Holds up |
| [**rsjsonnet (Jsonnet interpreter)**](language-runtimes/eduardosm-rsjsonnet.md) | Rust Jsonnet 0.22 interpreter with a go-jsonnet-like command line; a competitor's benchmark shows it 9-18x faster than go-jsonnet on real-world configurations. | B | ✅ Holds up |
| [**YJIT (CRuby's JIT compiler, written in Rust)**](language-runtimes/ruby-ruby-yjit.md) | CRuby's Rust-written JIT: about 92% faster than the interpreter on Shopify's benchmarks and 15% faster on its production storefronts, at a memory cost. | B | ✅ Holds up |
| [**Bun 1.4 (the Rust port of Bun)**](language-runtimes/oven-sh-bun.md) | Bun's JavaScript runtime and toolkit, ported from Zig to Rust in v1.4; 2-5% faster on HTTP and build benchmarks than the last Zig release, and no longer leaks memory across repeated builds. | C | ✅ Holds up |
| [**iets (Nix client and evaluator re-implemented in Rust)**](language-runtimes/numtide-iets.md) | Rust re-implementation of the Nix client: evaluates NixOS configs 2x to 2.7x faster than Nix on one core, up to 6.3x on four. | C | ✅ Holds up |
| [**monoruby (Ruby VM and JIT compiler)**](language-runtimes/sisshiki1969-monoruby.md) | Ruby implementation with its own JIT, written in Rust from scratch; on its own ruby-bench dashboard it averages 1.55x CRuby+YJIT, winning big on numeric kernels and trailing YJIT on Rails benchmarks. | C | ✅ Holds up |
| [**Raven (Uxn virtual machine, against the uxnemu reference)**](language-runtimes/mkeeter-raven.md) | Uxn VM in safe Rust that beats the C reference emulator by 12-23%, with assembly backends 1.6-1.8x faster on AArch64. | C | ✅ Holds up |
| [**weval (WebAssembly partial evaluator)**](language-runtimes/bytecodealliance-weval.md) | Partial evaluator that turns an existing C/C++ interpreter compiled to Wasm into an ahead-of-time compiler, 2.17x faster on SpiderMonkey and 1.84x on PUC Lua in its authors' PLDI paper. | C | ✅ Holds up |
| [**3va (security-first JavaScript/TypeScript runtime on V8)**](language-runtimes/odinocano-3va.md) | Deny-by-default JS runtime on V8 in Rust; beats Node on HTTP microbenchmarks, far behind it on Postgres and WebSockets, 21% Node-test compatible. | A | 🟡 Holds up in part |
| [**loxcraft (Lox bytecode VM)**](language-runtimes/ajeetdsouza-loxcraft.md) | Lox bytecode compiler and garbage-collected VM in Rust, with an LSP and a WebAssembly playground; roughly on par with the C reference VM clox on half its benchmarks, slower on the object-heavy ones. | A | 🟡 Holds up in part |
| [**MatLivre (MATLAB-language runtime and live script editor)**](language-runtimes/campuslivre-matlivre.md) | Clean-room Rust implementation of MATLAB with a live script editor; 5.5x faster than MATLAB R2023b and 83x faster than Octave by geomean on a 12-case suite that favours its loops. | C | 🟡 Holds up in part |
| [**Perry (TypeScript-to-native ahead-of-time compiler)**](language-runtimes/perryts-perry.md) | Rust-built TypeScript AOT compiler (SWC + LLVM) producing small native binaries; highlights show 3x-4x over Node, but its own full suite wins only 2 of 9 rows against Node and Bun. | C | 🟡 Holds up in part |
| [**pyre (Python in Rust with a PyPy-style tracing JIT)**](language-runtimes/youknowone-pyre.md) | An experimental Python 3.15t in Rust with a PyPy-style meta-tracing JIT; 1.24x to 28.5x faster than CPython on ten synthetic loops, but most of Python is not implemented yet. | C | 🟡 Holds up in part |
| [**WinterJS (Service Workers JavaScript server)**](language-runtimes/wasmerio-winterjs.md) | A Rust HTTP server running WinterCG Service Workers on SpiderMonkey; 150k req/s native vs workerd's 40k on hello-world, but 12.5k as WASIX and now deprecated. | C | 🟡 Holds up in part |
| [**HVM1 (Higher-order Virtual Machine, interaction-net runtime)**](language-runtimes/higherorderco-hvm1.md) | Interaction-net runtime for functional programs: beats GHC only with 8 threads or on λ-encoded code; usually 3x slower on one core. | D | 🟡 Holds up in part |
| [**lulz (LOLCODE on LuaJIT, against lci and CPython)**](language-runtimes/monlih-lulz.md) | LOLCODE 1.3 implementation that transpiles to Lua and runs on LuaJIT: 220x faster than lci on recursive Fibonacci. | D | 🟡 Holds up in part |
| [**Viper (matthart1983; Python interpreter written in Rust)**](language-runtimes/matthart1983-viper.md) | From-scratch Python bytecode interpreter in Rust claiming 9/10 wins over CPython 3.12 on tiny microbenchmarks, four of them within 8% and recursive calls 0.60x. | D | 🟡 Holds up in part |
| [**Edge Python (Python 3.13 subset compiler/VM in Rust, now the interpreter crate)**](language-runtimes/dylan-sutton-chavez-edge-python.md) | A small Rust Python VM whose 10,000x fib(45) win over CPython comes from caching function results; its loop benchmark ties CPython. | C | ❌ Doesn't hold up |
| [**pipa (ES2023 JavaScript runtime)**](language-runtimes/restsend-pipa.md) | A from-scratch Rust JavaScript VM whose README claims to outperform QuickJS while its own V8-suite table shows it 2.4% slower overall. | C | ❌ Doesn't hold up |
| [**rphp (PHP runtime in Rust)**](language-runtimes/jolicode-rphp.md) | An AI-built PHP runtime in Rust; its authors report it 5-15x slower than PHP on pure code, faster only via a fork-per-request mode against PHP's classic mode. | C | ❌ Doesn't hold up |
| [**RunMat (MATLAB-language runtime with a JIT, against GNU Octave)**](language-runtimes/runmat-org-runmat.md) | MATLAB-syntax runtime in Rust; its launch '150-180x faster than Octave' timed whole processes, so every Octave figure is mostly Octave's ~0.9 s startup. | C | ❌ Doesn't hold up |

## [Async combinators](async-utilities/README.md)

**The default:** The futures crate (FuturesUnordered, join_all, buffer_unordered).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fast-ordered-buffer (ordered stream buffering, against futures' buffered)**](async-utilities/josiahbull-fast-ordered-buffer.md) | Order-preserving alternative to futures' buffered that avoids head-of-line stalls, 1.3-1.55x faster wall time on uneven futures at the cost of unbounded buffering. | C | ✅ Holds up |
| [**futures-buffered (FuturesUnorderedBounded and friends)**](async-utilities/conradludgate-futures-buffered.md) | Fixed-capacity FuturesUnordered with one allocation instead of one per future; 4 vs 1,024,004 allocator calls, but only 1.07x faster on its timer test. | C | 🟡 Holds up in part |
| [**stream-future**](async-utilities/berrysoft-stream-future.md) | Proc-macro for async streams with a return value built on nightly coroutines; claims 7x faster than async-stream with no published timings. | C | 🟡 Holds up in part |

## [Clocks and timers](clocks-and-timers/README.md)

**The default:** std::time::Instant::now (clock_gettime(CLOCK_MONOTONIC) through the vDSO on Linux).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**minstant (TSC-based Instant)**](clocks-and-timers/tikv-minstant.md) | Drop-in std::time::Instant that reads the TSC directly on Linux x86; 2.6x faster than std's Instant::now in a 2022 run, and no faster on other platforms. | C | ✅ Holds up |
| [**quanta (TSC-based clock)**](clocks-and-timers/metrics-rs-quanta.md) | TSC-based clock with mockable time and a cached 'recent' time under 2 ns; its 100x lead over Instant::now was measured where the OS clock was unusually slow. | B | 🟡 Holds up in part |

## [Memory allocators](allocators/README.md)

**The default:** The system allocator (glibc malloc, musl malloc, or the macOS allocator).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**mimalloc (global allocator)**](allocators/purpleprotocol-mimalloc-rust.md) | Rust global allocator for Microsoft's mimalloc: 25x faster than musl's malloc in a 48-core test, 4-54% faster than glibc on most real programs. | A | ✅ Holds up |
| [**smalloc (global allocator)**](allocators/zooko-smalloc.md) | A 406-line Rust memory allocator that cut simd-json and rebar benchmark time 18-27% versus the system allocator, in the same band as mimalloc and rpmalloc. | A | ✅ Holds up |
| [**snmalloc-rs (snmalloc global allocator)**](allocators/microsoft-snmalloc.md) | Rust bindings for Microsoft's message-passing allocator; 7.2x faster than glibc on cross-thread frees and 4-18% faster on real programs. | A | ✅ Holds up |
| [**stumpalo (bump allocator)**](allocators/codeberg-org-414owen-stumpalo.md) | A bump allocator with a six-instruction fast path; about 3.3x faster than bumpalo on fixed-size allocations, at parity on runtime-length slices and strings. | A | ✅ Holds up |
| [**Columnation (columnar arena for owned Rust types, against cloning into a Vec)**](allocators/frankmcsherry-columnation.md) | Arena that stores owned Strings and Vecs in a few big regions; refilling it is 7-23x faster than cloning nested records into a Vec. | C | ✅ Holds up |
| [**stackalloc (runtime-sized stack buffers via alloca)**](allocators/notflan-stackalloc-rs.md) | Safe closure API for runtime-sized stack buffers through a C alloca trampoline; 3 vs 13 ns to get a 1 KiB uninitialised buffer compared with Vec. | C | ✅ Holds up |
| [**talc (no_std and WebAssembly allocator)**](allocators/sfbdragon-talc.md) | no_std and WebAssembly allocator; 2.4x the allocation throughput of Rust's default wasm allocator, dlmalloc, in its own benchmark, at about a quarter of the code size. | C | ✅ Holds up |
| [**bump-scope (bump arena with scopes)**](allocators/bluurryy-bump-scope.md) | Bump arena with scopes and checkpoints; matches bumpalo or saves a few instructions per allocation, up to 3.4x fewer when the layout isn't known at compile time. | A | 🟡 Holds up in part |
| [**rpmalloc (rpmalloc-rs global allocator)**](allocators/embarkstudios-rpmalloc-rs.md) | Rust wrapper for rpmalloc, a thread-caching allocator; upstream beats glibc on most 2026 benchmarks, but the crate bundles a 2022-era snapshot. | A | 🟡 Holds up in part |
| [**rusty_alloc (pure-Rust mimalloc remake)**](allocators/remade-with-rust-rusty-alloc.md) | Pure-Rust remake of mimalloc v2.4.5; 0.81x glibc malloc's instructions on lua and perl, and 1.4x to 3.9x faster than esp-alloc on an ESP32-S3. | A | 🟡 Holds up in part |
| [**blink-alloc (bump arena allocator)**](allocators/zakarumych-blink-alloc.md) | Bump arena allocator with drop support and a shared multi-threaded variant; claims 3.8x faster allocation than bumpalo, which bumpalo's rerun didn't reproduce. | B | 🟡 Holds up in part |
| [**tikv-jemallocator (jemalloc global allocator)**](allocators/tikv-jemallocator.md) | Maintained jemalloc bindings that rustc itself uses; 13-14% faster rustc builds on macOS, mixed results against modern glibc. | B | 🟡 Holds up in part |
| [**bumpalo (bump arena allocator)**](allocators/fitzgen-bumpalo.md) | Bump arena for phase-oriented allocation; 2.5x faster than the system allocator for Vec push in its own suite, with a 28-55x headline inflated by the baseline's bookkeeping. | C | 🟡 Holds up in part |
| [**ring-alloc (ring-buffer allocator for short-lived allocations)**](allocators/zakarumych-ring-alloc.md) | Ring-of-chunks allocator for short-lived objects: 4.65x faster than Global on small allocations, but up to 31x slower when a Vec grows by reserve_exact(1). | C | 🟡 Holds up in part |
| [**RingAl (ring buffer allocator, against Vec<u8> on the system allocator)**](allocators/bmuddha-ringal.md) | Ring-buffer allocator for short-lived byte buffers; 1.3-2.8x faster than Vec<u8> in unpublished, pre-0.3 benchmarks on macOS. | C | 🟡 Holds up in part |
| [**obstack (stack-like arena allocator, against Box per node)**](allocators/petertodd-rust-obstack.md) | A stack-like arena allocator for values of any type that its README says builds and frees a linked list about 10x faster than Box. | D | 🟡 Holds up in part |
| [**elfmalloc (allocators-rs)**](allocators/ezrosent-allocators-rs.md) | A 2017 pure-Rust multi-threaded malloc charted against jemalloc and ptmalloc2 under WSL; chart-only results, and it no longer builds on any current compiler. | D | ❌ Doesn't hold up |

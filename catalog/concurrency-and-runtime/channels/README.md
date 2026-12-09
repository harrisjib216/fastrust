# Channels

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** std::sync::mpsc.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**async-unsync (thread-local async channels)**](oliver-giersch-async-unsync.md) | Single-threaded async channels and semaphores with tokio::sync's API; 6-12x faster than Tokio's mpsc when sender and receiver share a task or thread. | C | ✅ Holds up |
| [**splaycast (stream broadcast for many subscribers)**](momentohq-splaycast.md) | A Stream broadcast built for huge subscriber counts: 12.27 ms vs 43.6 ms for tokio::sync::broadcast at 16,384 subscribers, from Momento, with tokio still better below ~128. | C | ✅ Holds up |
| [**std::sync::mpsc (crossbeam-channel implementation, Rust 1.67)**](std-sync-mpsc.md) | Since Rust 1.67 std::sync::mpsc wraps a copy of crossbeam-channel, closing most of the gap that made crossbeam the default recommendation. | D | ✅ Holds up |
| [**crossfire (lock-free async and blocking channels)**](frostyplanet-crossfire-rs.md) | Lock-free channels for async and blocking code; 5-15x Tokio mpsc's throughput in its author's runs, ahead of crossbeam on bounded but not unbounded channels. | A | 🟡 Holds up in part |
| [**nbchan (non-blocking oneshot channel, against std::sync::mpsc)**](sile-nbchan.md) | Lock-free non-blocking oneshot and mpsc channels whose oneshot ran 1.5x to 2.8x faster than std::sync::mpsc for single messages in 2017. | A | 🟡 Holds up in part |
| [**tachyonix (async bounded MPSC channel)**](asynchronics-tachyonix.md) | Async bounded MPSC channel that moved 1.6-2.4x as many messages as tokio::sync::mpsc in its author's 2022 benchmark; behind futures::mpsc only at capacity 1. | A | 🟡 Holds up in part |
| [**thingbuf (async MPSC channel)**](hawkw-thingbuf.md) | Lock-free bounded MPSC channel that reuses slot allocations; 1.8-2.3x faster than Tokio 1.14's mpsc in its own 2021 benchmark, but behind async-channel under contention. | A | 🟡 Holds up in part |
| [**bounded-spsc-queue**](polyfractal-bounded-spsc-queue.md) | A bounded single-producer single-consumer ring buffer; its 2016 README reports 20x to 300x over std's sync_channel while describing the gain as small. | C | 🟡 Holds up in part |
| [**catty (oneshot channel)**](restioson-catty.md) | Minimal oneshot channel that creates and sends about twice as fast as futures::oneshot in an uncontended single-thread microbenchmark. | C | 🟡 Holds up in part |
| [**cupchan (overwriting triple-buffer channel)**](zyansheep-cupchan.md) | Wait-free single-slot channel that hands the latest value from one thread to another by swapping three buffers; faster than crossbeam only when skipping intermediate values is acceptable. | C | 🟡 Holds up in part |
| [**cynosure (RingBuf SPSC queue)**](git-zk2u-com-zk2u-cynosure.md) | Thread-per-core primitives whose SPSC ring buffer beat std::mpsc 2.9x on latency and tokio's mpsc 6x across async threads on an M4 Max. | C | 🟡 Holds up in part |
| [**disruptor (LMAX Disruptor port)**](nicholassm-disruptor-rs.md) | Rust port of the LMAX Disruptor ring buffer; 2x to 8x crossbeam-channel's SPSC throughput in the author's busy-spin benchmark, the top end with batch publication. | C | 🟡 Holds up in part |
| [**disrustor (LMAX Disruptor port)**](sklose-disrustor.md) | Rust port of the LMAX Disruptor ring buffer; only about 1.1x std mpsc per message, and the 27x headline needs batched publishing that mpsc doesn't offer. | C | 🟡 Holds up in part |
| [**fibre (oneshot channels)**](excsn-fibre.md) | Suite of sync/async SPSC, MPSC, SPMC, MPMC and oneshot channels; only its single-sender oneshot is shown beating tokio's, by about 1.3x. | C | 🟡 Holds up in part |
| [**MultiQueue (broadcast/MPMC bounded queue)**](schets-multiqueue.md) | An LMAX Disruptor-style bounded broadcast and MPMC queue with futures support; its 2017 README claims 5-6x std channel throughput for SPSC with busy-waiting. | C | 🟡 Holds up in part |
| [**swap-buffer-queue**](wyfo-swap-buffer-queue.md) | Buffering MPSC queue whose consumer takes the whole buffer at once; beat crossbeam-channel in four of five bounded tests on the author's fork of crossbeam's benchmark. | C | 🟡 Holds up in part |
| [**tokio-mpmc (async MPMC channel)**](crates-io-crates-tokio-mpmc.md) | Async MPMC channel on crossbeam's ArrayQueue and tokio::sync::Notify, billed as 21x faster than tokio's mpsc on a single-threaded benchmark. | C | 🟡 Holds up in part |
| [**whisk (lockless async channels)**](ardaku-whisk.md) | Small zero-dependency no_std async channel that roughly matches flume: a quarter less time per round trip on one thread, 9% more across two. | C | 🟡 Holds up in part |
| [**chenal (bounded MPSC/SPSC/MPMC channels)**](wyfo-chenal.md) | Bounded channels claiming 2x crossbeam_channel and 1.5-10x tachyonix, stated as ratios without published results. | D | 🟡 Holds up in part |
| [**crossbeam-channel**](crossbeam-rs-crossbeam-crossbeam-channel.md) | Multi-producer multi-consumer channels with select!; its speed lead over std::sync::mpsc ended when std adopted its implementation in Rust 1.67. | D | 🟡 Holds up in part |
| [**flume**](zesterer-flume.md) | MPMC channel with sync and async APIs and no unsafe code; its 'always faster than std mpsc' chart predates std adopting crossbeam's design. | D | 🟡 Holds up in part |
| [**hel-rs (Hybrid Event Link)**](vladbpython-hel.md) | A sharded bounded MPMC/SPSC channel with one API for sync and async, charted ahead of sharded crossbeam-channel and flume on dedicated cores. | D | 🟡 Holds up in part |
| [**kanal**](fereidani-kanal.md) | MPMC channel with sync and async APIs that leads most of its own 2025 charts against std mpsc and crossbeam, though not bounded SPSC. | D | 🟡 Holds up in part |
| [**omango (bounded SPSC/MPMC queues)**](tqtrungse-omango.md) | Lock-free bounded and unbounded SPSC/MPMC queues plus WaitGroup and single-flight helpers; chart-only claims of beating std's sync_channel and crossbeam-channel. | D | 🟡 Holds up in part |
| [**postage (async channels: broadcast, dispatch, mpsc, watch)**](austinjones-postage-rs.md) | A feature-rich, executor-agnostic async channel library whose own benchmarks show it no faster than tokio's channels and twice as slow as async-std's on a round trip. | C | ❌ Doesn't hold up |
| [**hopper (disk-backed unbounded mpsc channel)**](postmates-hopper.md) | Unbounded mpsc channel that pages overflow to disk to keep memory bounded; by its own account 30% to 70x slower than std's mpsc. | D | ❌ Doesn't hold up |

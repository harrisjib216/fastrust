# Concurrency and runtime

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Locks](locks/README.md)

**The default:** std::sync::Mutex and RwLock.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**std::sync::Mutex and RwLock (futex-based, Rust 1.62)**](locks/std-sync-mutex.md) | Since Rust 1.62 std's Mutex, RwLock and Condvar on Linux are futex-based; the Mutex ran 2-4x faster than the pthread one it replaced in lock-bench. | B | ✅ Holds up |
| [**spin (spin::Mutex)**](locks/codeberg-org-zesterer-spin.md) | Spin-based Mutex, RwLock and Once for no_std; with std available it trails std's futex Mutex under contention and ties or wins only when idle. | B | 🟡 Holds up in part |
| [**arc-swap (ArcSwap)**](locks/vorner-arc-swap.md) | Atomic Arc swap with wait-free reads for read-mostly shared state; its edge over RwLock<Arc<T>> is stated in words, never measured in public. | D | 🟡 Holds up in part |
| [**parking_lot (Mutex and RwLock)**](locks/amanieu-parking-lot.md) | Compact adaptive Mutex and RwLock whose old '5x faster than std' claim predates std's futex locks; today std wins under heavy contention. | B | ❌ Doesn't hold up |

## [Channels](channels/README.md)

**The default:** std::sync::mpsc.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**std::sync::mpsc (crossbeam-channel implementation, Rust 1.67)**](channels/std-sync-mpsc.md) | Since Rust 1.67 std::sync::mpsc wraps a copy of crossbeam-channel, closing most of the gap that made crossbeam the default recommendation. | D | ✅ Holds up |
| [**crossfire (lock-free async and blocking channels)**](channels/frostyplanet-crossfire-rs.md) | Lock-free channels for async and blocking code; 5-15x Tokio mpsc's throughput in its author's runs, ahead of crossbeam on bounded but not unbounded channels. | A | 🟡 Holds up in part |
| [**tachyonix (async bounded MPSC channel)**](channels/asynchronics-tachyonix.md) | Async bounded MPSC channel that moved 1.6-2.4x as many messages as tokio::sync::mpsc in its author's 2022 benchmark; behind futures::mpsc only at capacity 1. | A | 🟡 Holds up in part |
| [**thingbuf (async MPSC channel)**](channels/hawkw-thingbuf.md) | Lock-free bounded MPSC channel that reuses slot allocations; 1.8-2.3x faster than Tokio 1.14's mpsc in its own 2021 benchmark, but behind async-channel under contention. | A | 🟡 Holds up in part |
| [**crossbeam-channel**](channels/crossbeam-rs-crossbeam-crossbeam-channel.md) | Multi-producer multi-consumer channels with select!; its speed lead over std::sync::mpsc ended when std adopted its implementation in Rust 1.67. | D | 🟡 Holds up in part |
| [**flume**](channels/zesterer-flume.md) | MPMC channel with sync and async APIs and no unsafe code; its 'always faster than std mpsc' chart predates std adopting crossbeam's design. | D | 🟡 Holds up in part |
| [**kanal**](channels/fereidani-kanal.md) | MPMC channel with sync and async APIs that leads most of its own 2025 charts against std mpsc and crossbeam, though not bounded SPSC. | D | 🟡 Holds up in part |

## [Async runtimes](async-runtimes/README.md)

**The default:** Tokio's multi-threaded runtime.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**glommio (io_uring thread-per-core runtime)**](async-runtimes/datadog-glommio.md) | Datadog's thread-per-core io_uring runtime; 1.4-2.3x Tokio's peak QPS at 4-16 cores in a third-party 2021 echo benchmark, slower on one core. | A | 🟡 Holds up in part |
| [**monoio (io_uring thread-per-core runtime)**](async-runtimes/monoio-rs-monoio.md) | Thread-per-core io_uring runtime from ByteDance; 2-3x Tokio's peak QPS on a 4-16 core echo server in its 2021 benchmark. | A | 🟡 Holds up in part |
| [**smol**](async-runtimes/smol-rs-smol.md) | Small async runtime from the smol-rs crates; 2.5-3.6x lower ping-pong latency than Tokio's multi-threaded runtime at high message rates in third-party tests, no gain at low rates. | B | 🟡 Holds up in part |
| [**async-std**](async-runtimes/async-rs-async-std.md) | Discontinued std-like async runtime whose 2019 launch microbenchmarks showed up to 1.95x faster task spawning than Tokio. | C | 🟡 Holds up in part |
| [**Tokio multi-threaded scheduler rewrite (2019)**](async-runtimes/tokio-rs-tokio-scheduler-2019.md) | Tokio's 2019 scheduler rewrite, the basis of its multi-threaded runtime since 0.2; 12x on one microbenchmark, 34% on a Hyper server. | C | 🟡 Holds up in part |

## [Data parallelism](parallelism/README.md)

**The default:** std::thread with hand-split work.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**chili (heartbeat-scheduled fork-join)**](parallelism/dragostis-chili.md) | Rust port of Spice's heartbeat fork-join; several times faster than rayon::join on very fine-grained recursion, the case rayon handles worst. | C | 🟡 Holds up in part |
| [**orx-parallel (parallel iterators on concurrent iterators)**](parallelism/orxfun-orx-parallel.md) | Parallel iterators where workers pull chunks from a shared concurrent iterator; well ahead of rayon on early-exit and fallible pipelines, behind it on recursion and sorting. | C | 🟡 Holds up in part |
| [**rayon (work-stealing data parallelism)**](parallelism/rayon-rs-rayon.md) | Work-stealing parallel iterators and join; its published speedups are against sequential code, not against hand-split std::thread. | C | 🟡 Holds up in part |
| [**Paralight (parallel iterators over indexed sources)**](parallelism/gendx-paralight.md) | Lightweight parallel iterators for slices, ranges and Vecs; its rayon comparison was run on the precursor inside the author's vote counter, not on the crate. | D | 🟡 Holds up in part |

## [Lazy statics and one-time init](lazy-and-once/README.md)

**The default:** lazy_static.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**once_cell (sync::Lazy)**](lazy-and-once/matklad-once-cell.md) | Lazy statics without a macro, now mostly in std as OnceLock and LazyLock; access speed matches lazy_static, so pick it for API, not speed. | B | ❌ Doesn't hold up |

## [Async combinators](async-utilities/README.md)

**The default:** The futures crate (FuturesUnordered, join_all, buffer_unordered).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**futures-buffered (FuturesUnorderedBounded and friends)**](async-utilities/conradludgate-futures-buffered.md) | Fixed-capacity FuturesUnordered with one allocation instead of one per future; 4 vs 1,024,004 allocator calls, but only 1.07x faster on its timer test. | C | 🟡 Holds up in part |

## [Clocks and timers](clocks-and-timers/README.md)

**The default:** std::time::Instant::now (clock_gettime(CLOCK_MONOTONIC) through the vDSO on Linux).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**minstant (TSC-based Instant)**](clocks-and-timers/tikv-minstant.md) | Drop-in std::time::Instant that reads the TSC directly on Linux x86; 2.6x faster than std's Instant::now in a 2022 run, and no faster on other platforms. | C | ✅ Holds up |
| [**quanta (TSC-based clock)**](clocks-and-timers/metrics-rs-quanta.md) | TSC-based clock with mockable time and a cached 'recent' time under 2 ns; its 100x lead over Instant::now was measured where the OS clock was unusually slow. | C | 🟡 Holds up in part |

## [Memory allocators](allocators/README.md)

**The default:** The system allocator (glibc malloc, musl malloc, or the macOS allocator).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**mimalloc (global allocator)**](allocators/purpleprotocol-mimalloc-rust.md) | Rust global allocator for Microsoft's mimalloc: 25x faster than musl's malloc in a 48-core test, 4-54% faster than glibc on most real programs. | A | ✅ Holds up |
| [**snmalloc-rs (snmalloc global allocator)**](allocators/microsoft-snmalloc.md) | Rust bindings for Microsoft's message-passing allocator; 7.2x faster than glibc on cross-thread frees and 4-18% faster on real programs. | A | ✅ Holds up |
| [**talc (no_std and WebAssembly allocator)**](allocators/sfbdragon-talc.md) | no_std and WebAssembly allocator; 2.4x the allocation throughput of Rust's default wasm allocator, dlmalloc, in its own benchmark, at about a quarter of the code size. | C | ✅ Holds up |
| [**bump-scope (bump arena with scopes)**](allocators/bluurryy-bump-scope.md) | Bump arena with scopes and checkpoints; matches bumpalo or saves a few instructions per allocation, up to 3.4x fewer when the layout isn't known at compile time. | A | 🟡 Holds up in part |
| [**rpmalloc (rpmalloc-rs global allocator)**](allocators/embarkstudios-rpmalloc-rs.md) | Rust wrapper for rpmalloc, a thread-caching allocator; upstream beats glibc on most 2026 benchmarks, but the crate bundles a 2022-era snapshot. | A | 🟡 Holds up in part |
| [**tikv-jemallocator (jemalloc global allocator)**](allocators/tikv-jemallocator.md) | Maintained jemalloc bindings that rustc itself uses; 13-14% faster rustc builds on macOS, mixed results against modern glibc. | B | 🟡 Holds up in part |
| [**blink-alloc (bump arena allocator)**](allocators/zakarumych-blink-alloc.md) | Bump arena allocator with drop support and a shared multi-threaded variant; claims 3.8x faster allocation than bumpalo, which bumpalo's rerun didn't reproduce. | C | 🟡 Holds up in part |
| [**bumpalo (bump arena allocator)**](allocators/fitzgen-bumpalo.md) | Bump arena for phase-oriented allocation; 2.5x faster than the system allocator for Vec push in its own suite, with a 28-55x headline inflated by the baseline's bookkeeping. | C | 🟡 Holds up in part |

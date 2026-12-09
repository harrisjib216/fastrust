# Locks

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** std::sync::Mutex and RwLock.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**active_standby (double-buffered reader-writer lock)**](matanmarkind-active-standby.md) | Lock that keeps two copies of the data so readers never wait on the writer; reads under load are 20-40x cheaper than parking_lot::RwLock, at the price of writes applied twice. | A | ✅ Holds up |
| [**std::sync::Mutex and RwLock (futex-based, Rust 1.62)**](std-sync-mutex.md) | Since Rust 1.62 std's Mutex, RwLock and Condvar on Linux are futex-based; the Mutex ran 2-4x faster than the pthread one it replaced in lock-bench. | B | ✅ Holds up |
| [**atomic-time (AtomicDuration, AtomicInstant, AtomicSystemTime)**](al8n-atomic-time.md) | Atomic Duration, Instant and SystemTime on 128-bit atomics; loads 2x to 4x faster than std's RwLock alone and hundreds of times faster beside other readers. | C | ✅ Holds up |
| [**spin (spin::Mutex)**](codeberg-org-zesterer-spin.md) | Spin-based Mutex, RwLock and Once for no_std; with std available it trails std's futex Mutex under contention and ties or wins only when idle. | B | 🟡 Holds up in part |
| [**crossbeam-arccell (epoch-based updatable Arc)**](k3d3-crossbeam-arccell.md) | Read-mostly updatable Arc on crossbeam-epoch: loads 3x faster than std RwLock uncontended, updates 18x slower, and every release is yanked. | C | 🟡 Holds up in part |
| [**genswap (generation-tracked cached reads over ArcSwap)**](temporalxyz-genswap.md) | Per-reader cached Arc with a generation counter on top of ArcSwap; its 5-1600x is measured against load_full(), not against ArcSwap's own Cache, which does the same thing. | C | 🟡 Holds up in part |
| [**hazarc (wait-free AtomicArc with hazard-pointer-style slots)**](wyfo-hazarc.md) | Wait-free atomically swappable Arc that loaded 2.5x and stored 8.2x faster than arc-swap on an Apple M3, but loaded slightly slower than arc-swap on a Ryzen 5800X. | C | 🟡 Holds up in part |
| [**hurdles (spinning counter-based thread barrier, against std::sync::Barrier)**](jonhoo-hurdles.md) | A counter-based spinning thread barrier that took 7x to 50x less time per round than std::sync::Barrier in its 2017 benchmarks. | C | 🟡 Holds up in part |
| [**rw_lease (single-atomic reader-writer lease)**](irrustible-rw-lease.md) | Reader-writer lease packed into one atomic word; its 2020 macOS numbers beat std's then-boxed locks on creation and uncontended reads but lost to std::Mutex under contention. | C | 🟡 Holds up in part |
| [**tokio_rcu (RcuBox)**](roeeshoshani-tokio-rcu.md) | Linux-kernel-style RCU for Tokio: a read is one pointer load, much faster than arc-swap in the author's asymmetric benchmark; writes have long tails. | C | 🟡 Holds up in part |
| [**widerwlock (partitioned RwLock)**](mohrezaei-widerwlock.md) | 8-way partitioned reader-writer lock, about 4.9x faster than std RwLock with 8 readers on Windows but 2.2x slower in a write-heavy mix. | C | 🟡 Holds up in part |
| [**xutex (hybrid sync/async locks, against tokio::sync)**](fereidani-xutex.md) | Mutex, RwLock, Semaphore and friends usable from both sync and async code: 2-6x faster than tokio::sync under contention in its table, on par with std for blocking use. | C | 🟡 Holds up in part |
| [**arc-swap (ArcSwap)**](vorner-arc-swap.md) | Atomic Arc swap with wait-free reads for read-mostly shared state; its edge over RwLock<Arc<T>> is stated in words, never measured in public. | D | 🟡 Holds up in part |
| [**orx-concurrent-vec (ConcurrentVec)**](orxfun-orx-concurrent-vec.md) | Lock-free growable vector with per-element concurrent access; four times the operations of Arc<Mutex<Vec<T>>> with 2 readers in its README chart. | D | 🟡 Holds up in part |
| [**parking_lot (Mutex and RwLock)**](amanieu-parking-lot.md) | Compact adaptive Mutex and RwLock whose old '5x faster than std' claim predates std's futex locks; today std wins under heavy contention. | B | ❌ Doesn't hold up |
| [**fast-async-mutex (spinning async Mutex/RwLock)**](mnwa-fast-async-mutex.md) | Atomic-flag async mutex that busy-wakes waiting tasks instead of queueing them; its 1.2-1.5x wins come from an uncontended, spawn-dominated benchmark. | C | ❌ Doesn't hold up |
| [**libmcs (MCS lock Mutex)**](topecongiro-libmcs.md) | A std::sync::Mutex-compatible MCS queue lock; its one benchmark (1.23x over the 2017 std Mutex) uses a timer that drops whole seconds. | C | ❌ Doesn't hold up |

# Object pools and concurrent slabs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** Mutex<Vec<T>> / Mutex<Slab<T>>, or plain allocation.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**obj-pool**](artemshein-obj-pool.md) | Typed object arena with 4-byte NonZeroU32 handles; inserts and slot reuse take roughly half slab's time in its own benchmark, with reads and iteration tied. | C | ✅ Holds up |
| [**poolshark (thread-local and global object pools)**](estokes-poolshark.md) | Object pools that hand back cleared Vec, String and HashMap allocations; the thread-local pool was up to 6.7x faster than allocating fresh in its report. | C | ✅ Holds up |
| [**sharded-slab (lock-free concurrent slab and pool)**](hawkw-sharded-slab.md) | Lock-free sharded slab and object pool; beats a locked Slab under contention in charts only, and lost to plain allocation and Mutex<Vec<T>> when objects cross threads in a competitor's runs. | B | 🟡 Holds up in part |
| [**buffer_sv2 (Stratum V2 BufferPool)**](stratum-mining-stratum-buffer-sv2.md) | Thread-safe pool of reusable byte buffers from the Stratum V2 stack; 4x faster than allocating per message when buffers cross threads, 1.4x single-threaded (2021 numbers). | C | 🟡 Holds up in part |
| [**lifeguard (object pool)**](zslayton-lifeguard.md) | Single-threaded object pool that hands out recycled Strings and Vecs; 5-9x faster than fresh allocation in a macOS microbenchmark that measures nothing else. | C | 🟡 Holds up in part |
| [**lockfree-object-pool (LinearObjectPool)**](evaillant-lockfree-object-pool.md) | Lock-free object pool of 32-slot pages; beats plain allocation and Mutex<Vec<T>> on creation and one-at-a-time hand-off, but was 9x slower than plain allocation with thousands of objects out. | C | 🟡 Holds up in part |
| [**mempool**](burntsushi-mempool.md) | A deprecated per-thread value pool whose owner-thread fast path took 1 ns against 46 ns for a Mutex pool in 2016; its author points users to thread_local instead. | C | 🟡 Holds up in part |
| [**object-pool**](cjp10-object-pool.md) | Object pool on a parking_lot Mutex<Vec<T>>; a 25 ns pull-and-return beats allocating a buffer by 1.7-3x below 16 MiB, but was 1.38x slower with many buffers out in a third-party run. | C | 🟡 Holds up in part |
| [**recycler**](frankmcsherry-recycler.md) | Recycles the owned buffers of nested Vecs and Strings so the next value reuses them; about 2x faster than fresh allocation in its 2015 microbenchmark. | C | 🟡 Holds up in part |
| [**shared_arena (thread-safe memory pool)**](sebastiencs-shared-arena.md) | Bitmap-paged free-list pool whose allocations are 6-8x faster than glibc Box::new in an allocation-only microbenchmark from 2020. | C | 🟡 Holds up in part |
| [**refpool (pooled Box and Rc)**](bodil-refpool.md) | Box and Rc replacements that recycle memory through a thread-local pool; claimed 2x faster than the system allocator on Linux and 5-6x on Windows, with no published numbers. | D | 🟡 Holds up in part |

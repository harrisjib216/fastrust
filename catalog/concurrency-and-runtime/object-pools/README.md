# Object pools and concurrent slabs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** Mutex<Vec<T>> / Mutex<Slab<T>>, or plain allocation.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**sharded-slab (lock-free concurrent slab and pool)**](hawkw-sharded-slab.md) | Lock-free sharded slab and object pool; beats a locked Slab under contention in charts only, and lost to plain allocation and Mutex<Vec<T>> when objects cross threads in a competitor's runs. | B | 🟡 Holds up in part |
| [**lockfree-object-pool (LinearObjectPool)**](evaillant-lockfree-object-pool.md) | Lock-free object pool of 32-slot pages; beats plain allocation and Mutex<Vec<T>> on creation and one-at-a-time hand-off, but was 9x slower than plain allocation with thousands of objects out. | C | 🟡 Holds up in part |
| [**object-pool**](cjp10-object-pool.md) | Object pool on a parking_lot Mutex<Vec<T>>; a 25 ns pull-and-return beats allocating a buffer by 1.7-3x below 16 MiB, but was 1.38x slower with many buffers out in a third-party run. | C | 🟡 Holds up in part |

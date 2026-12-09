# Atomics and concurrent counters

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** A single AtomicUsize/AtomicU64 updated with fetch_add.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**contatori (sharded atomic counters, against a single AtomicU64)**](awgn-contatori.md) | Sharded, cache-line-padded counters and stats: about 100x the throughput of one contended AtomicU64 with 8 writer threads. | C | ✅ Holds up |
| [**fast-counter (sharded concurrent counter)**](jackthomson2-fast-counter.md) | Sharded atomic counter; 59x faster than a single AtomicIsize when 16 threads increment it at once, no faster with one thread. | C | ✅ Holds up |
| [**trc (Trc, a thread-reference-counted smart pointer)**](ericlbuehler-trc.md) | Biased reference counting instead of Arc: up to 8.92x faster on clone-heavy loops, but threads in its benchmark never run concurrently. | C | 🟡 Holds up in part |

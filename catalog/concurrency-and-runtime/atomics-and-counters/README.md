# Atomics and concurrent counters

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** A single AtomicUsize/AtomicU64 updated with fetch_add.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fast-counter (sharded concurrent counter)**](jackthomson2-fast-counter.md) | Sharded atomic counter; 59x faster than a single AtomicIsize when 16 threads increment it at once, no faster with one thread. | C | ✅ Holds up |

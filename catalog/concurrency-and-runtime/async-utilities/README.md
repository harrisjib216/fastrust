# Async combinators

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** The futures crate (FuturesUnordered, join_all, buffer_unordered).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fast-ordered-buffer (ordered stream buffering, against futures' buffered)**](josiahbull-fast-ordered-buffer.md) | Order-preserving alternative to futures' buffered that avoids head-of-line stalls, 1.3-1.55x faster wall time on uneven futures at the cost of unbounded buffering. | C | ✅ Holds up |
| [**futures-buffered (FuturesUnorderedBounded and friends)**](conradludgate-futures-buffered.md) | Fixed-capacity FuturesUnordered with one allocation instead of one per future; 4 vs 1,024,004 allocator calls, but only 1.07x faster on its timer test. | C | 🟡 Holds up in part |
| [**stream-future**](berrysoft-stream-future.md) | Proc-macro for async streams with a return value built on nightly coroutines; claims 7x faster than async-stream with no published timings. | C | 🟡 Holds up in part |

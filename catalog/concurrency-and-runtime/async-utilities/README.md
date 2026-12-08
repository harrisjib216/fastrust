# Async combinators

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** The futures crate (FuturesUnordered, join_all, buffer_unordered).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**futures-buffered (FuturesUnorderedBounded and friends)**](conradludgate-futures-buffered.md) | Fixed-capacity FuturesUnordered with one allocation instead of one per future; 4 vs 1,024,004 allocator calls, but only 1.07x faster on its timer test. | C | 🟡 Holds up in part |

# Files and directories

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** std::fs and walkdir.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**jwalk (parallel directory walk)**](byron-jwalk.md) | Parallel, sorted, streaming directory walker on rayon; about 3.6x walkdir on deep trees with 8 threads, no faster on one thread. | C | 🟡 Holds up in part |

# Memory reclamation for lock-free structures

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** crossbeam-epoch.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**kovan (wait-free memory reclamation)**](vertexclique-kovan.md) | Wait-free safe memory reclamation for lock-free structures; pins 4.9x faster than crossbeam-epoch, but whole-structure workloads gain 1.07x to 1.5x. | C | 🟡 Holds up in part |

# Data parallelism

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** std::thread with hand-split work.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**chili (heartbeat-scheduled fork-join)**](dragostis-chili.md) | Rust port of Spice's heartbeat fork-join; several times faster than rayon::join on very fine-grained recursion, the case rayon handles worst. | C | 🟡 Holds up in part |
| [**rayon (work-stealing data parallelism)**](rayon-rs-rayon.md) | Work-stealing parallel iterators and join; its published speedups are against sequential code, not against hand-split std::thread. | C | 🟡 Holds up in part |

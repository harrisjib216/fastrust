# Thread pools

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** The threadpool crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rusty_pool**](robinfriedli-rusty-pool.md) | Self-sizing thread pool on crossbeam channels that took jobs about twice as fast as the threadpool crate in 2021 tests, before std::sync::mpsc adopted crossbeam's design. | C | 🟡 Holds up in part |

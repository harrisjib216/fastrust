# Thread pools

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** The threadpool crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Pyroxide (Rust task engine for Python, isolated processes and WASM, PyPI: pyro3)**](emivvvvv-pyroxide.md) | A Rust task engine for Python that roughly matches the standard executors, beating them only on some batches and on warm WASM calls. | A | ✅ Holds up |
| [**rusty_pool**](robinfriedli-rusty-pool.md) | Self-sizing thread pool on crossbeam channels that took jobs about twice as fast as the threadpool crate in 2021 tests, before std::sync::mpsc adopted crossbeam's design. | B | 🟡 Holds up in part |
| [**affinitypool (sharded blocking-task pool)**](surrealdb-affinitypool.md) | SurrealDB's pool for blocking work from async code; up to 6.9x tokio's spawn_blocking with several producers, but rayon wins single-task round trips. | C | 🟡 Holds up in part |
| [**lagoon (thread pool)**](zesterer-lagoon.md) | Thread pool with scoped and awaitable jobs that ran 100,000 trivial jobs 3.6x sooner than the threadpool crate, in a benchmark where its one apparent rival did not wait for its jobs. | C | 🟡 Holds up in part |
| [**uvth (thread pool)**](crates-io-crates-uvth.md) | Thread-pool alternative to the threadpool crate claiming 9x lower overhead in an unpublished 2019 benchmark; since 3.0.2 its shutdown no longer waits for queued jobs. | D | 🟡 Holds up in part |

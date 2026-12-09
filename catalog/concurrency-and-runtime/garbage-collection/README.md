# Garbage collection and shared ownership

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** Rc<T>/Arc<T> reference counting (or the Rust-GC gc crate).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**hybrid-rc (biased reference counting, against std Rc and Arc)**](gitlab-com-cg909-rust-hybrid-rc.md) | Biased reference counting: one allocation usable as a non-atomic Rc on its owner thread and an atomic Arc elsewhere, at std's per-op costs. | C | ✅ Holds up |
| [**wrc (weighted reference counting pointer, against Arc)**](harton-dev-james-wrc.md) | A thread-safe weighted reference-counting pointer that cloned and dropped about 1.3x faster than Arc in its 2026 single-threaded Criterion run. | C | ✅ Holds up |
| [**Alloy (rustc fork with a tracing garbage-collected Gc<T>)**](softdevteam-alloy.md) | Research rustc fork adding a tracing Gc<T>; about 5% slower than Rc<T> across its paper's suite, 1.3x faster only on an allocation-heavy microbenchmark. | C | 🟡 Holds up in part |
| [**defer-drop**](lucretiel-defer-drop.md) | Wrapper that sends values to a background thread to be dropped, cutting a 102 ms drop to 178 µs on the calling thread. | C | 🟡 Holds up in part |

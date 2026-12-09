# Garbage collection and shared ownership

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** Rc<T>/Arc<T> reference counting (or the Rust-GC gc crate).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Alloy (rustc fork with a tracing garbage-collected Gc<T>)**](softdevteam-alloy.md) | Research rustc fork adding a tracing Gc<T>; about 5% slower than Rc<T> across its paper's suite, 1.3x faster only on an allocation-heavy microbenchmark. | C | 🟡 Holds up in part |

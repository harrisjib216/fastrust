# Lazy statics and one-time init

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** lazy_static.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**per-thread-object (per-object thread-local storage)**](quininer-per-thread-object.md) | Per-object thread-local storage built on std::thread_local!; its README's 1.69x lead over the thread_local crate dates from May 2020 and predates thread_local 1.1. | C | 🟡 Holds up in part |
| [**once_cell (sync::Lazy)**](matklad-once-cell.md) | Lazy statics without a macro, now mostly in std as OnceLock and LazyLock; access speed matches lazy_static, so pick it for API, not speed. | B | ❌ Doesn't hold up |

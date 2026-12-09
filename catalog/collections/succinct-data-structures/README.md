# Succinct data structures (rank/select, wavelet trees)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** sdsl-lite (C++) or the sucds crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**qwt (Quad Wavelet Tree)**](rossanoventurini-qwt.md) | Rust wavelet tree on a 4-ary layout that halves cache misses, answering access, rank and select about 2x faster than sdsl-lite and sucds in less space. | A | ✅ Holds up |

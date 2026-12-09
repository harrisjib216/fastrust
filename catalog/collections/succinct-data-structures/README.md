# Succinct data structures (rank/select, wavelet trees)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** sdsl-lite (C++) or the sucds crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**qwt (Quad Wavelet Tree)**](rossanoventurini-qwt.md) | Rust wavelet tree on a 4-ary layout that halves cache misses, answering access, rank and select about 2x faster than sdsl-lite and sucds in less space. | A | ✅ Holds up |
| [**rsdict (compressed rank/select bitmap)**](sujayakar-rsdict.md) | Compressed rank/select bitmap after Navarro and Providel; much faster select than binary search over succinct's Rank9 (29.9 us vs 255.8 us per 1,000 queries), with rank between Jacobson and Rank9. | A | ✅ Holds up |
| [**fcsd (front-coded string dictionary)**](kampersanda-fcsd.md) | Front-coded, bucketed string dictionary with ID-to-key decoding; builds about 10x faster than an fst Map and iterates faster at similar size, but looks keys up 1.5-2x slower. | A | 🟡 Holds up in part |

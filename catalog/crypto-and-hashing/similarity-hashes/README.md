# Similarity (fuzzy) hashes (TLSH, ssdeep)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md)</sub>

**The default:** The tlsh crate (tlsh-rs, a Rust port of Trend Micro's reference TLSH), or ssdeep.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**tlsh2 (TLSH similarity hash)**](vthib-tlsh.md) | TLSH fuzzy hashing, 1.8-2.5x faster than the tlsh-rs port at building digests in a third-party benchmark, though fast-tlsh is faster still. | B | ✅ Holds up |
| [**Rensa (MinHash and LSH deduplication, Python package)**](beowolx-rensa.md) | Rust MinHash/LSH for Python; its sampling rho pipeline is 608x faster than Datasketch on average, a comparison against full-set MinHash rather than like for like. | C | 🟡 Holds up in part |

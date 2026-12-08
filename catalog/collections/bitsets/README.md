# Bitsets and bit vectors

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** fixedbitset, or bit-vec/bit-set.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**bitvec_simd (SIMD bit vector)**](gccfeli-bitvec-simd.md) | Bit vector stored as 256-bit SIMD lanes; 4.1x faster than bit-vec on one AND benchmark from 2022, and 1280x faster than a slow bitvec 1.0.0 path. | C | 🟡 Holds up in part |

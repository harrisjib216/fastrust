# Bitsets and bit vectors

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** fixedbitset, or bit-vec/bit-set.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**bitvec_simd (SIMD bit vector)**](gccfeli-bitvec-simd.md) | Bit vector stored as 256-bit SIMD lanes; 4.1x faster than bit-vec on one AND benchmark from 2022, and 1280x faster than a slow bitvec 1.0.0 path. | B | 🟡 Holds up in part |
| [**bittyset**](arucil-bittyset.md) | BitSet that inserted and removed about 3x faster than the bit-set crate in a 2020 benchmark. | C | 🟡 Holds up in part |
| [**bitvector (bitset with set operators)**](zhaihj-bitvector.md) | Small Vec<u64> bitset with set operators; its README beats std's HashSet and BTreeSet about 5x on tiny sets but never compares other bitset crates. | C | 🟡 Holds up in part |
| [**smol_bitmap (inline-storage bitmap, against bitvec)**](can1357-smol-bitmap.md) | 16-byte bitmap that keeps up to 127 bits inline: 2-6x faster than bitvec for small sets and on iteration, slightly slower at random access on larger ones. | C | 🟡 Holds up in part |

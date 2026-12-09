# Hashers for maps and sets

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** std HashMap's RandomState (SipHash-1-3).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fnv (Fowler-Noll-Vo hasher)**](servo-rust-fnv.md) | Unkeyed, byte-at-a-time FNV-1a Hasher; about 4.6x faster than SipHash on a u64 and ahead up to about 15-byte strings, but far slower on long keys. | A | ✅ Holds up |
| [**foldhash (folded-multiply hasher, hashbrown's default)**](orlp-foldhash.md) | Portable, seeded hasher built on a folded multiply; about 5x faster than SipHash-1-3 across hash-table workloads. | A | ✅ Holds up |
| [**rapidhash (wyhash successor)**](hoxxep-rapidhash.md) | Portable rapidhash/wyhash-family hasher with randomized secrets; about 5x faster than SipHash-1-3 and slightly ahead of foldhash. | A | ✅ Holds up |
| [**farmhash (pure-Rust port of Google FarmHash 1.1)**](seiflotfy-rust-farmhash.md) | Pure-Rust FarmHash: about 3.6x faster than SipHash on dictionary words in its README, and 2.4x to 6x faster than std's DefaultHasher across sizes in a 2026 independent run. | B | ✅ Holds up |
| [**derive_hash_fast (whole-struct hashing, against #[derive(Hash)])**](shnatsel-rust-derive-hash-fast.md) | Hash a padding-free struct as one byte slice instead of field by field: 1.6-7x faster with std's hasher and up to about 56x on slices of newtypes. | C | ✅ Holds up |
| [**aHash (AES-based keyed hasher)**](tkaitchuck-ahash.md) | Keyed, randomly seeded hasher for HashMap that uses AES instructions where available; several times faster than SipHash-1-3. | A | 🟡 Holds up in part |
| [**fxhash (the original FxHash crate)**](cbreeden-fxhash.md) | The original Firefox/rustc FxHasher as a crate: about 25x faster than SipHash on a u64 and 3.7x at 15 bytes, even on long strings, and superseded by rustc-hash 2. | A | 🟡 Holds up in part |
| [**gxhash (AES/SIMD hasher)**](ogxd-gxhash.md) | AES- and SIMD-based hasher that is fastest on long keys but slower than foldhash or rapidhash on integers, and needs AES at build time. | B | 🟡 Holds up in part |
| [**rustc-hash (FxHasher, rewritten in 2.0)**](rust-lang-rustc-hash.md) | The rustc compiler's unkeyed FxHasher; fastest on integer keys, with no DoS resistance and known collision patterns. | B | 🟡 Holds up in part |
| [**hash_hasher (pass-through Hasher for already-hashed keys)**](fraser999-hash-hasher.md) | A Hasher that just XORs the last 8 bytes of the key into a u64, for keys that are already hashes; HashSet inserts of random digests were 2.8x to 4.8x faster than with the default SipHash. | C | 🟡 Holds up in part |
| [**hashers (collection of non-cryptographic Hashers: FNV, FxHash, lookup3, SpookyHash and others)**](tmmcguire-hashers.md) | Collection of classic non-cryptographic Hashers; in its author's 2018 HashMap test only 32-bit FxHash clearly beat SipHash (1.8x), most were within 12% and some up to 3.4x slower. | C | 🟡 Holds up in part |
| [**ihash (AES-based non-cryptographic hash)**](atomgit-com-i18n-site-rs-ihash.md) | AES-round hasher that roughly doubles std SipHash on u64 HashMap keys and passes SMHasher3, but FxHash and foldhash match or beat it in HashMaps. | C | 🟡 Holds up in part |
| [**metrohash (MetroHash64/128 Hasher)**](arthurprs-metrohash-rs.md) | MetroHash64/128 as a Hasher with MetroHashMap aliases; 2.3x to 5.7x faster than SipHash-2-4 in 2017 benchmarks, not measured against std's SipHash-1-3. | C | 🟡 Holds up in part |
| [**int_hash (pass-through integer hasher, every release yanked)**](alexheretic-int-hash.md) | Pass-through hasher for integer keys; 1.2-21.6x faster than SipHash in 2018 but tied with FxHash, so its author withdrew it and yanked every release. | C | ❌ Doesn't hold up |

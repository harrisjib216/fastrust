# fnv (Fowler-Noll-Vo hasher)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Hashers for maps and sets](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟡 stale

> Unkeyed, byte-at-a-time FNV-1a Hasher; about 4.6x faster than SipHash on a u64 and ahead up to about 15-byte strings, but far slower on long keys.

| | |
|---|---|
| **Beats** | std HashMap's RandomState (SipHash-1-3) |
| **Claimed result** | Claimed: more efficient for smaller hash keys, with no numbers. Independent (aHash comparison, fnv 1.0.7 against std's SipHash-1-3, hash only, 2026-11): u64 1.54 vs 7.15 ns; 1-byte string 0.62 vs 6.19 ns; 15-byte string 4.35 vs 8.67 ns; 31 bytes 11.3 vs 10.8 ns; 1023 bytes 793 vs 137 ns; long strings 1.26 vs 7.80 GB per second. About 4.6x faster on u64, 10x on 1 byte and 2.0x on 15 bytes, about even at 31 bytes and 5.8x slower at 1023 bytes (ratios derived from page data) |
| **Workload** | Hashing one value repeatedly through BuildHasher::hash_one, as a HashMap does: a u64 and strings of 1 to 1,023 bytes, plus throughput on strings of 1 KB to 64 KB. Hash-table operations are not timed per hasher. |
| **Metric** | time (ns per hash); throughput (GB per second) for long strings |
| **Hardware** | AMD Ryzen AI 9 465 (Zen 5, up to 5.1 GHz), one core |
| **OS** | Linux |
| **Toolchain** | rustc 1.102.0-nightly (2026-11-22), RUSTFLAGS="-C target-cpu=native", Criterion 0.8.2 |
| **Measured** | 2026-11 |
| **Last commit** | 2024-03-20 |
| **Platforms** | All Rust targets; no_std without the default std feature |
| **Install** | cargo add fnv |
| **Links** | [repository](https://github.com/servo/rust-fnv) · [documentation](https://docs.rs/fnv) · [benchmark](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md) |

## Verdict

The README claims FNV beats SipHash only on small keys and warns that it is slow on large ones; an independent 2026 measurement agrees on both counts. Hashing a u64 took 1.54 ns against 7.15 ns and a 1-byte string 0.62 against 6.19 ns, the lead is about 2x at 15 bytes and gone by 31 bytes, and at 1,023 bytes FNV is about 5.8x slower than SipHash.

**Why tier A:** Public benchmark code (aHash's compare/tests/compare.rs) with the CPU, the rustc nightly and target-cpu=native stated, run by the aHash author, who is independent of fnv. fnv's own README publishes no numbers.

## Use it when

- Keys are trusted, tiny values (integers, short identifiers of a few bytes) in code that already depends on fnv.
- You need a stable, unseeded, standard hash function: FNV-1a gives the same output on every platform and version, which the faster in-memory hashers do not promise.

## Skip it when

- Keys can be chosen by an outside party: the hash is unkeyed and the README says it provides no protection against collision attacks.
- Keys are strings of more than about 15 bytes, paths, URLs or byte buffers: FNV falls behind SipHash at 31 bytes and is about 5.8x slower at 1,023.
- You are choosing a fast hasher for new code: in the same run rustc-hash (0.32 ns on a u64) and foldhash's fast variant (0.41 ns) beat FNV on integers and at every string length above 1 byte.

## How it is fast

FNV-1a keeps one 64-bit state and, for each input byte, XORs the byte in and multiplies by a fixed prime. There is no key, no per-map state and no finalization, so hashing a short key is a handful of instructions that inline completely. The cost grows with every byte: a u64 is hashed as eight separate bytes, and long strings run at about 1.3 GB per second against SipHash's 7.8.

## What it costs

- DoS resistance: none. The hash is unkeyed, so colliding key sets can be computed in advance; the aHash comparison also lists it as failing SMHasher3.
- Cost grows linearly with key length at about one multiply per byte.
- Last release was 1.0.7 in May 2020; the algorithm is fixed, so this matters little.

## Problems with the evidence

- The numbers time hashing alone, repeating the same value, which is every hasher's best case; the comparison notes a hash-map lookup adds about 1 ns regardless of hasher, which narrows the u64 gap in a real map.
- The comparison says SipHash takes half the time it does there in a program that uses it only for u64 keys, so the u64 lead can be closer to 2x than 4.6x (derived from page data).
- The README's 'demonstrably faster' links to a hash-rs results page on cglab.ca that returned 404 when checked; no numbers from the fnv authors are available.
- The README says the Rust compiler itself uses FNV; rustc has since moved to FxHash (the rustc-hash crate), so that endorsement is out of date.
- The independent run is by the aHash author, a competing hasher, on a single CPU with target-cpu=native. Neither the foldhash nor the rapidhash suite cited elsewhere in this catalog includes fnv.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-05</summary>

> The FNV hash function is a custom `Hasher` implementation that is more efficient for smaller hash keys.
>
> — [github.com/servo/rust-fnv/blob/4e55052a343a4372c191141f29a17ab829cf…](https://github.com/servo/rust-fnv/blob/4e55052a343a4372c191141f29a17ab829cf1dbc/README.md)

> In cases like these, [FNV is demonstrably faster][graphs].
>
> — [github.com/servo/rust-fnv/blob/4e55052a343a4372c191141f29a17ab829cf…](https://github.com/servo/rust-fnv/blob/4e55052a343a4372c191141f29a17ab829cf1dbc/README.md)

> [graphs]: https://cglab.ca/~abeinges/blah/hash-rs/
>
> — [github.com/servo/rust-fnv/blob/4e55052a343a4372c191141f29a17ab829cf…](https://github.com/servo/rust-fnv/blob/4e55052a343a4372c191141f29a17ab829cf1dbc/README.md)

> Its disadvantages are that it performs badly on larger inputs, and provides no protection against collision attacks
>
> — [github.com/servo/rust-fnv/blob/4e55052a343a4372c191141f29a17ab829cf…](https://github.com/servo/rust-fnv/blob/4e55052a343a4372c191141f29a17ab829cf1dbc/README.md)

> The Rust compiler itself uses FNV
>
> — [github.com/servo/rust-fnv/blob/4e55052a343a4372c191141f29a17ab829cf…](https://github.com/servo/rust-fnv/blob/4e55052a343a4372c191141f29a17ab829cf1dbc/README.md)

> A speedy, non-cryptographic hashing algorithm used by `rustc`.
>
> — [github.com/rust-lang/rustc-hash/blob/0aa2672f62d869ec6f38ef11a955d2…](https://github.com/rust-lang/rustc-hash/blob/0aa2672f62d869ec6f38ef11a955d21977e28332/README.md)

> | Hasher | u64 | 15 byte string | 1023 byte string |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | SipHash-1-3 (std) | 7.15 | 8.67 | 137 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | fnv | 1.54 | 4.35 | 793 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | foldhash (fast) | 0.41 | **0.63** | **18.9** |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | rustc-hash (FxHash 2) | 0.32 | 0.78 | 30.4 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | Hasher | 1 | 3 | 7 | 15 | 31 | 63 | 127 | 255 | 511 | 1023 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | SipHash-1-3 (std) | 6.19 | 6.87 | 7.82 | 8.67 | 10.8 | 15.4 | 23.4 | 39.5 | 72.5 | 137 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | fnv | **0.62** | 1.13 | 2.08 | 4.35 | 11.3 | 29.3 | 77.8 | 179 | 386 | 793 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | SipHash-1-3 (std) | 7.46 | 7.56 | 7.71 | 7.80 | 7.80 | 7.80 | 7.78 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | fnv | 1.29 | 1.27 | 1.26 | 1.26 | 1.26 | 1.26 | 1.26 |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> On one core of an AMD Ryzen AI 9 465 (Zen 5, up to 5.1 GHz) under Linux, with rustc 1.102.0-nightly (2026-11-22) and `RUSTFLAGS="-C target-cpu=native"`.
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> rustc-hash 2.1.3, fxhash 0.2.1, fnv 1.0.7, xxhash-rust 0.8.21, siphasher 1.0.4 and seahash 4.1.0, with hashbrown 0.17.2 and Criterion 0.8.2.
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> Each time is for hashing the same value over and over, which is the best case
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> A hashmap lookup takes about 1 ns on top of this, independent of the hashing algorithm.
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> In a program which uses it for nothing but `u64` keys, it takes half the time it does here.
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

> | fnv | no | "provides no protection against collision attacks" | no |
>
> — [github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e…](https://github.com/tkaitchuck/aHash/blob/911675e4ad1b7b8630ffb92ccf249e422e48b1e0/compare/readme.md)

</details>

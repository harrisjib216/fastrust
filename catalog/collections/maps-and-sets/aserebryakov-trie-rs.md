# gtrie (generic trie)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Generic trie keyed by iterators of symbols that rejected absent keys 3.2x faster than std HashMap but found present keys 1.5x slower in its own 2018 benchmark.

| | |
|---|---|
| **Beats** | std::collections::HashMap<String, String> (SipHash, the pre-hashbrown implementation of 2018) |
| **Claimed result** | Four-digit keys built from four nested loops over 1..9: every key present, HashMap 150,127 ns vs Trie 231,343 ns; the same number of lookups of a key that differs in its first character, HashMap 93,246 ns vs Trie 28,743 ns. One-key map: match 24 vs 10 ns, mismatch 20 vs 5 ns. The trie is 1.5x slower on hits and 3.2x faster on misses in the large case (derived from page data). |
| **Workload** | contains_key over every key of a map filled from four nested `for _ in 1..9` loops of digits, or the same count of lookups of an absent key; plus a one-entry map |
| **Metric** | time per batch of lookups (ns/iter) |
| **Toolchain** | nightly cargo bench (version not stated) |
| **Measured** | 2018-07 |
| **Last commit** | 2018-07-09 |
| **Platforms** | Any Rust target |
| **Install** | cargo add gtrie |
| **Links** | [repository](https://github.com/aserebryakov/trie-rs) · [documentation](https://docs.rs/gtrie) · [benchmark](https://github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f58ccb60704/README.md) |

## Verdict

The README's own benchmark is mixed, as its text says: on a map of four-digit keys the trie answered absent-key lookups 3.2x faster than HashMap but present-key lookups 1.5x slower. The single-key cases are a few nanoseconds apart and the HashMap match case discards its result without black_box.

**Why tier C:** First-party libtest benchmarks with public code; no hardware or rustc version stated.

## Use it when

- Most lookups are for absent keys that diverge early, as in dictionary or prefix filters
- You need prefix-structured keys that are not strings

## Skip it when

- Most lookups hit: HashMap (now hashbrown) was faster even in 2018
- You want an actively maintained crate

## How it is fast

Nodes live in one Vec and each node keeps a sorted Vec of (symbol, child index) pairs searched with binary_search, so a miss on an early symbol ends the lookup without hashing the whole key; a hit has to walk one node per symbol.

## What it costs

- One node per symbol uses more memory than a hash table for long keys
- Keys are passed as iterators of symbols, not borrowed &str

## Problems with the evidence

- 2018 numbers against the old SipHash/Robin Hood HashMap; std has used hashbrown since Rust 1.36
- Synthetic keys of four ASCII digits; the README warns that results depend heavily on the data
- The hash_map_match benchmark calls h.get(&key) without black_box, so it may be partly optimized away

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Benchmark `std::HashMap<String, String>` vs `gtrie::Trie` shows that `Trie` is significantly faster in the case of key mismatch but significantly slower in the case of matching key.
>
> — [github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f…](https://github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f58ccb60704/README.md)

> test hash_map_massive_match                        ... bench:     150,127 ns/iter (+/- 12,986) test hash_map_massive_mismatch_on_0                ... bench:      93,246 ns/iter (+/- 5,108)
>
> — [github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f…](https://github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f58ccb60704/README.md)

> test hash_map_match                                ... bench:          24 ns/iter (+/- 3) test hash_map_mismatch                             ... bench:          20 ns/iter (+/- 0) test trie_massive_match                            ... bench:     231,343 ns/iter (+/- 4,940) test trie_massive_mismatch_on_0                    ... bench:      28,743 ns/iter (+/- 8,401)
>
> — [github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f…](https://github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f58ccb60704/README.md)

> test trie_match                                    ... bench:          10 ns/iter (+/- 1) test trie_mismatch                                 ... bench:           5 ns/iter (+/- 0)
>
> — [github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f…](https://github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f58ccb60704/README.md)

> Search performance is highly dependent on the data stored in `Trie` and may be as significantly faster than `std::HashMap` as significantly slower.
>
> — [github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f…](https://github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f58ccb60704/README.md)

> for i in 1..9 {
>
> — [github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f…](https://github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f58ccb60704/benches/basic_benchmark.rs)

> let mismatching = String::from("0999");
>
> — [github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f…](https://github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f58ccb60704/benches/basic_benchmark.rs)

> h.get(&key);
>
> — [github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f…](https://github.com/aserebryakov/trie-rs/blob/25a3d0776b6ff99442eee6260ee69f58ccb60704/benches/basic_benchmark.rs)

</details>

# qp-trie (QP-trie map for byte-string keys)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟡 stale

> Byte-keyed radix trie with prefix queries; its 2017 benchmark beat BTreeMap 2.2x to 2.7x but lost to FNV-hashed HashMap by 2.4x to 4.3x.

| | |
|---|---|
| **Beats** | std HashMap (SipHash) and BTreeMap as of mid-2017, with FnvHashMap and the qptrie crate alongside |
| **Claimed result** | ns per batch (499_979 lookups or 499_980 inserts of 4-byte keys): get: trie 40,898,914, std HashMap 49,653,426, BTreeMap 111,468,098, FnvHashMap 9,530,109, qptrie 46,195,582. insert: trie 50,966,392, HashMap 47,771,824, BTreeMap 112,124,846, FnvHashMap 21,281,107, qptrie 52,886,847. Trie vs HashMap: 1.21x faster get, 1.07x slower insert; FnvHashMap vs trie: 4.3x faster get, 2.4x faster insert (derived from page data). |
| **Workload** | Insert 499,980 keys, then look up 499,979, where each key is the 4 little-endian bytes of a u32 stepped through x = (x + 1234) mod 499,979; libtest #[bench] on nightly |
| **Metric** | time per batch of operations |
| **Toolchain** | Nightly Rust as of June 2017 (#![feature(test)]); version not stated |
| **Measured** | 2017-06 |
| **Last commit** | 2023-10-03 |
| **Platforms** | Any Rust target |
| **Install** | cargo add qp-trie |
| **Links** | [repository](https://github.com/sdleffler/qp-trie-rs) · [documentation](https://docs.rs/qp-trie) · [benchmark](https://github.com/sdleffler/qp-trie-rs/blob/98b199b1f427bcd049132c8f24f4b5b38303917c/README.md) |

## Verdict

The README says qp_trie::Trie 'consistently outperforms' std's BTreeMap and HashMap, but its own 2017 numbers only show that against BTreeMap (2.7x on get, 2.2x on insert) and on get against SipHash HashMap (1.21x); inserts were 7% slower than HashMap, and FnvHashMap was 4.3x faster on get and 2.4x faster on insert (derived from page data). The HashMap measured was std's pre-2019 Robin Hood table, replaced by hashbrown in Rust 1.36.

**Why tier B:** The 2017 table is first-party with no hardware, OS or rustc version; a 2026 criterion run by the author of the competing iradix crate re-measured qp-trie 0.8 against BTreeMap on insert and lookup, with public code but no hardware stated and only a reduced-sample run.

## Use it when

- You need prefix iteration or prefix removal over byte-string keys, which hash maps cannot do
- You are replacing a BTreeMap over byte keys and don't need ordered range queries on arbitrary bounds

## Skip it when

- You only need point lookups: a HashMap with a fast hasher won by 4.3x in the project's own table, and today's std HashMap is hashbrown
- Keys aren't byte strings (they must implement Borrow<[u8]>)

## How it is fast

A QP-trie branches on 4-bit nybbles and stores each node's children in a dense array indexed through a 16-bit popcount bitmap, so a lookup touches one small node per differing nybble and never hashes the key.

## What it costs

- Inserts were no faster than SipHash HashMap even in 2017
- Pointer-heavy nodes, versus a hash map's flat arrays

## Problems with the evidence

- Benchmarks are from June 2017; std's HashMap became hashbrown (SwissTable) in Rust 1.36 in 2019, so the HashMap and FNV rows describe a table that no longer ships
- The error bars are wide (for example 40.9 ms plus or minus 13.4 ms for trie get), so the 1.21x lead over HashMap on get is within noise
- One key shape (4-byte keys from a u32 sequence); long or shared-prefix keys were not measured
- A competing persistent radix trie's criterion smoke run (iradix 0.3.0 benches, 2026, sample size 10, hardware not stated, qp-trie 0.8) found qp-trie 4.7x to 5.0x faster than BTreeMap on hits at 10,000 keys (231 µs against 1.08 ms on random keys, 166 µs against 829 µs on path-like keys) but slower to build (1.72 ms against 1.53 ms and 1.74 ms against 1.35 ms), reversing the README's 2.2x insert lead (ratios derived from page data)

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-10</summary>

> Benchmarks are run against the `qptrie` crate, the Rust stdlib `BTreeMap`, and the stdlib `HashMap` with both default and FNV hashing. `qp_trie::Trie` consistently outperforms the `std::collections` `BTreeMap` and `HashMap`, as well as the `qptrie` crate's implementation.
>
> — [github.com/sdleffler/qp-trie-rs/blob/98b199b1f427bcd049132c8f24f4b5…](https://github.com/sdleffler/qp-trie-rs/blob/98b199b1f427bcd049132c8f24f4b5b38303917c/README.md)

> test bench_btreemap_get      ... bench: 111,468,098 ns/iter (+/- 10,103,247) test bench_btreemap_insert   ... bench: 112,124,846 ns/iter (+/- 14,296,195) test bench_exotrie_get       ... bench:  46,195,582 ns/iter (+/- 16,943,561) test bench_exotrie_insert    ... bench:  52,886,847 ns/iter (+/- 15,574,538) test bench_fnvhashmap_get    ... bench:   9,530,109 ns/iter (+/- 820,763) test bench_fnvhash…
>
> — [github.com/sdleffler/qp-trie-rs/blob/98b199b1f427bcd049132c8f24f4b5…](https://github.com/sdleffler/qp-trie-rs/blob/98b199b1f427bcd049132c8f24f4b5b38303917c/README.md)

> (QP-tries are as fast or a bit faster as Rust's `HashMap` with the default hasher)
>
> — [github.com/sdleffler/qp-trie-rs/blob/98b199b1f427bcd049132c8f24f4b5…](https://github.com/sdleffler/qp-trie-rs/blob/98b199b1f427bcd049132c8f24f4b5b38303917c/README.md)

>         for _ in 0..499_980 {             x = (x + a) % 499_979;             let key = [x as u8, (x >> 8) as u8, (x >> 16) as u8, (x >> 24) as u8];
>
> — [github.com/sdleffler/qp-trie-rs/blob/98b199b1f427bcd049132c8f24f4b5…](https://github.com/sdleffler/qp-trie-rs/blob/98b199b1f427bcd049132c8f24f4b5b38303917c/benches/qpcmp.rs)

> #![feature(test)]
>
> — [github.com/sdleffler/qp-trie-rs/blob/98b199b1f427bcd049132c8f24f4b5…](https://github.com/sdleffler/qp-trie-rs/blob/98b199b1f427bcd049132c8f24f4b5b38303917c/benches/qpcmp.rs)

> Median times from a **reduced-sample smoke run** (`--sample-size 10 --measurement-time 1`), so treat them as **indicative**
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> ### `insert` — build the map
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> | qp-trie | 122 µs | 1.72 ms | 137 µs | 1.74 ms |
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> | BTreeMap | **103 µs** | **1.53 ms** | **114 µs** | **1.35 ms** |
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> | qp-trie | **16 µs** | **231 µs** | **13 µs** | **166 µs** |
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> | BTreeMap | 67 µs | 1.08 ms | 76 µs | 829 µs |
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> qp-trie = "0.8"
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/Cargo.toml)

</details>

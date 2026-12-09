# ordnung (insertion-ordered map as a hash-keyed tree over a Vec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Insertion-ordered small map whose 2020 charts show faster construction than std HashMap at 5-80 entries, but lookups no faster than aHash or FxHash maps at 80.

| | |
|---|---|
| **Beats** | std HashMap with SipHash, aHash, FNV and FxHash (rustc_hash) |
| **Claimed result** | Charts only. Read from the charts (derived from page data): building an 80-entry map about 1,100 ns vs about 5,500 ns for SipHash HashMap and about 2,100 ns for FxHash (derived from page data); lookup at 80 entries about 8.7 ns vs about 19.7 ns SipHash, 7.9 ns aHash and 8.1 ns FxHash (derived from page data); at 5 entries about 4.8 ns vs 7.5 ns aHash (derived from page data) |
| **Workload** | Build a map from the first 5-80 keys of the twitter JSON benchmark (duplicates included) and look up 80 keys by &str |
| **Metric** | Time in ns (libtest bench, charted) |
| **Toolchain** | nightly (#![feature(test)]), -C target-cpu=native |
| **Measured** | 2020-04 |
| **Last commit** | 2020-04-29 |
| **Platforms** | Any Rust target |
| **Install** | cargo add ordnung |
| **Links** | [repository](https://github.com/maciejhirsz/ordnung) · [documentation](https://docs.rs/ordnung) · [benchmark](https://github.com/maciejhirsz/ordnung/blob/e1f1e3bda332dae33b76ca4be00dba46265e4cbe/README.md) |

## Verdict

The charts show Ordnung building small maps of 5-80 entries faster than every HashMap variant and finding keys faster than SipHash HashMap. At 80 entries lookups are on par with or behind aHash and FxHash HashMaps. The numbers are only bar charts, from version 0.0.1 in April 2020, and the crate never had another release. The fair comparison for an insertion-ordered map is indexmap, which is not benchmarked. Ordnung hashes with a fixed-key AHasher and does not rebalance its tree, so it gives up the HashDoS resistance that SipHash pays for.

**Why tier D:** Chart images only; the libtest benchmark code is in the repository but no hardware, toolchain or numeric output is published.

## Use it when

- Small maps (under ~100 entries) built once and iterated in insertion order, e.g. JSON objects

## Skip it when

- Keys can be attacker-chosen: fixed-key hashing and an unbalanced tree degrade
- You want a maintained ordered map (indexmap)
- Large maps, where its O(log n) lookups fall behind hash tables

## How it is fast

Stores entries contiguously in a Vec in insertion order and links them into a binary tree keyed by a fast hash, so there are no buckets to allocate or rehash while growing and iteration is a plain Vec walk.

## What it costs

- Removal leaves sentinels rather than compacting
- No HashDoS resistance

## Problems with the evidence

- Chart-only results, no hardware stated
- Not compared with indexmap, the usual insertion-ordered map
- Benchmarks need nightly and target-cpu=native

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> + All charts show time in ns, **smaller is better**. + All blue bars are std `HashMap` (SwissTable) with different hashing algorithms.
>
> — [github.com/maciejhirsz/ordnung/blob/e1f1e3bda332dae33b76ca4be00dba4…](https://github.com/maciejhirsz/ordnung/blob/e1f1e3bda332dae33b76ca4be00dba46265e4cbe/README.md)

> With preallocated memory, **Ordnung** is still faster for a small number of entries.
>
> — [github.com/maciejhirsz/ordnung/blob/e1f1e3bda332dae33b76ca4be00dba4…](https://github.com/maciejhirsz/ordnung/blob/e1f1e3bda332dae33b76ca4be00dba46265e4cbe/README.md)

> As the size of the map doubles, **Ordnung** incurs a roughly constant jump in cost due to its `~O(log n)` nature, however it still remains competitive with fast `HashMap`s.
>
> — [github.com/maciejhirsz/ordnung/blob/e1f1e3bda332dae33b76ca4be00dba4…](https://github.com/maciejhirsz/ordnung/blob/e1f1e3bda332dae33b76ca4be00dba46265e4cbe/README.md)

> pub struct Map<K, V, H = AHasher> {
>
> — [github.com/maciejhirsz/ordnung/blob/e1f1e3bda332dae33b76ca4be00dba4…](https://github.com/maciejhirsz/ordnung/blob/e1f1e3bda332dae33b76ca4be00dba46265e4cbe/src/lib.rs)

> #![feature(test)]
>
> — [github.com/maciejhirsz/ordnung/blob/e1f1e3bda332dae33b76ca4be00dba4…](https://github.com/maciejhirsz/ordnung/blob/e1f1e3bda332dae33b76ca4be00dba46265e4cbe/benches/benches.rs)

</details>

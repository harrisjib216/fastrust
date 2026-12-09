# brie-tree (SIMD B+ tree with integer keys, against BTreeMap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Integer-keyed B+ tree with SIMD node search, charted at 2-4x faster lookups and inserts than std's BTreeMap.

| | |
|---|---|
| **Beats** | std::collections::BTreeMap with the same u32 keys |
| **Claimed result** | Lookups and insertions are 2-4x faster than `BTreeMap` (Ryzen 9 3950X, chart only) |
| **Workload** | Lookup and insert of u32 keys in sequential and pseudo-random order, tree sizes 1 to 2^19 |
| **Metric** | time per operation (divan), chart only |
| **Hardware** | AMD Ryzen 9 3950X |
| **Last commit** | 2026-11-14 |
| **Platforms** | Any Rust target; SIMD node search for x86 SSE2 to AVX-512, AArch64 NEON/SVE and RISC-V RVV, chosen at compile time (unrolled binary search otherwise) |
| **Install** | cargo add brie-tree |
| **Links** | [repository](https://github.com/Amanieu/brie-tree) · [documentation](https://docs.rs/brie-tree) · [benchmark](https://github.com/Amanieu/brie-tree/blob/9f79eaea94f3c089ba272125a38013c30bc06239/README.md) |

## Verdict

By Amanieu d'Antras (hashbrown, parking_lot). The README claims lookups and insertions are 2-4x faster than BTreeMap and shows lookup and insert charts from a Ryzen 9 3950X; the divan benchmark comparing BTree and BTreeMap on sequential and pseudo-random u32 keys from 1 to 2^19 elements is in the repository, but the numbers exist only as chart images.

**Why tier D:** First-party; a public divan harness (benches/btree.rs) and the CPU are given, but the results are published only as SVG charts with no numbers in text, and no rustc version or target features are stated.

## Use it when

- Ordered maps keyed by integers (or types mapped to integers) where lookup/insert time matters
- You can build with -C target-feature for SSE4.2/AVX2/AVX-512

## Skip it when

- Keys are not integers
- You need replace-on-insert semantics: BTree is a multi-map

## How it is fast

Restricting keys to integers lets each node be searched with a SIMD compare over a fixed-width key array, and the B+ tree layout keeps values out of the search path; wider target features (AVX2, AVX-512) widen the search.

## What it costs

- Integer keys only; duplicate keys allowed; API differs from BTreeMap

## Problems with the evidence

- Numbers only in charts
- Gains depend on enabling target features beyond the x86-64 baseline

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> - Lookups and insertions are 2-4x faster than `BTreeMap`.
>
> — [github.com/Amanieu/brie-tree/blob/9f79eaea94f3c089ba272125a38013c30…](https://github.com/Amanieu/brie-tree/blob/9f79eaea94f3c089ba272125a38013c30bc06239/README.md)

> These benchmarks compare the standard library's `BTreeMap` with this crate's `BTree`. The benchmarks were run on a Ryzen 9 3950X system.
>
> — [github.com/Amanieu/brie-tree/blob/9f79eaea94f3c089ba272125a38013c30…](https://github.com/Amanieu/brie-tree/blob/9f79eaea94f3c089ba272125a38013c30bc06239/README.md)

> Restricting keys to integer types is what allows this crate to be so much faster
>
> — [github.com/Amanieu/brie-tree/blob/9f79eaea94f3c089ba272125a38013c30…](https://github.com/Amanieu/brie-tree/blob/9f79eaea94f3c089ba272125a38013c30bc06239/README.md)

> use std::{collections::BTreeMap, hint::black_box, ops::Bound};
>
> — [github.com/Amanieu/brie-tree/blob/9f79eaea94f3c089ba272125a38013c30…](https://github.com/Amanieu/brie-tree/blob/9f79eaea94f3c089ba272125a38013c30bc06239/benches/btree.rs)

</details>

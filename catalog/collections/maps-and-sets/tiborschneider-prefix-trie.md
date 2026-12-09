# prefix-trie (IP prefix map and set)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> TreeBitMap-style IP prefix map with set operations; 1.14x to 1.36x faster longest-prefix match than ip_network_table's TreeBitMap, slower than HashMap on IPv6 updates.

| | |
|---|---|
| **Beats** | ip_network_table-deps-treebitmap 0.5.0 (TreeBitMap) for prefix tables; std HashMap and BTreeMap for exact-match lookups |
| **Claimed result** | Throughput on 1,042,024 IPv4 and 246,174 IPv6 prefixes from a RIPE RIS snapshot. Longest-prefix match, PrefixMap vs TreeBitMap: IPv4 22.9 vs 16.8 Mops/s (1.36x), IPv6 104.7 vs 91.9 Mops/s (1.14x). Exact lookup of random prefixes: IPv4 12.1 Mops/s vs 7.9 (TreeBitMap) and 6.5 (HashMap); IPv6 10.0 vs 6.4 and 9.4. Lookups replayed from RIS updates: IPv4 27.6 vs 13.3 and 15.1; IPv6 15.5 vs 8.1 and 22.0. Insert and remove, random: IPv4 6.8 vs 6.6 and 6.3; IPv6 4.8 vs 4.8 and 9.5; RIS update stream: IPv4 13.4 vs 12.5 and 14.8, IPv6 8.2 vs 7.5 and 22.4. Iteration: IPv4 68.1 Melem/s vs 15.4 (TreeBitMap) and 430.0 (HashMap). |
| **Workload** | Exact lookups, longest-prefix matches for random host addresses, insert/remove streams, table builds, clones and iteration over a full Internet routing table (RIPE RIS peer snapshot and its update stream). |
| **Metric** | throughput |
| **Hardware** | AMD EPYC server (model not stated) |
| **Toolchain** | criterion 0.8 benchmarks in benches/benchmark.rs; rustc version not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-04 |
| **Platforms** | Any Rust target; prefixes from ipnet, ipnetwork, cidr or (integer, length) tuples |
| **Install** | cargo add prefix-trie |
| **Links** | [repository](https://github.com/tiborschneider/prefix-trie) · [documentation](https://docs.rs/prefix-trie) · [benchmark](https://github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a7d87bc0b15b56b9d/Readme.md) |

## Verdict

On a full RIPE RIS routing table, PrefixMap beat or tied TreeBitMap in every published row: longest-prefix match 22.9 vs 16.8 Mops/s on IPv4 and 104.7 vs 91.9 on IPv6, and exact lookups 1.5x to 2.1x faster (derived from page data). Against std HashMap, which can't do longest-prefix match, it won IPv4 lookups but lost IPv6 updates, most inserts and removes, and iteration by up to 13x.

**Why tier C:** First-party. The criterion benchmark is in the repository and the RIS data source is named, but the machine is only "an AMD EPYC server" and the rustc version is not given.

## Use it when

- Routing-table style longest-prefix match on IPv4 or IPv6, where it beat the TreeBitMap crate by 14% to 36%
- Exact lookups of IPv4 prefixes, where it ran 1.8x to 1.9x faster than std HashMap
- You need prefix set operations (union, intersection, covering difference) without building temporary tables

## Skip it when

- You only need exact-match on IPv6 prefixes with frequent updates: HashMap was 1.4x to 2.7x faster
- Iteration speed matters: walking the table ran 6x to 13x slower than HashMap, though in sorted order
- You must keep host bits: returned prefixes are rebuilt from the trie and canonicalised

## How it is fast

Each node covers five levels of the binary trie and holds two bitmaps, one for the values and one for the children present, so a lookup takes at most 7 node steps for IPv4 and 26 for IPv6. Nodes and values live in linear arrays, and a popcount of the bitmap gives the slot, which avoids a pointer per branch and keeps a step's work inside one cache-friendly node.

## What it costs

- Version 0.9 changed the API: prefixes are returned by value and mutable views cannot change the tree structure
- Inserts and removes on IPv6 run at about half the speed of HashMap

## Problems with the evidence

- Machine is only "an AMD EPYC server"; no rustc version or build flags
- The comparison crate, ip_network_table-deps-treebitmap 0.5.0, is a vendored copy of an older treebitmap; other LPM structures (Poptrie, DIR-24-8, the rotonda-store crate) were not measured
- The TreeBitMap clone rows are rebuilds by iteration, because that crate has no Clone

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> algorithm. Besides better performance than the `TreeBitMap`, `prefix-trie` includes a `PrefixSet` 
>
> — [github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a…](https://github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a7d87bc0b15b56b9d/Readme.md)

> All benchmarks use IPv4 prefixes from a RIPE RIS peer snapshot (1,042,024 IPv4 prefixes or  246,174 IPv6 prefixes). See `benches/benchmark.rs` and `benches/memory.rs` for details. The  benchmark results below were obtained on an AMD EPYC server.
>
> — [github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a…](https://github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a7d87bc0b15b56b9d/Readme.md)

> | --> IPv4        |   1.00x (6.5 Mops/s)    | **1.86x (12.1 Mops/s)** |   1.22x (7.9 Mops/s)  |   0.48x (3.1 Mops/s) | | --> IPv6        |   1.00x (9.4 Mops/s)    | **1.06x (10.0 Mops/s)** |   0.67x (6.4 Mops/s)  |   0.51x (4.8 Mops/s) |
>
> — [github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a…](https://github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a7d87bc0b15b56b9d/Readme.md)

> | --> IPv4        |   1.00x (15.1 Mops/s)   | **1.82x (27.6 Mops/s)** |   0.88x (13.3 Mops/s) |   0.52x (7.9 Mops/s) | | --> IPv6        | **1.00x (22.0 Mops/s)** |   0.70x (15.5 Mops/s)   |   0.37x (8.1 Mops/s)  |   0.42x (9.3 Mops/s) |
>
> — [github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a…](https://github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a7d87bc0b15b56b9d/Readme.md)

> | --> IPv4        |   1.00x (6.3 Mops/s)    | **1.07x (6.8 Mops/s)** |   1.04x (6.6 Mops/s)  |   0.44x (2.8 Mops/s) | | --> IPv6        | **1.00x (9.5 Mops/s)**  |   0.51x (4.8 Mops/s)   |   0.51x (4.8 Mops/s)  |   0.46x (4.4 Mops/s) |
>
> — [github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a…](https://github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a7d87bc0b15b56b9d/Readme.md)

> | --> IPv4        | **1.00x (14.8 Mops/s)** |   0.91x (13.4 Mops/s)  |   0.85x (12.5 Mops/s) |   0.51x (7.5 Mops/s) | | --> IPv6        | **1.00x (22.4 Mops/s)** |   0.37x (8.2 Mops/s)   |   0.33x (7.5 Mops/s)  |   0.40x (9.0 Mops/s) |
>
> — [github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a…](https://github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a7d87bc0b15b56b9d/Readme.md)

> | IPv4      | **1.36x (22.9 Mops/s)**  |   1.00x (16.8 Mops/s) | | IPv6      | **1.14x (104.7 Mops/s)** |   1.00x (91.9 Mops/s) |
>
> — [github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a…](https://github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a7d87bc0b15b56b9d/Readme.md)

> | IPv4      | **1.00x (430.0 Melem/s)** |   0.16x (68.1 Melem/s) † |   0.04x (15.4 Melem/s) |   0.12x (53.7 Melem/s) ‡  | | IPv6      | **1.00x (418.7 Melem/s)** |   0.08x (32.1 Melem/s) † |   0.02x (7.5 Melem/s)  |   0.44x (182.6 Melem/s) ‡ |
>
> — [github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a…](https://github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a7d87bc0b15b56b9d/Readme.md)

> `TreeBitMap` does not implement `Clone`; it is copied by iterating the source table and rebuilding the copy.
>
> — [github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a…](https://github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a7d87bc0b15b56b9d/Readme.md)

> For IPv4, `h <= 7`; for IPv6, `h <= 26`.
>
> — [github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a…](https://github.com/tiborschneider/prefix-trie/blob/1f70b4d9467e45e0fb34287a7d87bc0b15b56b9d/Readme.md)

</details>

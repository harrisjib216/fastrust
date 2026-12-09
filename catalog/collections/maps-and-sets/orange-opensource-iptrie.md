# iptrie (IP prefix Patricia trie and LC-trie)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> IPv4/IPv6 prefix tries whose read-only LC-trie beats the tree-bitmap IpLookupTable on real BGP tables, but not on random prefixes or memory.

| | |
|---|---|
| **Beats** | ip_network_table-deps-treebitmap (IpLookupTable, a tree-bitmap longest-prefix-match table) |
| **Claimed result** | Lookup, BGP table: LC-Trie 47 ns vs IpLookupTable 61 ns (IPv4), 24 ns vs 50 ns (IPv6); random prefixes: IpLookupTable 50 ns vs LC-Trie 80 ns (IPv4), 165 ns vs 320 ns (IPv6); build from BGP prefixes: Patricia 12 ms vs 24 ms (IPv4), 8 ms vs 95 ms (IPv6); memory, BGP table: 19.4 M (LC-Trie) and 28.8 M (Patricia) vs 5.7 M (IPv4) |
| **Workload** | Longest-prefix-match lookups of random addresses against one million random prefixes or a full BGP table (over 1M IPv4 and 175k IPv6 prefixes); building tables from 100k prefixes; memory of the BGP tables |
| **Metric** | lookup time (ns), build time (ms), memory |
| **Measured** | 2023-08 |
| **Last commit** | 2026-09-07 |
| **Platforms** | Any Rust target |
| **Install** | cargo add iptrie |
| **Links** | [repository](https://github.com/Orange-OpenSource/iptrie) · [documentation](https://docs.rs/iptrie) · [benchmark](https://github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d29814cc036ec8655e/README.md) |

## Verdict

The README is candid: on random prefixes the tree bitmap wins lookups (50 ns vs 80 ns for iptrie's LC-trie on IPv4, 165 ns vs 320 ns on IPv6) and uses several times less memory; iptrie's LC-trie only wins lookups on a real BGP table (47 ns vs 61 ns IPv4, 24 ns vs 50 ns IPv6) and builds faster everywhere.

**Why tier C:** First-party; the random-prefix benches are in the repository, but the BGP table is not, and no hardware or toolchain is stated.

## Use it when

- Read-mostly longest-prefix-match tables built from real routing data
- You rebuild tables often and care about construction time

## Skip it when

- Memory is tight: the tree bitmap used 5.7 M vs 19.4 M for the LC-trie on IPv4 BGP
- Prefixes are random or synthetic, where the tree bitmap looks up faster
- You need to modify the compressed table in place: the LC-trie is read-only

## How it is fast

A Patricia trie is built and then compressed into a level-compressed trie (LC-trie), which replaces runs of single-child nodes with wide array nodes so a lookup touches fewer levels; real BGP tables compress well.

## What it costs

- Three to four times the memory of the tree bitmap on the same BGP table

## Problems with the evidence

- Numbers date from August 2023 and have not been refreshed
- No hardware, compiler or memory unit stated
- The BGP dataset is not in the repository, so the rows where iptrie wins cannot be reproduced from it

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> We made comparison with the crate [ip_network_table-deps-treebitmap](https://crates.io/crates/ip_network_table-deps-treebitmap) identified by `IpLookupTable` in the next sections.
>
> — [github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d298…](https://github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d29814cc036ec8655e/README.md)

> | IpLookupTable                |    50 ns    |   165 ns    |
>
> — [github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d298…](https://github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d29814cc036ec8655e/README.md)

> | LC-Trie _(this crate)_       |    80 ns    |   320 ns    |
>
> — [github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d298…](https://github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d29814cc036ec8655e/README.md)

> The lookup table based on tree bitmap is the best choice.
>
> — [github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d298…](https://github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d29814cc036ec8655e/README.md)

> | IpLookupTable                |    61 ns    |    50 ns    |
>
> — [github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d298…](https://github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d29814cc036ec8655e/README.md)

> | LC-Trie _(this crate)_       |    47 ns    |    24 ns    |
>
> — [github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d298…](https://github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d29814cc036ec8655e/README.md)

> | IpLookupTable                |    21 ms    |    58 ms    |  24 ms   |  95 ms   |
>
> — [github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d298…](https://github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d29814cc036ec8655e/README.md)

> | Patricia trie _(this crate)_ |    13 ms    |    16 ms    |  12 ms   |   8 ms   |
>
> — [github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d298…](https://github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d29814cc036ec8655e/README.md)

> | IpLookupTable                |  5.7 M   |  2.2 M   |
>
> — [github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d298…](https://github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d29814cc036ec8655e/README.md)

> | Patricia trie _(this crate)_ |  28.8 M  |  9.1 M   |
>
> — [github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d298…](https://github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d29814cc036ec8655e/README.md)

> | LC-Trie _(this crate)_       |  19.4 M  |  7.6 M   |
>
> — [github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d298…](https://github.com/Orange-OpenSource/iptrie/blob/e774f613693b0f111ce974d29814cc036ec8655e/README.md)

</details>

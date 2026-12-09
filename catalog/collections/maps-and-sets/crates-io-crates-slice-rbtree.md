# slice-rbtree (red-black tree packed in a byte slice)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> no_std red-black tree stored directly in a byte slice that opens in 13 ns instead of deserializing a BTreeMap, at the cost of 1.7x to 2.3x slower lookups and inserts.

| | |
|---|---|
| **Beats** | std BTreeMap deserialized from bytes with borsh |
| **Claimed result** | BTreeMap vs RBTree: deserialize 10 elements 472 ns vs 13 ns; deserialize 1280 elements 109'000 ns vs 13 ns; access one element (10 / 1280 elements) 10 ns vs 23 ns and 19 ns vs 33 ns; insert one element 78 ns vs 147 ns and 106 ns vs 239 ns; README: "2-3 times slower than BTreeMap in access/insert operations, but can be opened very fast" |
| **Workload** | Maps of 10 and 1280 entries whose values are a struct of [u8; 10], f64, u64 and u32: getting a usable map from a byte slice, looking up one key, inserting one key |
| **Metric** | time (ns) |
| **Measured** | 2022-11 |
| **Platforms** | Any Rust target; no_std (built for Solana account data) |
| **Install** | cargo add slice-rbtree |
| **Links** | [documentation](https://docs.rs/slice-rbtree) · [benchmark](https://static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html) |

## Verdict

"Opening" a tree in place takes 13 ns regardless of size, against 472 ns to 109,000 ns to borsh-deserialize a BTreeMap, which is the point of the crate; but every operation after that is slower, by 1.7x to 2.3x on lookups and 1.9x to 2.3x on inserts. The repository is no longer reachable and the crate has had no release since November 2022.

**Why tier C:** First-party numbers in the crates.io README with no hardware, toolchain or date, and the benchmark code is no longer available because the repository is gone.

## Use it when

- A large map lives in raw account or mmap memory and each transaction touches only a few keys (the Solana account case it was built for)

## Skip it when

- You read or write many entries per load, where BTreeMap is 2-3x faster per operation
- You need a maintained crate with a source repository

## How it is fast

Nodes have a fixed size known at compile time and live in place in the byte buffer, so "loading" the map is a header check rather than a borsh pass over every entry; each access then borsh-decodes only the nodes it touches.

## What it costs

- Fixed-size keys and values declared up front, and a fixed capacity set by the slice size
- Per-access borsh decoding makes lookups and inserts slower than BTreeMap

## Problems with the evidence

- The source repository (github.com/solcery/slice-rbtree) is no longer reachable, so the benchmark cannot be rerun
- No hardware, toolchain or date stated; numbers from the 0.1.0 README of November 2022
- The deserialization win grows with map size only because BTreeMap must decode every entry; it is a different access pattern, not a faster map

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> <td>Deserialize 10 elements</td> <td><strong>472 ns</strong></td> <td>13 ns</td>
>
> — [static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html](https://static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html)

> <td>Deserialize 1280 elements</td> <td><strong>109'000 ns</strong></td> <td>13 ns</td>
>
> — [static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html](https://static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html)

> <td>Access one element in the tree of 10 elements</td> <td>10 ns</td> <td>23 ns</td>
>
> — [static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html](https://static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html)

> <td>Access one element in the tree of 1280 elements</td> <td>19 ns</td> <td>33 ns</td>
>
> — [static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html](https://static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html)

> <td>Insert one element in the tree of 10 elements</td> <td>78 ns</td> <td>147 ns</td>
>
> — [static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html](https://static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html)

> <td>Insert one element in the tree of 1280 elements</td> <td>106 ns</td> <td>239 ns</td>
>
> — [static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html](https://static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html)

> is 2-3 times slower than <a href="https://doc.rust-lang.org/stable/std/collections/btree_map/struct.BTreeMap.html" rel="nofollow noopener noreferrer">BTreeMap</a> in access/insert operations, but can be opened very fast.
>
> — [static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html](https://static.crates.io/readmes/slice-rbtree/slice-rbtree-0.1.0.html)

</details>

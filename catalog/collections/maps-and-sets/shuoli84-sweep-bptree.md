# sweep-bptree (in-memory B+ tree with a last-leaf cache)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> B+ tree map with 64-entry leaves; iterates ~4x faster than BTreeMap and does in-order lookups 4x faster, but random gets and removes run 1.44-1.46x slower.

| | |
|---|---|
| **Beats** | std::collections::BTreeMap (Rust of April 2023; version not stated) |
| **Claimed result** | Point keys, 100,000 entries, BTreeMap vs sweep-bptree: iter 216.5 µs vs 54.8 µs (speed factor 3.95); ordered_get 4.7 ms vs 1126.8 µs (4.17); drop 1799.9 µs vs 295.2 µs (6.10); in-order insert 8.8 ms vs 4.7 ms, or 916.1 µs with bulk load. Slower: random_get 9.3 ms vs 13.4 ms (0.69), random_remove 12.8 ms vs 18.7 ms (0.68), ordered_remove 4.5 ms vs 9.6 ms (0.47). String keys: iter 235.7 µs vs 55.1 µs (4.28), random_get 23.0 ms vs 26.0 ms (0.88). |
| **Workload** | Criterion benchmarks on maps of 1,000, 10,000 and 100,000 entries with a Point { x: f64, y: f64 } key (cheap to compare and copy) or a String key: clone, drop, into_iter, iter, gets and removes of every key in key order or in random order, and inserts in order or at random, with and without bulk loading. |
| **Metric** | time (Criterion) |
| **Hardware** | Apple M1 MacBook Pro |
| **Toolchain** | cargo bench (Criterion 0.4); rustc not stated |
| **Measured** | 2023-04-21 |
| **Last commit** | 2024-11-04 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add sweep-bptree |
| **Links** | [repository](https://github.com/shuoli84/sweep-bptree) · [documentation](https://docs.rs/sweep-bptree) · [benchmark](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md) |

## Verdict

The crate description promises a B+ tree that is faster for ordered access, and the author's tables back that: at 100,000 Point keys, iteration ran 3.95x faster than BTreeMap and in-order lookups 4.17x. But random lookups were 1.44x slower, random removals 1.46x slower and in-order removals 2.1x slower. The README now claims only performance comparable to BTreeMap.

**Why tier C:** First-party Criterion runs with public benchmark code and the machine (M1 MacBook Pro) named, but no rustc version or flags, and no independent run.

## Use it when

- Workloads dominated by full iteration, in-order lookups, or building a map from sorted data (bulk_load)
- You need an augmented tree: order statistics (rank and select) or per-group counts, which std's BTreeMap lacks

## Skip it when

- Random point lookups or removals dominate: BTreeMap was 1.44x faster on random gets of Point keys
- Removal-heavy workloads: in-order removes were 2.1x slower
- You need a maintained crate or BTreeMap's full API: the README lists feature parity as unfinished, and the last release is from April 2023

## How it is fast

Values live only in leaf nodes of up to 64 entries, so iterating walks a few large arrays without climbing back into inner nodes, and dropping or cloning the tree touches fewer, denser allocations than std's B-tree, whose nodes hold at most 11 entries. The tree also remembers the last leaf it visited and checks it before searching from the root: when lookups or inserts arrive in key order they usually land in that leaf. Random lookups get no help from that cache and must search the wider nodes, so they run slower than in BTreeMap.

## What it costs

- Uses unsafe code for node memory initialization and moves; tested by fuzzing
- Incomplete API compared with BTreeMap
- The last-leaf cache makes reads update internal state, so performance depends on access order

## Problems with the evidence

- First-party numbers from April 2023 on an M1 laptop with no rustc version; no independent run was found
- The benchmark drives the low-level BPlusTree with a Vec-backed node store, not the BPlusTreeMap wrapper most users would pick
- The prose summary disagrees slightly with the table it summarizes (1.2ms vs 4.7ms for ordered_get against a table entry of 1126.8 µs), and the String-key gaps are much smaller than the Point-key ones (ordered_get only 1.16x)
- The crate's README now claims performance only comparable to BTreeMap, while the crate description still says faster for ordered access

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> Data collected on macbook pro m1. The Key type is `Point { x: f64, y: f64}`
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md)

> | name | size | btree | bptree | speed factor |
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md)

> | iter | 100000 | 216.5±0.80µs | 54.8±0.13µs | 3.95 |
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md)

> | ordered_get | 100000 | 4.7±0.01ms | 1126.8±4.21µs | 4.17 |
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md)

> | drop | 100000 | 1799.9±23.56µs | 295.2±11.19µs | 6.10 |
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md)

> | ordered_insert | 100000 | bptree | 4.7±0.02ms | | | bptree_bulk | 916.1±20.79µs | | | btree | 8.8±0.04ms
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md)

> | random_get | 100000 | 9.3±0.01ms | 13.4±0.02ms | 0.69 |
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md)

> | random_remove | 100000 | 12.8±0.90ms | 18.7±0.04ms | 0.68 |
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md)

> | ordered_remove | 100000 | 4.5±0.47ms | 9.6±0.20ms | 0.47 |
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md)

> | iter | 100000 | 235.7±6.59µs | 55.1±0.40µs | 4.28 |
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md)

> | random_get | 100000 | 23.0±0.68ms | 26.0±0.32ms | 0.88 |
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md)

> bptree ordered_get is way faster than random_get, also way faster(1.2ms vs 4.7ms) than btree's ordered_get.
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/benchmark.md)

> Performance, comparable to std::collections::BTreeMap.
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/README.md)

> description = "In memory locality aware b+ tree, faster for ordered access"
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/Cargo.toml)

> pub(crate) const LEAF_N: usize = INNER_N;
>
> — [github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0ce…](https://github.com/shuoli84/sweep-bptree/blob/94beb4a6ffd2e2af5b607c30da0cea2994edb0ca/src/tree/consts.rs)

</details>

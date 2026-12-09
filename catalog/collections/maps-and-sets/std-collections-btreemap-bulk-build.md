# std BTreeMap and BTreeSet from_iter by sort and bulk build (Rust 1.57)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Ships with Rust · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Since Rust 1.57, collecting into a BTreeMap or BTreeSet sorts the items and builds the tree in bulk: 3.3x faster for 10,000 sorted keys, 1.3x for random.

| | |
|---|---|
| **Beats** | BTreeMap::from_iter and BTreeSet::from_iter before Rust 1.57, which created an empty map and inserted the items one at a time through extend |
| **Claimed result** | collect() of (u32, u32) pairs, larger case (from_iter_seq_10_000 and from_iter_rand_10_000): sequential keys 258,292 ns vs 861,033 ns, random keys 775,958 ns vs 1,033,446 ns; 100 pairs: sequential 2,969 ns vs 5,689 ns, random 3,033 ns vs 3,694 ns. |
| **Workload** | liballoc's btree::map::from_iter benches: vec.iter().copied().collect::<BTreeMap<_, _>>() on 100 or 10,000 pairs, either (i, i) in order or random u32 keys modulo n (so some keys repeat). |
| **Metric** | time per collect |
| **Hardware** | not stated |
| **Toolchain** | ./x.py bench library/alloc with and without PR #88448 (2021) |
| **Measured** | 2021-09 |
| **Platforms** | All targets |
| **Install** | built into std since 1.57 |
| **Links** | [documentation](https://doc.rust-lang.org/std/collections/struct.BTreeMap.html#impl-FromIterator%3C(K,+V)%3E-for-BTreeMap%3CK,+V%3E) · [benchmark](https://github.com/rust-lang/rust/pull/88448) |

## Verdict

In std's own BTreeMap benchmarks, building a map from 10,000 already-sorted pairs got 3.3x faster (861,033 to 258,292 ns) and from 10,000 random pairs 1.3x faster (1,033,446 to 775,958 ns); 100-element builds improved 1.2-1.9x (derived from page data). collect() into a BTreeMap or BTreeSet now buffers into a Vec, sorts it, and builds the tree left to right, which is the default for every such collect.

**Why tier C:** The change's author running std's in-tree btree benchmarks before and after; the machine and toolchain are not stated and the run-to-run spread is wide (up to +/- 23% on the 100-element cases).

## Use it when

- Building a BTreeMap or BTreeSet from a batch of items: collect() or from_iter now does the sort-and-bulk-build for you
- Data that is already sorted or nearly sorted, where the sort is cheap and the gain is largest

## Skip it when

- Adding a batch to a map that already has entries: extend still inserts one at a time (append between two maps has its own merge path)

## How it is fast

Instead of searching from the root and possibly splitting nodes for every insert, from_iter collects the items into a Vec, stable-sorts it by key, drops duplicate keys (keeping the last value), and appends the pairs left to right along the tree's right edge, filling each leaf before starting the next and fixing up the right border at the end. Each item costs a sort comparison plus an append, with no per-item search from the root.

## What it costs

- Temporary Vec allocation of the whole input during collect

## Problems with the evidence

- One run per benchmark on an unstated machine; the error bars on the 100-element cases are wide
- The collect buffers every item in a temporary Vec first, so peak memory during construction is higher than with one-at-a-time inserts

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Bulk building is a common technique to increase the performance of building a fresh btree map. Instead of inserting items one-by-one, we sort all the items beforehand then create the BtreeMap in bulk.
>
> — [github.com/rust-lang/rust/pull/88448](https://github.com/rust-lang/rust/pull/88448)

> test btree::map::from_iter_rand_100                      ... bench:       3,694 ns/iter (+/- 840)
>
> — [github.com/rust-lang/rust/pull/88448](https://github.com/rust-lang/rust/pull/88448)

> test btree::map::from_iter_rand_10_000                   ... bench:   1,033,446 ns/iter (+/- 192,950)
>
> — [github.com/rust-lang/rust/pull/88448](https://github.com/rust-lang/rust/pull/88448)

> test btree::map::from_iter_seq_100                       ... bench:       5,689 ns/iter (+/- 1,259)
>
> — [github.com/rust-lang/rust/pull/88448](https://github.com/rust-lang/rust/pull/88448)

> test btree::map::from_iter_seq_10_000                    ... bench:     861,033 ns/iter (+/- 118,815)
>
> — [github.com/rust-lang/rust/pull/88448](https://github.com/rust-lang/rust/pull/88448)

> test btree::map::from_iter_rand_100                      ... bench:       3,033 ns/iter (+/- 707)
>
> — [github.com/rust-lang/rust/pull/88448](https://github.com/rust-lang/rust/pull/88448)

> test btree::map::from_iter_rand_10_000                   ... bench:     775,958 ns/iter (+/- 105,152)
>
> — [github.com/rust-lang/rust/pull/88448](https://github.com/rust-lang/rust/pull/88448)

> test btree::map::from_iter_seq_100                       ... bench:       2,969 ns/iter (+/- 336)
>
> — [github.com/rust-lang/rust/pull/88448](https://github.com/rust-lang/rust/pull/88448)

> test btree::map::from_iter_seq_10_000                    ... bench:     258,292 ns/iter (+/- 29,364)
>
> — [github.com/rust-lang/rust/pull/88448](https://github.com/rust-lang/rust/pull/88448)

> let mut map = BTreeMap::new();         map.extend(iter);         map
>
> — [github.com/rust-lang/rust/blob/09c42c45858d5f3aedfa670698275303a3d1…](https://github.com/rust-lang/rust/blob/09c42c45858d5f3aedfa670698275303a3d19afa/library/alloc/src/collections/btree/map.rs)

> // use stable sort to preserve the insertion order.         inputs.sort_by(|a, b| a.0.cmp(&b.0));         BTreeMap::bulk_build_from_sorted_iter(inputs, Global)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/alloc/src/collections/btree/map.rs)

> let i = rng.random::<u32>() % n;
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/alloctests/benches/btree/map.rs)

> When encountering the duplicated key, only the last key-value pair is yielded.
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/alloc/src/collections/btree/dedup_sorted_iter.rs)

</details>

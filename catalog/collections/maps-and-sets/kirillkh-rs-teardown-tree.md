# teardown_tree

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> A pointer-free binary search tree for clone-then-delete-range teardown cycles, claimed ~14x faster than emptying a BTreeSet key by key (2017).

| | |
|---|---|
| **Beats** | std BTreeSet, cloned from a master copy and emptied by removing keys one by one (Rust 1.17 nightly era) |
| **Claimed result** | Deleting 1000 items at a time from a 1,000,000-item tree: 'TeardownTree is ~14 times faster' than BTreeSet removing items one by one, and 'consumes 45% less memory'. Benchmark page: charts only, showing BTreeSet::remove() and treap, splay-tree and unbalanced-BST range removal several times slower across sizes |
| **Workload** | Build a master set of N usize items, clone it, tear the copy down with random delete_range operations of B items (10, 100 or 1000), refill from the master, repeat; mean time per cycle relative to TeardownSet::delete_range(). |
| **Metric** | time |
| **Toolchain** | Rust 1.17.0-nightly, cargo run --release |
| **Measured** | 2017 |
| **Last commit** | 2017-03-09 |
| **Platforms** | Any |
| **Install** | teardown_tree = "0.6.6" in Cargo.toml (2017 crate, untested on current Rust) |
| **Links** | [repository](https://github.com/kirillkh/rs_teardown_tree) · [documentation](https://docs.rs/teardown_tree) · [benchmark](https://github.com/kirillkh/rs_teardown_tree/blob/0870f3c901c7911eeb87191dac1165c640a6329c/benchmarks/benchmarks.md) |

## Verdict

For its narrow pattern (clone a master tree, then tear it down with range deletes) the author measured about 14x the speed of BTreeSet with 45% less memory, and the charts show the same order. But the baseline removes each key individually, the data is from Rust 1.17 nightly in early 2017, the tree has no insert or rebalancing, and the crate has not been touched since 2017.

**Why tier C:** First-party; the benchmark program is public and the version and toolchain are stated, but no hardware is given and the detailed results are chart images.

## Use it when

- Repeated build-once, clone, tear-down-by-ranges cycles over a fixed set of keys (for example scheduling or interval sweeps), if you can maintain a 2017 crate

## Skip it when

- You need inserts, balancing, or memory freed as items are deleted
- Any new project: unmaintained since 2017 and full of unsafe code

## How it is fast

Nodes live in one array in implicit binary-heap order with no child pointers, so cloning or refilling a tree is a single bulk copy instead of per-node allocation. A custom delete_range removes and returns k items in O(k + log n) without rebalancing, while BTreeSet had no bulk range removal and was emptied one remove() at a time.

## What it costs

- No insert operation and no self-balancing
- Storage is not freed until the whole structure is dropped
- delete_range costs O(log n) in the initial size, not the current size

## Problems with the evidence

- The BTreeSet baseline calls remove() per key; std's split_off or retain on BTreeSet were not tried
- Numbers are from Rust 1.17 nightly in 2017; std's BTreeMap internals have changed since
- No hardware stated; the benchmark page has only charts

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> I ran TeardownTree::delete_range() on a tree with 1,000,000 items repeatedly, deleting 1000 items at a time. Then I did the same with BTreeSet (removing items one-by-one). TeardownTree is ~14 times faster. As a bonus, TeardownTree also consumes 45% less memory
>
> — [users.rust-lang.org/t/announcing-teardowntree/8259](https://users.rust-lang.org/t/announcing-teardowntree/8259)

> Take with a grain of salt, as BTreeSet lacks a way to delete a range of items in O(k + log n) time
>
> — [users.rust-lang.org/t/announcing-teardowntree/8259](https://users.rust-lang.org/t/announcing-teardowntree/8259)

> *Benchmarks last updated for teardown_tree v0.6.6 / Rust 1.17.0-nightly.*
>
> — [github.com/kirillkh/rs_teardown_tree/blob/0870f3c901c7911eeb87191da…](https://github.com/kirillkh/rs_teardown_tree/blob/0870f3c901c7911eeb87191dac1165c640a6329c/benchmarks/benchmarks.md)

> how much slower the given operation was on average relative to `TeardownTree::delete_range()` (used as baseline).
>
> — [github.com/kirillkh/rs_teardown_tree/blob/0870f3c901c7911eeb87191da…](https://github.com/kirillkh/rs_teardown_tree/blob/0870f3c901c7911eeb87191dac1165c640a6329c/benchmarks/benchmarks.md)

> if self.set.remove(&i) {
>
> — [github.com/kirillkh/rs_teardown_tree/blob/0870f3c901c7911eeb87191da…](https://github.com/kirillkh/rs_teardown_tree/blob/0870f3c901c7911eeb87191dac1165c640a6329c/benchmarks/src/main.rs)

> The tree does not use any kind of self-balancing and does not support insert operation.
>
> — [github.com/kirillkh/rs_teardown_tree/blob/0870f3c901c7911eeb87191da…](https://github.com/kirillkh/rs_teardown_tree/blob/0870f3c901c7911eeb87191dac1165c640a6329c/README.rst)

</details>

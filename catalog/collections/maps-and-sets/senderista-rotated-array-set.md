# rotated-array-set (2-level rotated array ordered set)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Sorted set stored as one array split into √n rotated blocks; by its own README 10x to 1000x faster than a sorted Vec for insert/delete but 100x to 1000x slower than std BTreeSet.

| | |
|---|---|
| **Beats** | A plain sorted Vec with binary search and Vec insert/remove (the structure it claims to beat), and std's BTreeSet (the default it loses to) |
| **Claimed result** | Insert/delete: 1-3 orders of magnitude faster than a plain sorted array, and 2-3 orders of magnitude slower than std BTreeSet. Space: less than half of BTreeSet's. |
| **Workload** | Criterion benchmarks of find, insert and remove of random u64-sized keys (SmallRng with a fixed seed) in sets of 2^10+10 to 2^20+10 elements, comparing Vec (sorted, binary_search), BTreeSet and RotatedArraySet |
| **Metric** | time per operation |
| **Toolchain** | cargo bench with criterion 0.3.0 (rustc version not stated) |
| **Measured** | 2019-10-26 |
| **Last commit** | 2024-04-06 |
| **Platforms** | Any Rust target (std) |
| **Install** | cargo add rotated-array-set |
| **Links** | [repository](https://github.com/senderista/rotated-array-set) · [documentation](https://docs.rs/rotated-array-set) · [benchmark](https://github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a308310bd4f2a98b870a/README.md) |

## Verdict

The README claims insert/delete 1-3 orders of magnitude faster than a plain sorted array, which fits the O(√n) vs O(n) asymptotics, but it also says the set is 2-3 orders of magnitude slower than std's BTreeSet, the default ordered set. Its real advantages are space (less than half of BTreeSet's) and positional access, not speed.

**Why tier D:** First-party and directional: the only numbers in text are orders of magnitude; the committed Criterion plots are unlabeled per-structure line charts, the linked benchmark wiki page could not be fetched for this review, and no hardware or rustc version is given.

## Use it when

- You need a sorted set with index (rank) access and almost no space overhead, and a sorted Vec's O(n) inserts are too slow
- Memory matters more than insert speed, since it uses less than half the space of BTreeSet by the author's account

## Skip it when

- Insert or delete speed matters: std BTreeSet is 2-3 orders of magnitude faster by the README's own account
- The set is built once and then only searched, where a sorted Vec with binary_search is simpler

## How it is fast

Munro and Suwanda's 2-level rotated array: about √(2n) blocks where block i is a rotated (cyclically shifted) sorted array of length i. An insert shifts elements only inside the target block, then moves one element from each following block to the next by adjusting its rotation offset, so it touches O(√n) elements instead of memmoving O(n) as Vec::insert does; search is a binary search over block boundaries and then within a block.

## What it costs

- O(√n) inserts and deletes are far slower than a B-tree's O(log n)
- Poor cache behaviour compared with contiguous scans or B-tree nodes

## Problems with the evidence

- Orders-of-magnitude prose is the only text claim; the committed SVG plots show one structure each and do not label their two lines
- The README links preliminary benchmarks on a GitHub wiki page, which could not be fetched for this review
- The author notes the structure is memory-efficient but not cache-efficient, so it fails to realize the gains its asymptotics imply
- A 2024 fix for integer_sum_inverse with large indexes is on GitHub but crates.io still serves 0.1.1 from January 2020
- Benchmarks are from late 2019, on a std BTreeSet that has been optimized since

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> That said, it still improves on the insert/delete performance of a plain sorted array by 1-3 orders of magnitude (although it is slower than Rust's `BTreeSet` by 2-3 orders of magnitude), so it may be a good choice where memory efficiency or indexing performance is critical but the insert/delete performance of an array is unacceptable.
>
> — [github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a3…](https://github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a308310bd4f2a98b870a/README.md)

> but the 2-level rotated array takes up a fraction of the space of a balanced tree (less than half the space of Rust's `BTreeSet`).
>
> — [github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a3…](https://github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a308310bd4f2a98b870a/README.md)

> it is *memory-efficient* without being particularly *cache-efficient*.
>
> — [github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a3…](https://github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a308310bd4f2a98b870a/README.md)

> Preliminary benchmarks are <a href="https://github.com/senderista/rotated-array-set/wiki/Benchmarks">here</a>.
>
> — [github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a3…](https://github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a308310bd4f2a98b870a/README.md)

> static ref SIZES: Vec<usize> = (10..=20).map(|i| (1 << i) + 10).collect();
>
> — [github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a3…](https://github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a308310bd4f2a98b870a/benches/my_benchmark.rs)

> criterion = "0.3.0"
>
> — [github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a3…](https://github.com/senderista/rotated-array-set/blob/8b94f09db4abbbd28825a308310bd4f2a98b870a/Cargo.toml)

</details>

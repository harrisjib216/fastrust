# rust-countingsort

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · No open-source license · `Rust` · 🔴 abandoned

> A 2016 unsafe counting-sort routine claimed 5x faster than quicksort for 250 numbers, with no published benchmark and no license.

| | |
|---|---|
| **Beats** | "quicksort", i.e. the standard slice sort of 2016 (std's sort was then a stable merge sort) |
| **Claimed result** | '5 times as fast as quicksort for sorting 250 numbers'; README: better than standard sort when the slice has at least a hundred items and the key range is under ten times the item count |
| **Workload** | Sorting slices of structs by an integer key with a known small key range (counting sort by a key-extracting closure). |
| **Metric** | time |
| **Measured** | 2016-04 |
| **Last commit** | 2016-04-25 |
| **Platforms** | Any |
| **Install** | Not published: copy countingsort.rs into a project (no license is given) |
| **Links** | [repository](https://github.com/carlomilanesi/rust-countingsort) · [benchmark](https://users.rust-lang.org/t/countingsort-algorithm-implementation/5352) |

## Verdict

Counting sort beating a comparison sort on small key ranges is textbook, so the direction is plausible, but the 5x figure is a single sentence in a 2016 forum post with no published benchmark output, against a std sort that has since been replaced twice (sort_unstable in 1.20, driftsort and ipnsort in 1.81). The code is an unlicensed, never-published file with unsafe that is not panic-safe and panics on an empty slice.

**Why tier D:** First-party forum claim; the repository has a benchmark harness but publishes no results, hardware or toolchain.

## Use it when

- As a reference for a stable counting sort when keys are small integers with a known range

## Skip it when

- Production use: unlicensed, unmaintained and unsound if the key closure panics
- Large or unknown key ranges, where the count table dominates

## How it is fast

Counts keys into a table sized to the key range, turns counts into prefix-sum offsets, and copies each element once into its final slot in a buffer: O(n + k) work with no comparisons, which beats O(n log n) comparison sorts when the key range k is small relative to n.

## What it costs

- Needs a scratch buffer the size of the input and a count table the size of the key range
- Only integer keys with a known bound

## Problems with the evidence

- No benchmark output, hardware or toolchain was ever published
- Compared with the 2016 std sort; std's sort and sort_unstable have since been replaced by faster algorithms
- buffer.set_len on uninitialized elements means a panic inside the key closure drops uninitialized values, and an empty slice panics on indexing

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-08</summary>

> It contains a Rust implementation of the fast countingsort sorting algorithm (it can by 5 times as fast as quicksort for sorting 250 numbers, and it has a linear complexity).
>
> — [users.rust-lang.org/t/countingsort-algorithm-implementation/5352](https://users.rust-lang.org/t/countingsort-algorithm-implementation/5352)

> In practice, this algorithm is better than standard `sort` if the slice has at least one hundred items, and the range of the keys is less than ten times the items to sort.
>
> — [github.com/carlomilanesi/rust-countingsort/blob/b6ad9a7b320473bf88e…](https://github.com/carlomilanesi/rust-countingsort/blob/b6ad9a7b320473bf88eed184098ca32f41edf340/README.md)

> buffer.set_len(data.len());
>
> — [github.com/carlomilanesi/rust-countingsort/blob/b6ad9a7b320473bf88e…](https://github.com/carlomilanesi/rust-countingsort/blob/b6ad9a7b320473bf88eed184098ca32f41edf340/src/countingsort.rs)

</details>

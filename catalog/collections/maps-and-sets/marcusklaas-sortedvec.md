# sortedvec

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Macro-generated sorted Vec with keyed binary search that beat std HashMap on small integer-keyed tables but lost on string keys.

| | |
|---|---|
| **Beats** | std HashMap (SipHash) lookups and a linear Vec search |
| **Claimed result** | int keys, 1000 entries: SortedVec 8 ns vs HashMap 17 ns vs Vec 231 ns; string keys, 1000 entries: SortedVec 59 ns vs HashMap 26 ns vs Vec 2,324 ns |
| **Workload** | Look up one fixed key (the middle element) in collections of 2-1000 u32 or 4-digit String keys |
| **Metric** | time per lookup (ns) |
| **Toolchain** | nightly Rust (#[bench]) |
| **Measured** | 2019-01 |
| **Last commit** | 2020-09-25 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo add sortedvec |
| **Links** | [repository](https://github.com/marcusklaas/sortedvec) · [documentation](https://docs.rs/crate/sortedvec) · [benchmark](https://github.com/marcusklaas/sortedvec/blob/3f9e153d55e750eb54220fdaf865eec63b46156b/readme.md) |

## Verdict

For 1000 integer keys a SortedVec lookup took 8 ns against 17 ns for std's HashMap and 231 ns for a linear Vec scan, but for 1000 string keys it took 59 ns against 26 ns for HashMap, so it only wins on small integer keys. Each benchmark looks up the same key on every iteration, which lets the branch predictor learn the binary search path, and the lookup is std's slice::binary_search_by on a sorted Vec, which std already provides; the int-key gap over HashMap is mostly SipHash's cost.

**Why tier C:** First-party #[bench] results with the bench code in the repository; hardware and toolchain aren't stated.

## Use it when

- You have a small, rarely modified lookup table with integer keys and want less memory than a HashMap

## Skip it when

- Keys are strings, where HashMap was faster from 50 entries up
- You can call slice::binary_search_by_key on a sorted Vec yourself
- You can switch HashMap to a fast hasher such as FxHash or foldhash

## How it is fast

Entries are kept sorted by a derived key and found with binary search over a contiguous slice, so a lookup touches log2(n) cache-friendly elements and never hashes; std's HashMap pays for SipHash on every lookup.

## What it costs

- Insertions and removals are O(n)

## Problems with the evidence

- The same key is looked up every iteration, which flatters binary search's branch prediction
- HashMap used the default SipHash
- Hardware and toolchain not stated

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> The table below displays how lookups scale (in nanoseconds) using `SortedVec` compared to the standard library's `HashMap` and `Vec` for string and integer keys.
>
> — [github.com/marcusklaas/sortedvec/blob/3f9e153d55e750eb54220fdaf865e…](https://github.com/marcusklaas/sortedvec/blob/3f9e153d55e750eb54220fdaf865eec63b46156b/readme.md)

> | int |1000 | 17 | 8 | 231 |
>
> — [github.com/marcusklaas/sortedvec/blob/3f9e153d55e750eb54220fdaf865e…](https://github.com/marcusklaas/sortedvec/blob/3f9e153d55e750eb54220fdaf865eec63b46156b/readme.md)

> | string |1000 | 26 | 59 | 2,324 |
>
> — [github.com/marcusklaas/sortedvec/blob/3f9e153d55e750eb54220fdaf865e…](https://github.com/marcusklaas/sortedvec/blob/3f9e153d55e750eb54220fdaf865eec63b46156b/readme.md)

> let piv = ($gen)(($x / 2).saturating_sub(1));                      b.iter(|| sortedvec.find(&piv.borrow()));
>
> — [github.com/marcusklaas/sortedvec/blob/3f9e153d55e750eb54220fdaf865e…](https://github.com/marcusklaas/sortedvec/blob/3f9e153d55e750eb54220fdaf865eec63b46156b/benches/lib.rs)

</details>

# stackmap

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Fixed-capacity, stack-only map using linear search; reported several times faster than HashMap for 8 small keys, with no benchmark code to check.

| | |
|---|---|
| **Beats** | std::collections::HashMap for maps of up to about 32 entries |
| **Claimed result** | Insert 8 i32 keys 14 ns vs HashMap 84 ns; lookup 11 vs 21 ns; with String keys insert 112 vs 163 ns and lookup 73 vs 89 ns |
| **Workload** | Inserting and looking up 8 entries with i32 and String keys |
| **Metric** | time |
| **Last commit** | 2025-05-16 |
| **Platforms** | portable |
| **Install** | cargo add stackmap |
| **Links** | [repository](https://github.com/deanchalk/stackmap) · [documentation](https://docs.rs/stackmap) · [benchmark](https://github.com/deanchalk/stackmap/blob/f51a88e7587184fc17172606ba36b39226a6493b/README.md) |

## Verdict

The README reports 14 ns vs 84 ns to insert 8 i32 keys and 11 vs 21 ns to look them up, a plausible win for a linear-scan array map. But the repository has no benchmark code, the machine is not stated, and with String keys the gap shrinks to 112 vs 163 ns and 73 vs 89 ns.

**Why tier C:** First-party numbers in the README with no benchmark code in the repository, no hardware, toolchain or date.

## Use it when

- Maps hold a handful of entries (under about 32) with cheap keys such as integers
- You want no heap allocation for the map's own storage

## Skip it when

- Maps grow past a few dozen entries: every operation is O(N) and the README says the gap narrows or reverses beyond ~32
- Keys are expensive to compare, such as long strings

## How it is fast

Entries live in an inline array searched linearly, so a small map needs no heap allocation, no hashing and no pointer chasing; for a handful of entries a cache-resident scan beats hashing.

## What it costs

- Capacity is fixed at compile time; inserting past it fails
- Linear-time operations

## Problems with the evidence

- No benchmark code is published in the repository, so the numbers can't be reproduced
- No hardware, compiler or date is given; last commit May 2025

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Insert 8 elements (i32 keys):   StackMap:  14 ns   HashMap:   84 ns
>
> — [github.com/deanchalk/stackmap/blob/f51a88e7587184fc17172606ba36b392…](https://github.com/deanchalk/stackmap/blob/f51a88e7587184fc17172606ba36b39226a6493b/README.md)

> Lookup 8 elements (i32 keys):   StackMap:  11 ns   HashMap:   21 ns
>
> — [github.com/deanchalk/stackmap/blob/f51a88e7587184fc17172606ba36b392…](https://github.com/deanchalk/stackmap/blob/f51a88e7587184fc17172606ba36b39226a6493b/README.md)

> Insert 8 elements (String keys):   StackMap:  112 ns   HashMap:   163 ns
>
> — [github.com/deanchalk/stackmap/blob/f51a88e7587184fc17172606ba36b392…](https://github.com/deanchalk/stackmap/blob/f51a88e7587184fc17172606ba36b39226a6493b/README.md)

> Lookup 8 elements (String keys):   StackMap:   73 ns   HashMap:    89 ns
>
> — [github.com/deanchalk/stackmap/blob/f51a88e7587184fc17172606ba36b392…](https://github.com/deanchalk/stackmap/blob/f51a88e7587184fc17172606ba36b39226a6493b/README.md)

> The gap narrows or reverses as collection sizes grow beyond ~32 elements.
>
> — [github.com/deanchalk/stackmap/blob/f51a88e7587184fc17172606ba36b392…](https://github.com/deanchalk/stackmap/blob/f51a88e7587184fc17172606ba36b39226a6493b/README.md)

</details>

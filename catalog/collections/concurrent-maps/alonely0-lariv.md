# Lariv (Linked Atomic Random Insert Vector)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Concurrent maps](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Lock-free growable ring-buffer vector for short-lived shared entries, shown in chart images beating DashMap on 4 KB elements, in a comparison its author calls not apples to apples.

| | |
|---|---|
| **Beats** | DashMap (the sharded concurrent HashMap), used as the structure to beat for shared insert/get/remove by index |
| **Claimed result** | significantly faster than DashMap, with more consistent latency, at 30000 operations per sample with 4KB elements (numbers only in chart images); cache-locality work gives ~20% on 4KB elements |
| **Workload** | Concurrent pushes, gets and removals of 4 KB elements, 30,000 operations per sample |
| **Metric** | mean time per sample (Criterion) |
| **Last commit** | 2023-09-04 |
| **Platforms** | Any Rust target with atomics |
| **Install** | cargo add lariv |
| **Links** | [repository](https://github.com/Alonely0/Lariv) · [documentation](https://docs.rs/lariv) · [benchmark](https://github.com/Alonely0/Lariv/blob/bf77379347ff1da2f563513a0476127d27dada54/README.md) |

## Verdict

The only measurement is a pair of Criterion report images: 30,000 operations per sample on 4 KB elements take a mean of about 411 ms with Lariv and 697 ms with DashMap (read from the charts). The author notes it is not apples to apples, since Lariv hands out its own indices with no ordering guarantee, while DashMap is a keyed map; the operation mix, thread count and hardware are not stated.

**Why tier D:** Numbers appear only in chart images of a first-party Criterion run, with no hardware, thread count or workload description beyond element size and operation count.

## Use it when

- Storing short-lived entries (such as connections) from many threads where the structure may choose the index

## Skip it when

- You need keyed lookup or ordered inserts: Lariv returns its own indices and does not preserve insertion order
- You need a maintained crate: no commits since 2023

## How it is fast

A linked chain of fixed-capacity ring buffers: inserts claim any free slot atomically, removals free a slot without shifting later elements, and growth appends a new buffer instead of reallocating, so threads rarely contend on one lock.

## What it costs

- Needs heavy over-provisioning (the README recommends 50-200% headroom) to keep contention low
- Lookups are O(n/capacity) across the linked buffers

## Problems with the evidence

- Numbers exist only in images; the text says only "significantly faster"
- Different data structures (index-returning vector vs keyed hash map), as the author notes
- The README says reallocation happens when fewer than 30% of elements were deleted since the last check, which can hurt performance in workloads that do not delete

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> It is significantly faster than DashMap (see below), but as a side-note, Lariv is a vector and DashMap is a hashmap, so it's not an apples-to-apples comparison.
>
> — [github.com/Alonely0/Lariv/blob/bf77379347ff1da2f563513a0476127d27da…](https://github.com/Alonely0/Lariv/blob/bf77379347ff1da2f563513a0476127d27dada54/README.md)

> ## Benchmarks, 30000 operations per sample with 4KB elements
>
> — [github.com/Alonely0/Lariv/blob/bf77379347ff1da2f563513a0476127d27da…](https://github.com/Alonely0/Lariv/blob/bf77379347ff1da2f563513a0476127d27dada54/README.md)

> Lariv is quite faster than DashMap, and has a more consistent latency.
>
> — [github.com/Alonely0/Lariv/blob/bf77379347ff1da2f563513a0476127d27da…](https://github.com/Alonely0/Lariv/blob/bf77379347ff1da2f563513a0476127d27dada54/README.md)

> these optimizations yield equal performance for small elements (e.g. a few words), but manage to yield an ~20% performance increase for big elements (e.g. 4KB).
>
> — [github.com/Alonely0/Lariv/blob/bf77379347ff1da2f563513a0476127d27da…](https://github.com/Alonely0/Lariv/blob/bf77379347ff1da2f563513a0476127d27dada54/README.md)

</details>

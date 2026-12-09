# nexus-collections (RbTree and BTree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Slab-backed intrusive lists, heaps and sorted maps for low-latency code; RbTree lookups about 2x faster than BTreeMap, inserts slower at the median.

| | |
|---|---|
| **Beats** | std::collections::BTreeMap |
| **Claimed result** | get (hit) 16 cycles (RbTree) vs std BTreeMap 36; pop_first 24 vs 51; insert (growing) p999 612 vs 3714. Slower at p50: insert (steady) 303 (RbTree) and 237 (BTree) vs 186; remove 283 and 220 vs 195 |
| **Workload** | Sorted-map get, insert, remove, pop_first and entry operations at a 10,000-entry population, batched 100 ops per rdtsc pair |
| **Metric** | CPU cycles per operation (p50, and p999 for growing inserts) |
| **Hardware** | Unnamed CPU, taskset-pinned P-cores, turbo on |
| **OS** | Linux |
| **Last commit** | 2026-12-06 |
| **Platforms** | portable |
| **Install** | cargo add nexus-collections |
| **Links** | [repository](https://github.com/Abso1ut3Zer0/nexus) · [documentation](https://docs.rs/nexus-collections) · [benchmark](https://github.com/Abso1ut3Zer0/nexus/blob/41cfd931967994805448ecac202b404e6681088f/nexus-collections/README.md) |

## Verdict

The slab-backed RbTree halves lookup cost against BTreeMap (16 vs 36 cycles p50 at 10k entries) and cuts growing-insert p999 from 3714 to 612 cycles, but the README's own table shows std BTreeMap is faster at p50 for insert (186 vs 237-303 cycles) and remove (195 vs 220-283).

**Why tier C:** First-party rdtsc-cycle measurements with the benches and a methodology file in the repository, but the CPU, compiler and date are not named.

## Use it when

- Tail latency matters more than median throughput, as in order books or timer wheels
- Workloads are lookup-, pop- or entry-heavy

## Skip it when

- Inserts and removes dominate and you care about median cost: BTreeMap was faster at p50
- You can't size the slab in advance

## How it is fast

Nodes come from a pre-allocated slab and are addressed by handles, so inserts never hit the global allocator and lookups walk a compact red-black tree; this flattens tail latency more than it speeds up the median.

## What it costs

- Capacity comes from a slab that must be allocated up front
- Handle-based intrusive API is more involved than BTreeMap

## Problems with the evidence

- CPU model and compiler not named; turbo was on
- The README's p999 figure for RbTree growing inserts (612) differs from BENCHMARKS.md in the same directory (684), so treat the tail numbers as approximate

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> p50 floors, taskset-pinned P-cores, turbo on, best-of-5.
>
> — [github.com/Abso1ut3Zer0/nexus/blob/41cfd931967994805448ecac202b404e…](https://github.com/Abso1ut3Zer0/nexus/blob/41cfd931967994805448ecac202b404e6681088f/nexus-collections/README.md)

> | get (hit) | **16** | 31 | 36 | | insert (steady) | 303 | **237** | 186 | | remove | 283 | **220** | 195 | | pop_first | **24** | 43 | 51 |
>
> — [github.com/Abso1ut3Zer0/nexus/blob/41cfd931967994805448ecac202b404e…](https://github.com/Abso1ut3Zer0/nexus/blob/41cfd931967994805448ecac202b404e6681088f/nexus-collections/README.md)

> | insert (growing) p999 | **612** | 698 | 3714 |
>
> — [github.com/Abso1ut3Zer0/nexus/blob/41cfd931967994805448ecac202b404e…](https://github.com/Abso1ut3Zer0/nexus/blob/41cfd931967994805448ecac202b404e6681088f/nexus-collections/README.md)

> std wins p50 on mutation but explodes at p999 on growing insert (3714 cycles vs nexus RbTree's 612)
>
> — [github.com/Abso1ut3Zer0/nexus/blob/41cfd931967994805448ecac202b404e…](https://github.com/Abso1ut3Zer0/nexus/blob/41cfd931967994805448ecac202b404e6681088f/nexus-collections/README.md)

</details>

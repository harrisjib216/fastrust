# fastset (set for dense bounded integers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Paged sparse-set for dense usize keys: 12-15x faster than std HashSet, 2.6-4x than hashbrown on writes, equal on lookups.

| | |
|---|---|
| **Beats** | std::collections::HashSet<usize> (SipHash) and hashbrown::HashSet |
| **Claimed result** | insert 1.1632 ns vs hashbrown 4.7105 ns vs std 14.136 ns; remove 1.1647 ns vs 3.0459 ns vs 10.625 ns; contains 932.81 ps vs 985.38 ps vs 13.827 ns; random sampling 651.26 ps (no HashSet equivalent) |
| **Workload** | Insert, remove and contains of random usize values drawn from 0..=10000, sets pre-sized to 100,000 |
| **Metric** | time per operation (Criterion) |
| **Hardware** | AMD Ryzen 5 5600G, 58.8 GiB RAM |
| **OS** | Guix System (64-bit) |
| **Last commit** | 2025-06-29 |
| **Platforms** | Any Rust target |
| **Install** | cargo add fastset |
| **Links** | [repository](https://github.com/b-vitamins/fastset) · [documentation](https://docs.rs/fastset) · [benchmark](https://github.com/b-vitamins/fastset/blob/04676e97801708bd7e1ea48a3bf0f31246188643/README.md) |

## Verdict

For usize keys in a small dense range (values up to 10,000 in the bench), fastset beats std HashSet by 12-15x on insert, remove and contains, mostly by avoiding SipHash; against hashbrown it is 4x on insert, 2.6x on remove and about even on contains (932.81 ps vs 985.38 ps). The README is upfront that memory grows with the largest element: about 8x a HashSet's heap for sparse keys.

**Why tier C:** First-party Criterion benchmarks with the CPU and OS stated and the bench code public; no rustc version or flags.

## Use it when

- Index sets over a known, dense usize range (entity ids, graph vertices, lattice sites)
- You need O(1) random sampling from the set

## Skip it when

- Sparse keys over a wide range: heap use reaches ~8x a HashSet
- Non-integer keys

## How it is fast

A sparse-set layout: a Vec<bool> membership indicator, a dense element array and a paged index from value to slot, so membership is an array lookup with no hashing and removal is a swap-remove; the dense array also gives O(1) uniform random sampling.

## What it costs

- Memory proportional to the key range, up to a 1-billion maximum

## Problems with the evidence

- Only usize keys; memory grows with the largest value
- The win over std is mainly the hasher; hashbrown is about equal on contains

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | insert | 1.1632 ns | 4.7105 ns | 14.136 ns |  | remove | 1.1647 ns | 3.0459 ns | 10.625 ns |  | contains | 932.81 ps | 985.38 ps | 13.827 ns |  | random | 651.26 ps | N/A | N/A |
>
> — [github.com/b-vitamins/fastset/blob/04676e97801708bd7e1ea48a3bf0f312…](https://github.com/b-vitamins/fastset/blob/04676e97801708bd7e1ea48a3bf0f31246188643/README.md)

> | Operation | `fastset::Set` | `hashbrown::HashSet` | `std::collections::HashSet` |
>
> — [github.com/b-vitamins/fastset/blob/04676e97801708bd7e1ea48a3bf0f312…](https://github.com/b-vitamins/fastset/blob/04676e97801708bd7e1ea48a3bf0f31246188643/README.md)

> - CPU: AMD Ryzen™ 5 5600G with Radeon™ Graphics x 12
>
> — [github.com/b-vitamins/fastset/blob/04676e97801708bd7e1ea48a3bf0f312…](https://github.com/b-vitamins/fastset/blob/04676e97801708bd7e1ea48a3bf0f31246188643/README.md)

> For integers twice as sparse as the page size, the `fastset::Set` with paging   has peak heap allocation ~ 8x that of `std::collections::HashSet`.
>
> — [github.com/b-vitamins/fastset/blob/04676e97801708bd7e1ea48a3bf0f312…](https://github.com/b-vitamins/fastset/blob/04676e97801708bd7e1ea48a3bf0f31246188643/README.md)

> .map(|_| rng.generate_range(0usize..=10000))
>
> — [github.com/b-vitamins/fastset/blob/04676e97801708bd7e1ea48a3bf0f312…](https://github.com/b-vitamins/fastset/blob/04676e97801708bd7e1ea48a3bf0f31246188643/bench/set.rs)

</details>

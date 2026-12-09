# partition (in-place slice partition)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · ⚪ finished

> An in-place, no_std partition of a mutable slice by predicate; 7.6-21x faster than allocating Iterator::partition in its 2017 table, which compares different work.

| | |
|---|---|
| **Beats** | Iterator::partition collecting into two Vecs (std) |
| **Claimed result** | Core m3-6y30, ns/iter, partition(&[T], _) vs Iter::partition(_): 10000 elements 8,738 vs 101,625; 1000 elements 896 vs 6,826; 100 elements 118 vs 1,013; 10 elements 14 vs 295; 1 element 4 vs 51; about 7.6x to 21x (derived from page data) |
| **Workload** | Partitioning random u32 slices of 1 to 10,000 elements by a predicate (always true, always false, or odd) |
| **Metric** | Time per call (ns/iter) |
| **Hardware** | Intel Core m3-6y30, 4 GB RAM |
| **Measured** | 2017-02-06 |
| **Last commit** | 2021-09-18 |
| **Platforms** | Any (no_std) |
| **Install** | cargo add partition |
| **Links** | [repository](https://github.com/llogiq/partition) · [documentation](https://docs.rs/partition) · [benchmark](https://github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c127c9d27/README.md) |

## Verdict

The README's table shows the in-place partition at 8,738 ns against 101,625 ns for Iterator::partition on 10,000 elements, and 7.6x to 21x across sizes, but the two do different work: std's version allocates and fills two new Vecs while partition reorders the slice it is given. The benchmark also partitions the same buffer on every iteration, so after the first pass the data is already partitioned, and the README doesn't say which of the three predicates the table shows.

**Why tier C:** First-party benchmark with the CPU named and the bench code in the repository, but no rustc version and a best-case setup for the in-place side.

## Use it when

- You own a mutable slice and only need it split by a predicate, not two new collections
- no_std code

## Skip it when

- You need the original order preserved within each side (the partition is not stable)
- You need two owned Vecs anyway, where the allocation std does is the cost you would pay

## How it is fast

Swaps elements within the given slice from both ends and returns two subslices, so there is no allocation or copying into new collections.

## What it costs

- Unstable order within each half
- Mutates its input

## Problems with the evidence

- Compares in-place reordering with an API that allocates two Vecs
- The in-place benchmark re-partitions an already partitioned buffer after the first iteration
- The table does not say which predicate it shows
- 2017 numbers on a low-power Core m3; std's in-place equivalent, Iterator::partition_in_place, is still unstable

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> On a Core m3-6y30 with 4GB of RAM, I get the following benchmark results (in ns/iter):
>
> — [github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c12…](https://github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c127c9d27/README.md)

> |10000             |        8,738 ± 665 |   101,625 ± 10,930 |
>
> — [github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c12…](https://github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c127c9d27/README.md)

> |1000              |          896 ±  75 |     6,826 ±    760 |
>
> — [github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c12…](https://github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c127c9d27/README.md)

> |100               |          118 ±  11 |     1,013 ±    116 |
>
> — [github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c12…](https://github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c127c9d27/README.md)

> |10                |           14 ±   2 |       295 ±     93 |
>
> — [github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c12…](https://github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c127c9d27/README.md)

> |1                 |            4 ±   1 |        51 ±      7 |
>
> — [github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c12…](https://github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c127c9d27/README.md)

> So it's safe to say performance compares very favorably.
>
> — [github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c12…](https://github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c127c9d27/README.md)

> b.iter(|| { let (_left, _right) = bencher::black_box(partition(&mut data, |e| $name_fn(e))); });
>
> — [github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c12…](https://github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c127c9d27/benches/bench.rs)

> b.iter(|| data.iter().partition::<Vec<u32>, _>(|e| $name_fn(e)));
>
> — [github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c12…](https://github.com/llogiq/partition/blob/628b0a4c984c8bedd19b7c196da4964c127c9d27/benches/bench.rs)

</details>

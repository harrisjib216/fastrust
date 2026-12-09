# fux_kdtree (k-d tree, against CGAL)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Spatial indexes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Unlicense` · 🔴 abandoned

> Static k-d tree whose 2016 harness builds about 3x faster than CGAL's, with lookups slower on small trees and faster on large ones.

| | |
|---|---|
| **Beats** | CGAL's k-d tree (C++), timed in the same Google Benchmark binary; the kdtree and rstar crates are not compared |
| **Claimed result** | Tree build vs CGAL: 726 vs 2226 ns at 10 points, 84879 vs 288135 ns at 1000, 197175067 vs 734566227 ns at 976.562k. Nearest-neighbour lookup: 62 vs 72 ns at 10, 139 vs 95 ns at 100, 220 vs 174 ns at 1000, 307 vs 268 ns at 9.76562k, 362 vs 881 ns at 97.6562k, 442 vs 993 ns at 976.562k. Build is 2.6x to 3.7x faster; lookups are 15% to 46% slower from 100 to 9.77k points and 2.2x to 2.4x faster at 97.7k and 977k (derived from page data). |
| **Workload** | Build a 3-D k-d tree of 10 to about 1M random points and run nearest-neighbour queries, the Rust tree called through its C API, CGAL directly |
| **Metric** | time per operation (ns, Google Benchmark) |
| **Measured** | 2016-12 |
| **Last commit** | 2020-03-24 |
| **Platforms** | Any platform Rust targets |
| **Install** | cargo add fux_kdtree |
| **Links** | [repository](https://github.com/fulara/kdtree-rust) · [documentation](https://docs.rs/fux_kdtree) · [benchmark](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md) |

## Verdict

In the author's 2016 harness against CGAL, building the tree is 2.6x to 3.7x faster at every size and lookups are 2.2x to 2.4x faster at about 100k and 1M points, but lookups are 15% to 46% slower from 100 to about 10k points. No hardware or compiler is given, no Rust k-d tree crate is compared, and the crate has had no release since 2017.

**Why tier C:** First-party; the C++ harness is public, but it needs CGAL and Boost installed and no hardware, compiler or flags are stated.

## Use it when

- A static point set is rebuilt often, so build time dominates

## Skip it when

- You need node removal (not supported) or a maintained crate such as kiddo, kdtree or rstar
- Trees are small and lookups dominate: lookups were slower than CGAL from 100 to about 10k points

## How it is fast

The tree is built in place by partitioning the point slice around split values and its nodes live in one flat Vec addressed by index, so building does no per-node allocation.

## What it costs

- Points cannot be removed; bulk insertion rebuilds the tree

## Problems with the evidence

- One 2016 run with no hardware, compiler or flags
- The Rust lookups go through a C API; the author estimates about 50 ns of overhead per call
- No comparison with other Rust k-d tree crates

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-09</summary>

> Since raw values arent saying much I've created the benchmark comparing this implementation against CGAL.
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Cgal_tree_buildup/10             2226 ns       2221 ns     313336
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Cgal_tree_buildup/1000         288135 ns     287345 ns       2369
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Cgal_tree_buildup/976.562k  734566227 ns  733267760 ns          1
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Cgal_tree_lookup/10                72 ns         72 ns    9392612
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Cgal_tree_lookup/100               95 ns         95 ns    7103628
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Cgal_tree_lookup/1000             174 ns        174 ns    4010773
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Cgal_tree_lookup/9.76562k         268 ns        267 ns    2759487
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Cgal_tree_lookup/97.6562k         881 ns        876 ns    1262454
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Cgal_tree_lookup/976.562k         993 ns        991 ns     713751
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Rust_tree_buildup/10              726 ns        724 ns     856791
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Rust_tree_buildup/1000          84879 ns      84720 ns       7927
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Rust_tree_buildup/976.562k  197175067 ns  196763387 ns          3
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Rust_tree_lookup/10                62 ns         62 ns   11541505
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Rust_tree_lookup/100              139 ns        139 ns    4058837
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Rust_tree_lookup/1000             220 ns        220 ns    2890813
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Rust_tree_lookup/9.76562k         307 ns        307 ns    2508133
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Rust_tree_lookup/97.6562k         362 ns        362 ns    2035671
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> Rust_tree_lookup/976.562k         442 ns        441 ns    1636130
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> my experience indicates around 50 ns overhead.
>
> — [github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e…](https://github.com/fulara/kdtree-rust/blob/2fe083a8200bab3c745c54e16214b19e2db83b28/README.md)

> BENCHMARK(Rust_tree_lookup)->Arg(10)->Arg(100)->Arg(1000)->Arg(10000)->Arg(100000)->Arg(1000000);
>
> — [github.com/fulara/kdtree-benchmarks/blob/d0d96e4b2f7f6c03de4cbe61f8…](https://github.com/fulara/kdtree-benchmarks/blob/d0d96e4b2f7f6c03de4cbe61f810c6b378469890/src/benches.cpp)

</details>

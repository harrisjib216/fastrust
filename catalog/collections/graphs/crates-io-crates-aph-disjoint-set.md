# aph_disjoint_set (union-find with parallel unions)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Graph data structures and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Union-find whose parallel unions beat union-find and ena, while its serial path roughly ties union-find.

| | |
|---|---|
| **Beats** | The union-find crate and ena (the union-find used by rustc) |
| **Claimed result** | Labyrinth: serial 231.54 µs, parallel 85.978 µs vs union-find 254.21 µs and ena 444.77 µs; Islands: serial 183.31 µs, parallel 134.11 µs vs union-find 172.37 µs and ena 400.37 µs |
| **Workload** | Union-find over two generated grids ("Labyrinth" and "Islands") |
| **Metric** | time per benchmark (Criterion estimate) |
| **Hardware** | Intel Core i5-6300HQ |
| **Measured** | 2023-06 |
| **Platforms** | Any Rust target |
| **Install** | cargo add aph_disjoint_set |
| **Links** | [documentation](https://docs.rs/aph_disjoint_set) · [benchmark](https://static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html) |

## Verdict

Single-threaded, it roughly ties union-find: 231.54 µs vs 254.21 µs on the Labyrinth case but 183.31 µs vs 172.37 µs (slower) on Islands. It beats ena by about 1.9-2.2x (derived from page data) and its parallel mode is faster on both (85.978 µs and 134.11 µs), so the gain comes from parallel unions, not from a faster sequential structure.

**Why tier C:** First-party Criterion output with the CPU named; the linked benchmark code is no longer reachable and there is no toolchain or date.

## Use it when

- Large union-find workloads where unions or root queries can run in parallel

## Skip it when

- Single-threaded union-find, where it is within about 10% of the union-find crate either way

## How it is fast

One allocation for parents and ranks, compact index types sized to the node count so the structure fits in cache, unchecked indexing, and atomic parallel union and find.

## What it costs

- Uses unsafe unchecked indexing (tested with Miri, per the README)

## Problems with the evidence

- Benchmark code link is dead
- Two synthetic workloads on one laptop CPU
- Unmaintained since 2023

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> I benchmarked againts most popular crates with union find implementation on crates.io:
>
> — [static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html](https://static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html)

> Benchmarked on Core i5 6300HQ.
>
> — [static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html](https://static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html)

> Labyrinth/aph-disjoint-set serial   time:   [230.91 µs 231.54 µs 232.21 µs]
>
> — [static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html](https://static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html)

> Labyrinth/aph-disjoint-set parallel time:   [84.909 µs 85.978 µs 87.173 µs]
>
> — [static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html](https://static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html)

> Labyrinth/Crate Union-Find          time:   [254.05 µs 254.21 µs 254.37 µs]
>
> — [static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html](https://static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html)

> Labyrinth/Crate eno                 time:   [444.44 µs 444.77 µs 445.11 µs]
>
> — [static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html](https://static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html)

> Islands/aph-disjoint-set serial     time:   [177.12 µs 183.31 µs 190.54 µs]
>
> — [static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html](https://static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html)

> Islands/aph-disjoint-set parallel   time:   [132.87 µs 134.11 µs 135.66 µs]
>
> — [static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html](https://static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html)

> Islands/Crate Union-Find            time:   [167.80 µs 172.37 µs 177.84 µs]
>
> — [static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html](https://static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html)

> Islands/Crate eno                   time:   [399.41 µs 400.37 µs 401.52 µs]
>
> — [static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html](https://static.crates.io/readmes/aph_disjoint_set/aph_disjoint_set-0.1.1.html)

</details>

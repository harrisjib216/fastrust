# spade (Delaunay and constrained Delaunay triangulations)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Polygon clipping and triangulation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Robust 2D Delaunay and constrained Delaunay triangulations; its author's benchmark shows a 10% edge over the cdt crate on a large constrained dataset and a slight loss on small point sets.

| | |
|---|---|
| **Beats** | The cdt crate (0.1) for constrained Delaunay bulk loading, and delaunator 1.0.1 for plain Delaunay triangulation |
| **Claimed result** | CDT bulk load of 2,912,812 vertices and 2,837,094 constraint edges: with constraint edges spade 3668ms vs cdt 4032ms; without constraint edges 2897ms vs 5668ms; spade's stable vertex order variant 6502ms. Small-set insertion example: 5.8 or 7.3 milliseconds for 14000 vertices (libraries not attributed). Spade is 1.10x faster with constraints and 1.96x without; the stable variant is 1.61x slower than cdt (derived from page data). |
| **Workload** | Bulk-loading a constrained Delaunay triangulation from the Europe_coastline shapefile (about 2.9e6 vertices and 2.8e6 constraint edges), with and without the constraint edges; criterion insertion benches on uniform and random-walk f64 points (charts only) |
| **Metric** | time |
| **Measured** | 2024-05 |
| **Last commit** | 2026-03-24 |
| **Platforms** | Any Rust target; no_std with alloc |
| **Install** | cargo add spade |
| **Links** | [repository](https://github.com/Stoeoef/spade) · [documentation](https://docs.rs/spade) · [benchmark](https://github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936374/delaunay_compare/README.md) |

## Verdict

On the one published table, a 2.9-million-vertex European coastline, spade bulk-loaded the constrained triangulation in 3668ms against 4032ms for the cdt crate, about 10% faster; the 2.0x gap without constraints (2897ms vs 5668ms) is a case the author says cdt handles oddly. The author also says delaunator and cdt have a slight edge on small point sets, and spade's stable-order bulk load (6502ms) is slower than cdt. Insertion results for uniform and random-walk points are only in charts.

**Why tier C:** First-party comparison with public criterion benches and the real-data example in the repository, but no CPU, OS or rustc version, and the author flags it as possibly biased.

## Use it when

- You need constrained Delaunay triangulations, incremental insertion, vertex removal, Voronoi extraction or natural-neighbour interpolation, which delaunator does not offer
- Large constrained datasets such as coastlines, where it was slightly faster than the cdt crate

## Skip it when

- You only need a one-shot unconstrained triangulation of a small point set: the author says delaunator and cdt have a slight edge there
- You need stable vertex order on bulk load, which the author calls not yet optimized

## How it is fast

Bulk loading sorts the input points spatially before inserting them, so each insertion's point location walk starts next to the target triangle; constraint edges are then inserted into the triangulation. An optional hierarchy speeds up later lookups at an insertion cost.

## What it costs

- Exact geometric predicates cost some speed for robustness
- Coordinates are limited to a range (roughly 2^-142 to 2^201 in magnitude) and about 716 million vertices

## Problems with the evidence

- Written by spade's author, who notes the comparison may be biased
- No CPU, OS or rustc version given; the bench pins cdt 0.1 and delaunator 1.0.1, and the CDT table dates from 2024-05
- Results for uniform and random-walk point insertion are only in SVG charts, without numbers in text
- Only two synthetic point distributions plus one real dataset

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> (Europe_coastline.shp) consisting of 2,912,812 input vertices and 2,837,094 constraint edges.
>
> — [github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936…](https://github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936374/delaunay_compare/README.md)

> | With constraint edges    | 3668ms | 4032ms    |
>
> — [github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936…](https://github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936374/delaunay_compare/README.md)

> | Without constraint edges | 2897ms | 5668ms    |
>
> — [github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936…](https://github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936374/delaunay_compare/README.md)

> | With stable vertex order | 6502ms | -         |
>
> — [github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936…](https://github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936374/delaunay_compare/README.md)

> For many applications it probably doesn't matter if inserting 14000 vertices takes 5.8 or 7.3 *milliseconds*.
>
> — [github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936…](https://github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936374/delaunay_compare/README.md)

> For small triangulations, delaunator and cdt seem to have a slight edge. For big triangulations, spade (without hierarchy) appears to be favorable.
>
> — [github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936…](https://github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936374/delaunay_compare/README.md)

> The cdt crate seems to be optimized around loading CDTs *with* constraints - loading a triangulation without constraints should be *faster*, not *slower*!
>
> — [github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936…](https://github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936374/delaunay_compare/README.md)

> Spade's stable bulk load is not yet optimized and comparably slow - use it with caution!
>
> — [github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936…](https://github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936374/delaunay_compare/README.md)

> This comparison has been created by the author of `spade` and may be biased.
>
> — [github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936…](https://github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936374/delaunay_compare/README.md)

> cdt = "0.1" delaunator = "1.0.1"
>
> — [github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936…](https://github.com/Stoeoef/spade/blob/c8befc96bbbc1898a89cb19f9f3104a848936374/delaunay_compare/Cargo.toml)

</details>

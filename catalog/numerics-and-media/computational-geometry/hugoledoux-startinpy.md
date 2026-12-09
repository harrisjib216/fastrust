# startinpy (2.5D Delaunay triangulation for terrains, Rust core startin)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Polygon clipping and triangulation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core (startin) with Python bindings (PyO3)` · `MIT` · 🟢 active

> Rust-backed Python 2.5D terrain triangulator; 16x faster than SciPy on 33M lidar points, but Triangle (C) beat it at every size tested, by 2.4x to nearly 10x.

| | |
|---|---|
| **Beats** | Triangle (Shewchuk's C triangulator, via Python bindings), PDAL's delaunator-cpp filter, SciPy's Delaunay (Qhull) and Delaunator-py |
| **Claimed result** | Batch DT construction time (s), startinpy vs Triangle vs SciPy: random_10k 0.017 / 0.004 / 0.026; random_50k 0.175 / 0.018 / 0.120; dem.tiff 0.437 / 0.179 / 1.563; LAZ_2M 3.9 / 0.9 / 9.9; LAZ_33M 41.2 / 16.0 / 650.3 (Delaunator-pdal 27.4) |
| **Workload** | Build a 2D Delaunay triangulation in one batch from 10k and 50k random points, a 277,750-cell DEM and two Dutch AHN4 lidar tiles (2,144,049 and 33,107,889 points). |
| **Metric** | time (s) |
| **Measured** | 2024-11 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Linux, macOS, Windows (Python wheels) |
| **Install** | pip install startinpy |
| **Links** | [repository](https://github.com/hugoledoux/startinpy) · [documentation](https://startinpy.readthedocs.io/) · [benchmark](https://github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0fcf546d2dc/docs/comparison.md) |

## Verdict

The JOSS paper says startinpy 'is faster than most other libraries for large datasets', crediting its Rust core. Its own batch-construction table shows it beats SciPy (Qhull) on large inputs: 3.9 vs 9.9 s on 2.1M lidar points and 41.2 vs 650.3 s on 33M. But SciPy is faster at 50k random points (0.120 vs 0.175 s). Triangle, the C default, wins at every size: 0.9 vs 3.9 s on 2M and 16.0 vs 41.2 s on 33M, 2.4x to nearly 10x faster across the five datasets (derived from page data). PDAL's Delaunator is also faster on the lidar sets. The docs say so plainly. startinpy's value is the 2.5D features (z-values, attributes, deletion, incremental insertion, exposed structure), not raw speed.

**Why tier C:** First-party table with the replication script and public datasets in the repository, but no hardware, run count or library versions given.

## Use it when

- You model 2.5D terrain from lidar and need z-values, extra attributes, vertex deletion, xy-duplicate handling or incremental updates from Python
- You currently use scipy.spatial.Delaunay on millions of points

## Skip it when

- You just need a fast 2D batch triangulation: Triangle or PDAL's Delaunator were faster

## How it is fast

Incremental insertion with Lawson flips over a simple star-based data structure (after Blandford et al.) in Rust, using Shewchuk's robust predicates; it scales better than SciPy's Qhull on tens of millions of points but is not designed to beat specialised 2D batch triangulators.

## What it costs

- No constrained Delaunay triangulation (Triangle has it)

## Problems with the evidence

- First-party table without hardware or versions
- Single run per cell as far as stated

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> startinpy is faster than most other libraries for large datasets.
>
> — [github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0…](https://github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0fcf546d2dc/paper/paper.md)

> |Delaunator-pdal| 0.003 | 0.014 | 27.409 | 1.5 | 27.4 |
>
> — [github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0…](https://github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0fcf546d2dc/docs/comparison.md)

> | SciPy | 0.026 | 0.120 | 1.563 | 9.9 | 650.3 |
>
> — [github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0…](https://github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0fcf546d2dc/docs/comparison.md)

> | triangle | 0.004 | 0.018 | 0.179 | 0.9 | 16.0 |
>
> — [github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0…](https://github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0fcf546d2dc/docs/comparison.md)

> | startinpy | 0.017 | 0.175 | 0.437 | 3.9 | 41.2 |
>
> — [github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0…](https://github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0fcf546d2dc/docs/comparison.md)

> The datasets `random_X` are randomly generated points in a unit square, the first one has 10,000 points and the other 50,000 points.
>
> — [github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0…](https://github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0fcf546d2dc/docs/comparison.md)

> the `2M` contains exactly 2,144,049 points, and the `33M` contains exactly 33,107,889 points.
>
> — [github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0…](https://github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0fcf546d2dc/docs/comparison.md)

> Notice that while startinpy is somewhat slower than Triangle and Delaunator-pdal, it is expected since, as explained above, it offers more convenience for the modelling of triangulated terrains, and its data structure is exposed.
>
> — [github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0…](https://github.com/hugoledoux/startinpy/blob/f10959695fd5e79c4abc0b5b2f9fe0fcf546d2dc/docs/comparison.md)

</details>

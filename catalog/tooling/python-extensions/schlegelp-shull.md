# shull (S-hull Delaunay triangulation and alpha shapes in Rust for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3 bindings behind an optional feature; robust predicates)` · `GPL-3.0-only` · 🟢 active

> S-hull Delaunay triangulation in Rust with a scipy.spatial.Delaunay-compatible API; about 10x faster than scipy for 2D alpha shapes and 4-5x in 3D in its own benchmark.

| | |
|---|---|
| **Beats** | scipy.spatial.Delaunay (Qhull) plus a NumPy circumradius filter; the alphashape package |
| **Claimed result** | 2D alpha shapes, shull vs scipy DIY: 1 000 pts 0.0002 s vs 0.002 s (12×); 20 000 0.005 s vs 0.046 s (10×); 100 000 0.028 s vs 0.30 s (11×); 1 000 000 0.42 s vs 4.4 s (10×). vs alphashape package: 400× (1 000), 290× (20 000). 3D: ~4–5× over scipy-DIY, ~50–75× over the package. vertex_neighbor_vertices ~2x faster than scipy's. |
| **Workload** | Delaunay triangulation plus circumradius filtering (alpha shape) of uniform random 2D and 3D points, 1,000 to 1,000,000 points, single-threaded |
| **Metric** | Wall-clock time (s) |
| **Hardware** | Apple-silicon laptop |
| **OS** | macOS |
| **Measured** | 2026-07-23 |
| **Last commit** | 2026-07-23 |
| **Platforms** | Wheels for Linux, macOS and Windows; Rust library |
| **Install** | pip install shull |
| **Links** | [repository](https://github.com/schlegelp/shull) · [documentation](https://pypi.org/project/shull/) · [benchmark](https://github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc94201/README.md) |

## Verdict

In the README's benchmark, shull's default sequential build gives 10-12x over scipy's Delaunay-plus-filter for 2D alpha shapes from 1,000 to 1,000,000 points (0.42 s vs 4.4 s at a million), and the README says the speedup tracks the Delaunay build itself; 3D is a smaller 4-5x. The 290-400x over the alphashape package is real but against a package that builds a shapely union per triangle. The figures come from a single unnamed Apple-silicon laptop.

**Why tier C:** First-party; the benchmark script (bench.py) is in the repository, but the machine is described only as an Apple-silicon laptop and no Python, SciPy or rustc versions are given.

## Use it when

- Triangulating or computing concave hulls of large 2D/3D point clouds from Python
- You want scipy's Delaunay attributes with deterministic duplicate handling

## Skip it when

- Higher-dimensional triangulations (only 2D and 3D)
- A GPL-3.0 dependency is a problem for your project
- You need Qhull options beyond the accepted subset

## How it is fast

2D uses Sinclair's sweep-hull (radial sweep plus edge flips) and 3D a lifted-paraboloid hull inserted in Morton order, both in native code with exact adaptive predicates only where needed, instead of Qhull's general-dimension convex hull; circumradii are computed in Rust on demand, and an opt-in parallel build adds 2.5-3.4x on large clouds.

## What it costs

- GPL-3.0 licence
- Binary wheel dependency

## Problems with the evidence

- Only the alpha-shape pipeline has a published table; the Delaunay-only speedup is stated as tracking it
- Uniform random points only; one unnamed Apple-silicon laptop

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Benchmark (Apple-silicon laptop, random uniform points, `python bench.py --alpha`) against the pure-scipy alternative (`scipy.spatial.Delaunay` + circumradius filter)
>
> — [github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc…](https://github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc94201/README.md)

> | 1 000 | 0.0002 s | 0.002 s | 12× | 0.064 s | 400× |
>
> — [github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc…](https://github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc94201/README.md)

> | 20 000 | 0.005 s | 0.046 s | 10× | 1.37 s | 290× |
>
> — [github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc…](https://github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc94201/README.md)

> | 100 000 | 0.028 s | 0.30 s | 11× | — | — |
>
> — [github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc…](https://github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc94201/README.md)

> | 1 000 000 | 0.42 s | 4.4 s | 10× | — | — |
>
> — [github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc…](https://github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc94201/README.md)

> The scipy-DIY speedup tracks the Delaunay speedup (shull only swaps in the fast build and native circumradii)
>
> — [github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc…](https://github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc94201/README.md)

> (~4–5× over scipy-DIY, ~50–75× over the package)
>
> — [github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc…](https://github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc94201/README.md)

> `vertex_neighbor_vertices` is built in Rust on first access (~2x faster than scipy's)
>
> — [github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc…](https://github.com/schlegelp/shull/blob/6eb6bb654b78a77c77f839292ac057abfcc94201/README.md)

</details>

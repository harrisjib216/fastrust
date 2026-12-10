# kiddo (k-d tree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Spatial indexes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> k-d tree for nearest-neighbour and radius queries; 1.2-2.7x faster queries than nabo and FNNTW in its author's suite, but slower to build on large trees.

| | |
|---|---|
| **Beats** | nabo 0.2.1 and FNNTW 0.2.3, the other Rust k-d trees in the author's comparison suite, all queried in parallel with rayon. Neither the kdtree crate nor rstar is measured; Kiddo v1, the author's 2021 fork of kdtree 0.6.0, is, but it runs its queries on one thread |
| **Claimed result** | 3D f64 points on a unit sphere, 1,000,000-point tree, 1000 queries per iteration spread over rayon: nearest one, Kiddo v5 immutable 49797 ns vs nabo 71992 ns vs FNNTW 80817 ns (Kiddo v3 immutable 44365 ns); nearest 100, 550944 ns vs 677894 ns vs 1473580 ns; building the tree, 161396329 ns vs 127138139 ns vs 128136234 ns; building a 10,000,000-point tree, Kiddo 4113521215 ns vs nabo 2429022684 ns. Kiddo v5 is 1.45x and 1.62x faster for nearest one, 1.23x and 2.67x for nearest 100, and 1.27x slower to build than nabo (1.69x at ten million points) (derived from page data). Kiddo v1 vs kdtree 0.6.0: up to 9x faster for nearest one, from charts. |
| **Workload** | kd-tree-comparison: trees of 100 to 10,000,000 random points on a unit sphere in 2, 3 and 4 dimensions, f32 and f64, bucket size 32; each iteration runs 1,000 queries (nearest 1, 10 or 100, within radius) with rayon's par_iter for Kiddo v2+, nabo and FNNTW, and sequentially for Kiddo v1 and the Python libraries. Construction is timed separately. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 5900X (12 cores, 24 threads), 32 GB DDR4-3600 |
| **Toolchain** | criterion 0.4 via cargo criterion; rustc version and flags not stated |
| **Measured** | 2024-12-04 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any Rust target; the simd feature needs nightly; multi-threaded construction and batch queries through rayon by default, which can be turned off for WASM and embedded targets |
| **Install** | cargo add kiddo |
| **Links** | [repository](https://github.com/sdd/kiddo) · [documentation](https://docs.rs/kiddo) · [benchmark](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json) |

## Verdict

Against the two other Rust k-d trees run the same way, Kiddo v5's immutable tree answers nearest-one queries on a million 3D points 1.45x faster than nabo and 1.62x faster than FNNTW, and nearest-100 queries 1.23x and 2.67x faster. It is slower to build at that size (1.27x slower than nabo, and 1.69x at ten million points). The suite's larger gaps, against Kiddo v1 and the Python libraries, compare single-threaded runs with rayon-parallel ones. The numbers are from December 2024, before the v6 rewrite, and use competitor versions that are several releases old.

**Why tier C:** The comparison suite and its raw criterion results are public and the CPU is stated, but no rustc version, flags or OS are given, and the suite builds Kiddo from a local path; first-party, with the author's disclosure.

## Use it when

- Many nearest-neighbour or radius queries against a set of 2D to 4D points that is built once, such as geospatial or astronomical catalogues
- You want an immutable tree you can serialize with rkyv and memory-map instead of rebuilding
- Queries dominate construction: Kiddo v5 queried 1.2-2.7x faster than nabo and FNNTW at a million points

## Skip it when

- The tree is rebuilt for nearly every query batch on millions of points, where construction was 1.27x to 1.69x slower than nabo
- You need rectangles, polygons or other non-point geometry, or envelope queries: an R-tree such as rstar or geo-index fits better
- Your points change constantly: the mutable tree does not rebalance, and the README suggests periodic rebuilds for heavy churn

## How it is fast

The immutable tree stores its points in leaf buckets (32 by default) and its stem nodes as a flat array of split values in Eytzinger order, or a cache-line-blocked van Emde Boas-style order, so a descent touches few cache lines and needs no pointers. Stems keep no bounding boxes: like nabo, it prunes with the distance from the current worst result to the most recent split planes, which keeps stems small enough to stay in cache. nearest_one avoids heap allocation, and an optional nightly simd feature scans leaves with hand-written SIMD and prefetch intrinsics.

## What it costs

- Immutable trees are fastest but can't change after construction; the mutable tree has fixed 32-point buckets and fails with UnsplittableBucket if more than 32 points share a split value
- Fixed dimensionality as a const generic; no generic geometry beyond points
- The fastest paths (simd) need nightly Rust, and v6 replaced the v5 module API, so upgrading means code changes

## Problems with the evidence

- Measured with Kiddo v5 and v3 in December 2024; Kiddo is now 6.3.2 with a new generic KdTree and query API, and the v6 competitor benchmarks in the repository have no published results.
- Competitor versions are old: nabo 0.2.1 (now 0.6.0) and FNNTW 0.2.3 (now 0.4.1).
- Kiddo v1 and the Python libraries run their 1,000 queries on one thread while Kiddo v2+, nabo and FNNTW use rayon on 24 hardware threads, so the large gaps against them are mostly threading.
- nabo's k-NN query returns a Vec even for one neighbour, while Kiddo's nearest_one doesn't allocate.
- The kdtree-crate comparison is from Kiddo v1 in 2021, shown only as charts; neither kdtree nor rstar appears in the current suite.
- The comparison suite and webapp are by Kiddo's author, and the webapp's data file differs slightly from the suite's (it carries other Kiddo v5 variants and no v5 construction times).
- An independent paper on RustKNN (arXiv 2610.16940, October 2026), whose authors wrote their own kd-tree and cover trees, ran kiddo 5.3.2's ImmutableKdTree on all-nearest-neighbour search and found it 9x faster than their kd-tree on 16-dimensional pendigits (7.8 vs 72 ms) but 2.9x slower on covtype and 2.0x slower on 784-dimensional MNIST (8.31M vs 4.09M ms), so kiddo's lead depends on the data, as the paper notes.

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-10</summary>

> The results of all the below benchmarks are viewable in an interactive webapp over at [https://sdd.github.io/kd-tree-comparison-webapp/](https://sdd.github.io/kd-tree-comparison-webapp/).
>
> — [github.com/sdd/kiddo/blob/48c7090fc0d93ff46a9fe42f6c76538cc0caaacd/…](https://github.com/sdd/kiddo/blob/48c7090fc0d93ff46a9fe42f6c76538cc0caaacd/README.md)

> (full disclosure: I'm the author of Kiddo)
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/Readme.md)

> * [FNNTW](https://crates.io/crates/fnntw) v0.2.3 * [nabo-rs](https://crates.io/crates/nabo) v0.2.1
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/Readme.md)

> * Processor: Ryzen 5900X (12/24 core) * Memory: 32Gb DDR4, 3600MHz
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/Readme.md)

> "id": "Query Nearest 1/Kiddo_v5_immutable_dynamic 3D f64/1000000", "mean": { "estimate": 49797.70079603059,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Query Nearest 1/nabo 3D f64/1000000", "mean": { "estimate": 71992.61541235427,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Query Nearest 1/FNNTW 3D f64/1000000", "mean": { "estimate": 80817.74136761941,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Query Nearest 1/Kiddo_v3_immutable 3D f64/1000000", "mean": { "estimate": 44365.813711060815,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Query Nearest 100/Kiddo_v5_immutable_dynamic 3D f64/1000000", "mean": { "estimate": 550944.521085334,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Query Nearest 100/nabo 3D f64/1000000", "mean": { "estimate": 677894.4856947968,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Query Nearest 100/FNNTW 3D f64/1000000", "mean": { "estimate": 1473580.4840483528,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Add to Empty Tree/Kiddo_v5_immutable_dynamic 3D f64/1000000", "mean": { "estimate": 161396329.08,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Add to Empty Tree/nabo 3D f64/1000000", "mean": { "estimate": 127138139.09,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Add to Empty Tree/FNNTW 3D f64/1000000", "mean": { "estimate": 128136234.94,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Add to Empty Tree/Kiddo_v5_immutable_dynamic 3D f64/10000000", "mean": { "estimate": 4113521215.06,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> "id": "Add to Empty Tree/nabo 3D f64/10000000", "mean": { "estimate": 2429022684.54,
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/all-benchmarks.json)

> query_points.par_iter().for_each(|point| { black_box(tree.knn(1, &point)); });
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/benches/nearest_one_nabo.rs)

> black_box(query_points.iter().for_each(|point| {
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/benches/nearest_one_kiddo_v1.rs)

> const QUERY_POINTS_PER_LOOP: usize = 1_000;
>
> — [github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f…](https://github.com/sdd/kd-tree-comparison/blob/2373ef398d3c59a63e55416e262f11dc7ad4f8bf/benches/nearest_one_kiddo_v5_immutable.rs)

> A fork of kdtree, with significant performance improvements and extra features.
>
> — [github.com/sdd/kiddo_v1/blob/e2cf5b0d4f3d06971d97671c95fb54e993cd05…](https://github.com/sdd/kiddo_v1/blob/e2cf5b0d4f3d06971d97671c95fb54e993cd058f/README.md)

> Kiddo's optimised `nearest_one()` method gives a huge performance advantage for single item queries, with up to 9x faster performance.
>
> — [github.com/sdd/kiddo_v1/blob/e2cf5b0d4f3d06971d97671c95fb54e993cd05…](https://github.com/sdd/kiddo_v1/blob/e2cf5b0d4f3d06971d97671c95fb54e993cd058f/README.md)

> For the cross-codebase column we used kiddo 5.3.2, an actively maintained independent Rust kd-tree crate
>
> — [arxiv.org/html/2610.16940v1](https://arxiv.org/html/2610.16940v1)

> faster on pendigits (7.8 vs. 72 ms) while being 2.9
>
> — [arxiv.org/html/2610.16940v1](https://arxiv.org/html/2610.16940v1)

> slower on mnist (8.31M vs. 4.09M ms): each wins on different data.
>
> — [arxiv.org/html/2610.16940v1](https://arxiv.org/html/2610.16940v1)

> Our kd-tree and kiddo implement the same algorithm, yet kiddo is 9
>
> — [arxiv.org/html/2610.16940v1](https://arxiv.org/html/2610.16940v1)

</details>

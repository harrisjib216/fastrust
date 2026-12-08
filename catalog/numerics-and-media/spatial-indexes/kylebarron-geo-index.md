# geo-index (packed static R-tree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Spatial indexes](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Packed, immutable 2D R-tree and k-d tree (a flatbush port); about 2x faster to build and 1.3x faster to search than rstar in its author's one benchmark.

| | |
|---|---|
| **Beats** | rstar 0.11 RTree::bulk_load and locate_in_envelope_intersecting on 2D f64 rectangles |
| **Claimed result** | Building the index: geo-index Hilbert 80.891 ms, STR 116.52 ms, f32 Hilbert 78.393 ms vs rstar bulk load 159.34 ms; one bounding-box search: 116.41 µs, STR 117.57 µs, f32 114.56 µs vs rstar 153.62 µs. The README sums this up as construction ~2x faster and search ~33% faster; Hilbert vs rstar is 1.97x for construction and 1.32x for search (derived from page data). With rayon, STR construction 72.099 ms. |
| **Workload** | Bounding boxes of the Utah building footprints from Microsoft's USBuildingFootprints, as 2D f64 rectangles: bulk construction of a packed R-tree with the default node size vs rstar's bulk_load of GeomWithData<Rectangle> values, then one envelope-intersection search over a box in the Salt Lake City area (-112.007, 40.634 to -111.921, 40.694) collected into a Vec. |
| **Metric** | time |
| **Toolchain** | cargo bench --bench rtree with criterion 0.5; rustc version and flags not stated; geo-index 0.1.1, rstar 0.11 |
| **Measured** | 2024-01-14 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Pure safe Rust, any target; also published as a Python package (geoindex-rs); indexes are binary-compatible with the flatbush and kdbush JavaScript libraries |
| **Install** | cargo add geo-index (feature rayon to parallelize STR sorting) |
| **Links** | [repository](https://github.com/kylebarron/geo-index) · [documentation](https://docs.rs/geo-index) · [benchmark](https://github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b879af8d918/README.md) |

## Verdict

In the author's one benchmark, building a Hilbert-sorted geo-index R-tree took 80.891 ms against 159.34 ms for rstar's bulk load, and a box search took 116.41 µs against 153.62 µs, which is the README's "~2x" and "~33%" as stated. The numbers are from January 2024 against rstar 0.11, with one query box and no hardware stated, and rstar's timed construction also clones its input vector.

**Why tier C:** The criterion benchmark is in the repository and the data comes from a public dataset with a download script, but no CPU, OS or rustc version is stated; first-party.

## Use it when

- A 2D set of boxes or points known up front and queried many times, such as spatial joins or map tiles
- You want to persist the index or share it zero-copy with Python or JavaScript (flatbush and kdbush layouts)
- Index build time matters: construction was about half of rstar's bulk load in the author's benchmark

## Skip it when

- You need to insert or remove items after building: the index is immutable
- Your data has more than two dimensions to index, or needs nearest-neighbour queries over geometries rather than boxes
- You need u64 or other coordinate types outside the JavaScript-compatible set

## How it is fast

It is a port of flatbush: all boxes are added up front, sorted once along a Hilbert curve (or by sort-tile-recursive), and packed into full nodes in a single contiguous buffer. Building is a sort and a linear pass with no node splitting or reinsertion, and searching walks a compact array with good memory locality instead of a pointer-based tree that rstar keeps balanced for later inserts and removals.

## What it costs

- Immutable: any change means rebuilding the whole index
- Two dimensions only, and queries return insertion indexes, so you keep your own collection of items
- Coordinate types limited to i8 through u32, f32 and f64 for compatibility with the JavaScript libraries

## Problems with the evidence

- One dataset and one query box, as the README says; the search returns whatever falls in that box, so the 1.32x may not hold for larger or smaller result sets.
- rstar's construction is timed on rect_vec.to_vec(), so cloning the input vector is counted against rstar but not geo-index.
- Measured in January 2024 with geo-index 0.1.1 and rstar 0.11; rstar 0.14.0 changed its locate_* iterators to test parent nodes before pushing them and added a parallel bulk load, and neither side has been remeasured.
- No CPU, OS or rustc version stated.
- The two are not equivalent structures: rstar supports insertion, removal and arbitrary RTreeObject geometries.

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> This is just _one_ benchmark; I recommend benchmarking with your own data, but this indicates construction is ~2x faster than `rstar` and search is ~33% faster.
>
> — [github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b…](https://github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b879af8d918/README.md)

> construction (geo-index, hilbert) time: [80.503 ms 80.891 ms 81.350 ms] construction (geo-index, STRTree) time: [115.60 ms 116.52 ms 117.64 ms]
>
> — [github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b…](https://github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b879af8d918/README.md)

> construction (geo-index f32) time: [78.292 ms 78.393 ms 78.514 ms] construction (rstar bulk) time: [158.48 ms 159.34 ms 160.29 ms]
>
> — [github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b…](https://github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b879af8d918/README.md)

> search (flatbush) time: [115.97 µs 116.41 µs 116.86 µs] search (flatbush STRTree) time: [115.85 µs 117.57 µs 118.95 µs] search (flatbush f32) time: [113.04 µs 114.56 µs 115.99 µs] search (rstar) time: [151.53 µs 153.62 µs 155.84 µs]
>
> — [github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b…](https://github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b879af8d918/README.md)

> construction (geo-index, STRTree) time: [71.825 ms 72.099 ms 72.382 ms]
>
> — [github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b…](https://github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b879af8d918/README.md)

> b.iter(|| construct_rstar(rect_vec.to_vec()))
>
> — [github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b…](https://github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b879af8d918/benches/rtree.rs)

> let (min_x, min_y, max_x, max_y) = (-112.007_493, 40.633_799, -111.920_964, 40.694_228);
>
> — [github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b…](https://github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b879af8d918/benches/rtree.rs)

> wget https://usbuildingdata.blob.core.windows.net/usbuildings-v2/Utah.geojson.zip
>
> — [github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b…](https://github.com/kylebarron/geo-index/blob/9471091aa130bba2e9a3d43af8607b879af8d918/benches/README.md)

> rstar = "0.11"
>
> — [github.com/kylebarron/geo-index/blob/76af53b88dccf0dab5634c10a7b41f…](https://github.com/kylebarron/geo-index/blob/76af53b88dccf0dab5634c10a7b41fea7dc15f39/Cargo.toml)

> criterion = { version = "0.5", features = ["html_reports"] }
>
> — [github.com/kylebarron/geo-index/blob/76af53b88dccf0dab5634c10a7b41f…](https://github.com/kylebarron/geo-index/blob/76af53b88dccf0dab5634c10a7b41fea7dc15f39/Cargo.toml)

> - `locate_*` iterators test parent nodes before pushing them onto their stack.
>
> — [github.com/georust/rstar/blob/c794d71ffdba17528f5a0a27e76ba17be08f7…](https://github.com/georust/rstar/blob/c794d71ffdba17528f5a0a27e76ba17be08f77c6/rstar/CHANGELOG.md)

</details>

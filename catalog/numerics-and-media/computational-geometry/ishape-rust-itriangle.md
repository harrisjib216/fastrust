# i_triangle (sweep-line polygon triangulation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Polygon clipping and triangulation](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> O(n log n) sweep-line triangulator; 11-49x faster than earcut.hpp on 16k-point polygons, slower than it below a few hundred points.

| | |
|---|---|
| **Beats** | mapbox's earcut.hpp 2.2.4 (C++) and the earcutr 0.5.0 Rust port for plain triangulation; Shewchuk's Triangle 1.6 (C) for constrained Delaunay |
| **Claimed result** | Microseconds per triangulation, i_triangle Monotone vs earcutr vs earcut.hpp: star of 16384 points 3846 vs 51688 vs 44017, of 1024 points 172 vs 259 vs 209, of 256 points 37.5 vs 29.1 vs 22.9; spiral of 16384 points 3080 vs 1812147 vs 43.4kk, of 256 points 26.7 vs 295 vs 306; star with one hole, 16384 points 1636 vs 102874 vs 80154; star with 8 holes, 16384 points 797 vs 273567 vs 12687. Earcut64 on an 8-point star: 0.3 vs 0.73 vs 0.42. Delaunay, i_triangle vs Triangle: star of 16384 points 4533 vs 16384, star with one hole 4093 vs 30704, star with 8 holes 1539 vs 13748. Against earcut.hpp that is 11.4x, 49x and 16x faster at 16,384 points and 1.6x slower at 256 (derived from page data). |
| **Workload** | Synthetic star-shaped polygons (optionally with one or eight star-shaped holes) and a spiral strip, from 8 to 16,384 points, triangulated without validation; small sizes repeat up to a few hundred times and report the mean. Raw mode compares i_triangle's monotone sweep (and its Earcut64 solver for at most 64 points) with the earcut ports; Delaunay mode compares i_triangle's Delaunay refinement with Triangle's constrained Delaunay triangulation. |
| **Metric** | time per triangulation (µs) |
| **Hardware** | 3 GHz 6-Core Intel Core i5, 40GB 2667 MHz DDR4 |
| **Toolchain** | cargo release profile (no overrides); C++ app built with CMake in Release mode, C++11; rustc and compiler versions not stated. i_triangle 0.36.3, earcutr 0.5.0, earcut.hpp 2.2.4, Triangle 1.6 |
| **Measured** | 2025-07-11 |
| **Last commit** | 2026-12-07 |
| **Platforms** | All Rust targets; no_std with alloc |
| **Install** | cargo add i_triangle |
| **Links** | [repository](https://github.com/iShape-Rust/iTriangle) · [documentation](https://docs.rs/i_triangle) · [benchmark](https://ishape-rust.github.io/iShape-js/triangle/performance/performance.html) |

## Verdict

Against earcut.hpp, which got the correct input in every test, the monotone sweep holds up for large polygons: 11x faster on a 16,384-point star, 49x with one hole, 16x with eight holes, and seconds against milliseconds on a spiral, earcut's worst case. Below a few hundred points earcut.hpp is faster than the monotone solver (22.9 vs 37.5 µs at 256 points), and only the 64-point Earcut64 mode beats it on tiny shapes. The "Earcut Rust" column is the slowest Rust port, and in the hole tests the Rust harness passed earcutr every ring flattened into one contour with no hole indices, so those cells time a different, self-intersecting polygon.

**Why tier A:** The Rust and C++ benchmark apps are public with release builds, and the CPU is stated; rustc and compiler versions are not, and the Rust app builds i_triangle from a local path rather than the 0.36.3 release named on the page. First-party.

## Use it when

- Polygons with thousands of points or many holes, where the monotone sweep was 11x to 49x faster than earcut.hpp
- Input may self-intersect or have degenerate edges: i_triangle resolves them before triangulating, where earcut gives no correctness guarantee
- You need Delaunay or refined meshes in pure Rust: it was 3.6x to 8.9x faster than Triangle at 16,384 points

## Skip it when

- Most polygons have a few dozen to a few hundred points, such as map-tile features: earcut.hpp and the georust earcut port were faster there
- You need earcut-identical output, for example to match mapbox renderers
- You already have clean polygons and use geo's TriangulateEarcut on geo 0.33+, whose earcut port measured faster than earcut.hpp on a map-tile corpus

## How it is fast

Contours are mapped onto an integer grid, cleaned of self-intersections with i_overlay, and split into monotone pieces by one sweep over vertices sorted by x; each piece is then triangulated in linear time, so the total is O(n log n). Ear clipping as in earcut tests candidate ears against nearby vertices and bridges holes into the outer ring one at a time, which degrades towards quadratic on long spirals and many-hole polygons. For single contours of up to 64 points a separate Earcut64 solver is used, and the Triangulator and output buffers are reused across calls.

## What it costs

- Coordinates are snapped to an integer grid (i32 by default for float input), so output points are rounded
- Pulls in i_overlay and its sorting crates for self-intersection handling
- Uses unsafe code in places
- Frequent breaking releases (0.36 to 0.52 in about 18 months)

## Problems with the evidence

- In the one-hole and eight-hole tests the Rust harness passes earcutr all rings flattened into one array with an empty hole-index list, so earcutr triangulates a single self-intersecting ring rather than the polygon with holes; the C++ harness passes earcut.hpp the rings separately, so only its column is comparable.
- earcutr 0.5.0 is an older port than georust/earcut, which geo switched to for speed in 0.33.0, and earcut.hpp 2.2.4 predates the earcut 3.x changes; neither current earcut was measured.
- First-party benchmark on synthetic star and spiral shapes; no real-world data such as building footprints or map tiles.
- The Triangulator and output are reused across repetitions while earcutr and earcut.hpp allocate on every call, which favours i_triangle at small sizes.
- Monotone triangulation produces different, often thinner triangles than ear clipping; the raw comparison is of speed, not mesh quality.
- Measured in mid-2025 with i_triangle 0.36.3; the crate is now 0.52 and the tables have not been rerun. No rustc, compiler or OS version stated.

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> **3 GHz 6-Core Intel Core i5, 40GB 2667 MHz DDR4**
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> All results are presented in microseconds (10⁻⁶ sec).
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> - **iTriangle (Earcut64, Rust)** v0.36.3 — raw triangulation, no holes, limited to ≤64 points, validation disabled
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> - **iTriangle (Monotone, Rust)** v0.36.3 — raw triangulation, validation disabled
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> - **MapBox (Earcut Rust)** v0.5.0 – Rust [port](https://crates.io/crates/earcutr) – raw triangulation, validation disabled
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> - **MapBox (Earcut C++)** v2.2.4 – C++ [official](https://github.com/mapbox/earcut.hpp) – raw triangulation, validation disabled
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> - **Triangle (Delaunay C)** v1.6
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> |8 | 0.3 |0.5 |0.73 |0.42 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> |256 | - |37.5 |29.1 |22.9 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> |1024 | - |172 |259 |209 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> |16384 | - |3846 |51688 |44017 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> |16384 |4533 |16384 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> |256 | - |26.7 | 295 |306 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> |16384 | - |3080 | 1812147 |43.4kk |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> |16384 |1636 |102874 |80154 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> |16384 |4093 |30704 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> |16384 |797 |273567 |12687 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> |16384 |1539 |13748 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/triangle/performance/performance.md)

> let triangulation = black_box(earcutr::earcut(&points, &[], 2)).unwrap();
>
> — [github.com/iShape-Rust/iTriangle/blob/ebaecfd286a01c52888ab147d60cf…](https://github.com/iShape-Rust/iTriangle/blob/ebaecfd286a01c52888ab147d60cf1ec80d9e274/performance/rust_app/src/test/runner.rs)

> pub(crate) fn points(count: usize) -> Vec<f32> { Self::star(count) .into_iter() .flatten() .flat_map(|p| p) .collect() }
>
> — [github.com/iShape-Rust/iTriangle/blob/ebaecfd286a01c52888ab147d60cf…](https://github.com/iShape-Rust/iTriangle/blob/ebaecfd286a01c52888ab147d60cf1ec80d9e274/performance/rust_app/src/test/test_3_star_with_8_holes.rs)

> let mut triangulation = Triangulation::with_capacity(test.count);
>
> — [github.com/iShape-Rust/iTriangle/blob/ebaecfd286a01c52888ab147d60cf…](https://github.com/iShape-Rust/iTriangle/blob/ebaecfd286a01c52888ab147d60cf1ec80d9e274/performance/rust_app/src/test/runner.rs)

> i_triangle = { path = "../../iTriangle" } earcutr = "0.5.0"
>
> — [github.com/iShape-Rust/iTriangle/blob/ebaecfd286a01c52888ab147d60cf…](https://github.com/iShape-Rust/iTriangle/blob/ebaecfd286a01c52888ab147d60cf1ec80d9e274/performance/rust_app/Cargo.toml)

> vector<uint32_t> result = mapbox::earcut<uint32_t>(shape);
>
> — [github.com/iShape-Rust/cpp_triangle_performance_app/blob/e06e9b9cc4…](https://github.com/iShape-Rust/cpp_triangle_performance_app/blob/e06e9b9cc41aa781066513113d6f395a7260f54c/cpp_app/src/test/runner.cpp)

> cmake -DCMAKE_BUILD_TYPE=Release ..
>
> — [github.com/iShape-Rust/cpp_triangle_performance_app/blob/e06e9b9cc4…](https://github.com/iShape-Rust/cpp_triangle_performance_app/blob/e06e9b9cc41aa781066513113d6f395a7260f54c/cpp_app/build.sh)

> - **Sweep-line Triangulation** - Fast polygon triangulation with `O(n log n)` complexity.
>
> — [github.com/iShape-Rust/iTriangle/blob/60f89768c57bfefc6ddb8be39a06e…](https://github.com/iShape-Rust/iTriangle/blob/60f89768c57bfefc6ddb8be39a06ef0bf7db5ee7/iTriangle/README.md)

> - Replace `earcutr` crate with the faster `earcut` crate.
>
> — [github.com/georust/geo/blob/6c8c203ad636b551d4c00661c7d710be4372fc7…](https://github.com/georust/geo/blob/6c8c203ad636b551d4c00661c7d710be4372fc77/geo/CHANGES.md)

</details>

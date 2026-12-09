# Polygon clipping and triangulation

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** geo's algorithms, or Clipper2/earcut.hpp through bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**d3_geo_voronoi_rs (spherical Delaunay/Voronoi, port of d3-geo-voronoi)**](martinfrances107-rust-d3-geo-voronoi.md) | Rust port of d3-geo-voronoi whose WebAssembly demo rendered the 600-point spherical Delaunay workload in 8.165 ms against 16 ms for the JavaScript original. | C | ✅ Holds up |
| [**simplify-polyline (Douglas-Peucker and radial-distance simplification)**](kade-robertson-simplify-polyline.md) | Rust port of simplify-js (radial distance plus Douglas-Peucker); 2.7x to 3.4x faster than the JavaScript original on the README's eight cases. | C | ✅ Holds up |
| [**mslicer (open-source MSLA resin printer slicer)**](connorslade-mslicer.md) | An open-source resin-printer slicer that slices test models in well under a second to a few seconds, where vendor slicers take tens of seconds to minutes. | D | ✅ Holds up |
| [**earcut (Rust port of mapbox/earcut)**](georust-earcut.md) | Port of mapbox/earcut that reuses its buffers; 1.35-5.4x faster than earcutr and 1.13x faster than earcut.hpp on map tiles, slower on some large outlines. | A | 🟡 Holds up in part |
| [**i_overlay (polygon boolean operations)**](ishape-rust-ioverlay.md) | Integer-grid polygon boolean engine behind geo's BooleanOps; 6-80x faster than Clipper2 on million-edge inputs, level or slower on small ones. | A | 🟡 Holds up in part |
| [**i_triangle (sweep-line polygon triangulation)**](ishape-rust-itriangle.md) | O(n log n) sweep-line triangulator; 11-49x faster than earcut.hpp on 16k-point polygons, slower than it below a few hundred points. | A | 🟡 Holds up in part |
| [**polystrata (2D polygon Boolean operations, Rust and WebAssembly)**](pboyer-polystrata.md) | Float64 polygon clipping that beats clipper2-js on large polygons (up to 3x) and loses to it on small degenerate cases, measured in Node.js. | C | 🟡 Holds up in part |
| [**spade (Delaunay and constrained Delaunay triangulations)**](stoeoef-spade.md) | Robust 2D Delaunay and constrained Delaunay triangulations; its author's benchmark shows a 10% edge over the cdt crate on a large constrained dataset and a slight loss on small point sets. | C | 🟡 Holds up in part |
| [**startinpy (2.5D Delaunay triangulation for terrains, Rust core startin)**](hugoledoux-startinpy.md) | Rust-backed Python 2.5D terrain triangulator; 16x faster than SciPy on 33M lidar points, but Triangle (C) beat it at every size tested, by 2.4x to nearly 10x. | C | 🟡 Holds up in part |
| [**binary-greedy-meshing (voxel chunk meshing, against block-mesh-rs)**](inspirateur-binary-greedy-meshing.md) | Bitmask greedy mesher for 62^3 voxel chunks: ~100 µs with caller-kept masks, ~700 µs without; the 30x vs block-mesh-rs is anecdotal. | D | 🟡 Holds up in part |

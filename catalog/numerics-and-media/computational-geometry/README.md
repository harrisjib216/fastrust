# Polygon clipping and triangulation

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** geo's algorithms, or Clipper2/earcut.hpp through bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**simplify-polyline (Douglas-Peucker and radial-distance simplification)**](kade-robertson-simplify-polyline.md) | Rust port of simplify-js (radial distance plus Douglas-Peucker); 2.7x to 3.4x faster than the JavaScript original on the README's eight cases. | C | ✅ Holds up |
| [**earcut (Rust port of mapbox/earcut)**](georust-earcut.md) | Port of mapbox/earcut that reuses its buffers; 1.35-5.4x faster than earcutr and 1.13x faster than earcut.hpp on map tiles, slower on some large outlines. | A | 🟡 Holds up in part |
| [**i_overlay (polygon boolean operations)**](ishape-rust-ioverlay.md) | Integer-grid polygon boolean engine behind geo's BooleanOps; 6-80x faster than Clipper2 on million-edge inputs, level or slower on small ones. | A | 🟡 Holds up in part |
| [**i_triangle (sweep-line polygon triangulation)**](ishape-rust-itriangle.md) | O(n log n) sweep-line triangulator; 11-49x faster than earcut.hpp on 16k-point polygons, slower than it below a few hundred points. | A | 🟡 Holds up in part |
| [**spade (Delaunay and constrained Delaunay triangulations)**](stoeoef-spade.md) | Robust 2D Delaunay and constrained Delaunay triangulations; its author's benchmark shows a 10% edge over the cdt crate on a large constrained dataset and a slight loss on small point sets. | C | 🟡 Holds up in part |

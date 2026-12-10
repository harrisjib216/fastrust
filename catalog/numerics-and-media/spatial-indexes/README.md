# Spatial indexes

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** The kdtree crate or rstar.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fastquadtree (Rust quadtree for Python with a pyqtree drop-in shim)**](elan456-fastquadtree.md) | A Rust point and rectangle quadtree for Python, about 10x faster than pyqtree through its own API or a drop-in pyqtree shim, and about 40x with NumPy output. | A | ✅ Holds up |
| [**fast_hilbert (2D Hilbert curve mapping)**](becheran-fast-hilbert.md) | 2D Hilbert-curve encode/decode with a 512-byte lookup table that is about 3x faster than hilbert_curve on a full grid and up to 17x faster on small coordinates. | B | ✅ Holds up |
| [**geo-index (packed static R-tree)**](kylebarron-geo-index.md) | Packed, immutable 2D R-tree and k-d tree (a flatbush port); about 2x faster to build and 1.3x faster to search than rstar in its author's one benchmark. | C | ✅ Holds up |
| [**RustKNN (cover trees for exact k-nearest-neighbor search)**](crowdstrike-rustknn.md) | Rust cover-tree k-NN from a NeurIPS 2026 study; beats mlpack throughout and the C++ reference 1.6-3.7x on the largest sets, but a kd-tree (kiddo) is 50x faster at 32 dimensions. | A | 🟡 Holds up in part |
| [**bosque (parallel in-place 3D k-d tree)**](cavemanloverboy-bosque.md) | In-place, metadata-free 3D k-d tree; 13.5 ms to build and run 1M 1-NN queries vs 55 ms for nabo-rs and 69 ms for SciPy, but kiddo v2 and the kdtree crate were not compared. | C | 🟡 Holds up in part |
| [**FNNTW (Fastest Nearest Neighbor in the West)**](cavemanloverboy-fnntw.md) | Parallel-build kd-tree for kNN that beat 2022 kiddo 34 ms to 110 ms on its benchmark; kiddo v5 now answers queries faster. | C | 🟡 Holds up in part |
| [**fux_kdtree (k-d tree, against CGAL)**](fulara-kdtree-rust.md) | Static k-d tree whose 2016 harness builds about 3x faster than CGAL's, with lookups slower on small trees and faster on large ones. | C | 🟡 Holds up in part |
| [**kiddo (k-d tree)**](sdd-kiddo.md) | k-d tree for nearest-neighbour and radius queries; 1.2-2.7x faster queries than nabo and FNNTW in its author's suite, but slower to build on large trees. | C | 🟡 Holds up in part |
| [**rtbvh (ray-tracing BVH)**](meirbon-rtbvh.md) | SAH/binned BVH with 4-wide MBVH and ray packets, 1.4x to 5.8x faster than bvh 0.5 on a teapot, partly because bvh 0.5 was run without closest-hit culling. | C | 🟡 Holds up in part |
| [**Constraint Theory Python (snap 2D vectors to exact Pythagorean points, PyPI: constraint-theory)**](superinstance-constraint-theory-python.md) | A Rust unit-circle snapping library whose flat '20x faster than scipy KDTree' table is approximate and has no benchmark code behind it. | D | ❌ Doesn't hold up |

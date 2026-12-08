# Spatial indexes

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** The kdtree crate or rstar.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**geo-index (packed static R-tree)**](kylebarron-geo-index.md) | Packed, immutable 2D R-tree and k-d tree (a flatbush port); about 2x faster to build and 1.3x faster to search than rstar in its author's one benchmark. | C | ✅ Holds up |
| [**kiddo (k-d tree)**](sdd-kiddo.md) | k-d tree for nearest-neighbour and radius queries; 1.2-2.7x faster queries than nabo and FNNTW in its author's suite, but slower to build on large trees. | C | 🟡 Holds up in part |

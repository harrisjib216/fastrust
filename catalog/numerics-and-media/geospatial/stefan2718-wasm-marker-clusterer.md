# wasm-marker-clusterer (Rust/WebAssembly map-marker clustering, against MarkerClustererPlus)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `LGPL-3.0-only` · 🔴 abandoned

> A Rust/Wasm marker clusterer whose README cut its claim from 5-15x to 10-50% over MarkerClustererPlus; its chart shows 1.52x.

| | |
|---|---|
| **Beats** | MarkerClustererPlus, the Google Maps JavaScript utility library for grid-based marker clustering |
| **Claimed result** | README now: '10-50% faster than the Javascript implementation' (earlier README: '5x-15x times faster'); the current chart's line fits are only in the image |
| **Workload** | Clustering up to 10,000 latitude/longitude markers into grid clusters at a zoom level, timed per cluster in the browser demo |
| **Metric** | clustering time per cluster against new markers clustered per cluster (line of best fit) |
| **Toolchain** | wasm-pack, run in a Web Worker; browser not stated |
| **Measured** | 2020-10-15 |
| **Last commit** | 2020-10-15 |
| **Platforms** | Browsers (WebAssembly in a Web Worker, loaded with webpack's worker-plugin) |
| **Install** | npm install wasm-marker-clusterer worker-plugin |
| **Links** | [repository](https://github.com/stefan2718/wasm-marker-clusterer) · [documentation](https://www.npmjs.com/package/wasm-marker-clusterer) · [benchmark](https://github.com/stefan2718/wasm-marker-clusterer/blob/137139b0375e7176c69ffb567e7b14b6d7ab499b/README.md) |

## Verdict

Until October 2020 the README claimed '5x-15x times faster'; the author then cut it to '10-50% faster' in the same commit that removed an extra contains() call, and the current graph's fitted slopes give 1.52x per new marker per cluster. The image's alt text still says 8x. The only numbers are in that chart, and the baseline library has since been superseded by @googlemaps/markerclusterer.

**Why tier D:** Numbers only in a chart image from the author's demo page; no hardware, browser or date beyond the commit.

## Use it when

- You want clustering off the main thread and independent of Google Maps

## Skip it when

- You want large speedups: supercluster's hierarchical index (used by @googlemaps/markerclusterer) avoids the O(n x c) grid algorithm altogether

## How it is fast

The same O(markers x clusters) grid clustering as MarkerClustererPlus, compiled to WebAssembly and run in a Web Worker, so the main thread stays free; the speed gain is modest because the algorithm, not the language, dominates.

## What it costs

- Requires webpack's worker-plugin to load; LGPL-3.0 licence

## Problems with the evidence

- Headline cut from 5x-15x to 10-50% after a fix; alt text still says 8x
- Chart-only numbers from the author's demo, no browser or machine
- MarkerClustererPlus is deprecated in favour of @googlemaps/markerclusterer

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> **10-50% faster than the Javascript implementation.**
>
> — [github.com/stefan2718/wasm-marker-clusterer/blob/137139b0375e7176c6…](https://github.com/stefan2718/wasm-marker-clusterer/blob/137139b0375e7176c69ffb567e7b14b6d7ab499b/README.md)

> !Graph showing 8x speedup for wasm-marker-clusterer compared to javascript MarkerClustererPlus
>
> — [github.com/stefan2718/wasm-marker-clusterer/blob/137139b0375e7176c6…](https://github.com/stefan2718/wasm-marker-clusterer/blob/137139b0375e7176c69ffb567e7b14b6d7ab499b/README.md)

> **5x-15x times faster than the Javascript implementation.**
>
> — [github.com/stefan2718/wasm-marker-clusterer/blob/517602da2bba4da58f…](https://github.com/stefan2718/wasm-marker-clusterer/blob/517602da2bba4da58f7cf1190b842578ae8c327a/README.md)

> The clustering algorithm has a complexity of `O(n*c)` where `n` is number of markers, and `c` is the number of clusters.
>
> — [github.com/stefan2718/wasm-marker-clusterer/blob/137139b0375e7176c6…](https://github.com/stefan2718/wasm-marker-clusterer/blob/137139b0375e7176c69ffb567e7b14b6d7ab499b/README.md)

</details>

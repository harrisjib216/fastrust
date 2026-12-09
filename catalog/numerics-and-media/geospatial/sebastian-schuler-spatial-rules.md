# spatial-rules (Rust spatial rules engine for Node/Bun, WASM and Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (geo, rstar) with Node/Bun native addon, WebAssembly and PyO3 bindings` · `MIT OR Apache-2.0` · 🟢 active

> A Rust spatial rules engine that evaluates geometry batches about 8-60x faster than turf.js (2.8x faster than an rbush+turf hand-rolled index), while Shapely/GEOS stays faster in Python.

| | |
|---|---|
| **Beats** | turf.js (pure-JavaScript geometry with JSTS relate), the default JavaScript geo library; Shapely 2.x/GEOS for the Python binding |
| **Claimed result** | README vs turf.js: 1,000 candidates × 30 rules 1.11 s vs 18.5 ms (~60×); 300 rules naive scan 5.2 s vs 5.6 ms (~940×); rbush index + turf 15.7 ms vs 5.6 ms (~2.8×); 20,000 rules 61.8 ms vs 5.6 ms (11×); full HTTP query 182 ms vs 22.3 ms (~8×); 5,000 candidates on real country boundaries 14.4 s vs 1.9 s (~7.6×). Versus Shapely/GEOS core batch ~3 ms vs ~13 ms (Shapely ~4.5×). |
| **Workload** | Batch query of candidate GeoJSON footprints against an R*-tree-indexed ruleset (parse, spatial predicate, where filter, result mask) on a deterministic seeded dataset of country-scale MultiPolygons, plus a 258-country real-boundary set (546k vertices). |
| **Metric** | time per batch |
| **Measured** | 2026-09 |
| **Last commit** | 2026-09-17 |
| **Platforms** | Node.js and Bun (native addon), Deno/browsers/edge (WASM), Python |
| **Install** | npm install spatial-rules |
| **Links** | [repository](https://github.com/sebastian-schuler/spatial-rules) · [documentation](https://www.npmjs.com/package/spatial-rules) · [benchmark](https://github.com/sebastian-schuler/spatial-rules/blob/d9c9f2fde5400523f2fae7e20614bb525a471106/README.md) |

## Verdict

Against turf.js doing the same check, with matched counts asserted equal, the addon took 18.5 ms vs 1.11 s for 1,000 candidates against 30 rules (~60x) and 1.9 s vs 14.4 s on real country boundaries (~7.6x); against the strongest hand-written JavaScript (rbush index + turf) the gap shrinks to ~2.8x, and turf wins tiny queries. The README also reports that Shapely/GEOS beats the engine (~4.5x on the core batch), so the claim is scoped to JavaScript and holds as stated.

**Why tier C:** First-party; benchmark code and a deterministic seeded dataset are in the repository and methodology is documented in detail, but the README does not state the CPU, and runtime versions are given only for some runs.

## Use it when

- You match many candidate geometries against a fixed set of zones or rules in JavaScript
- Rulesets are large (hundreds to tens of thousands of polygons)

## Skip it when

- Your queries are tiny (a few candidates), where the ~5 ms per-call parse and FFI floor loses to turf
- You are in Python: Shapely/GEOS was faster in the project's own measurements

## How it is fast

Each rule's geometry is prepared once per ruleset and reused across all candidates and requests (about 31x on its own), and rules are indexed in an R*-tree, so cost stays flat as rules grow; turf's JSTS relate rebuilds geometry graphs per pair in JavaScript.

## What it costs

- Native addon or WASM instead of pure JavaScript
- Per-call GeoJSON parse and boundary cost

## Problems with the evidence

- CPU not stated in the README
- Synthetic seeded dataset for most rows; one real-boundary row

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | 1,000 candidates × 30 rules (core batch) | 1.11 s | 18.5 ms | **~60×** | | 300 rules × 1,000 candidates, naive scan | 5.2 s | 5.6 ms | **~940×** | | 300 rules, strongest JS answer (rbush index + turf) | 15.7 ms | 5.6 ms | ~2.8× | | 1,000 candidates × 20,000 rules | 61.8 ms | 5.6 ms | 11× | | Full query over HTTP (`where` + exclusions) | 182 ms | 22.3 ms | ~8× | | 5,000 candidates, real country b…
>
> — [github.com/sebastian-schuler/spatial-rules/blob/d9c9f2fde5400523f2f…](https://github.com/sebastian-schuler/spatial-rules/blob/d9c9f2fde5400523f2fae7e20614bb525a471106/README.md)

> | 1,000 candidates × 30 rules (core batch) | ~3 ms | ~13 ms | **Shapely ~4.5×** |
>
> — [github.com/sebastian-schuler/spatial-rules/blob/d9c9f2fde5400523f2f…](https://github.com/sebastian-schuler/spatial-rules/blob/d9c9f2fde5400523f2fae7e20614bb525a471106/README.md)

> Turf only comes out ahead on a tiny query: 20 candidates clustered on one country, where its bbox fast-reject beats the addon's ~5 ms per-call floor (parse + FFI).
>
> — [github.com/sebastian-schuler/spatial-rules/blob/d9c9f2fde5400523f2f…](https://github.com/sebastian-schuler/spatial-rules/blob/d9c9f2fde5400523f2fae7e20614bb525a471106/README.md)

> Across real data (258 countries, 546k vertices) per-query cost is independent of rule complexity for the same reason.
>
> — [github.com/sebastian-schuler/spatial-rules/blob/d9c9f2fde5400523f2f…](https://github.com/sebastian-schuler/spatial-rules/blob/d9c9f2fde5400523f2fae7e20614bb525a471106/README.md)

> that work across every footprint and every request — a ~31× speedup on its own
>
> — [github.com/sebastian-schuler/spatial-rules/blob/d9c9f2fde5400523f2f…](https://github.com/sebastian-schuler/spatial-rules/blob/d9c9f2fde5400523f2fae7e20614bb525a471106/docs/benchmarks.md)

</details>

# d3_geo_voronoi_rs (spherical Delaunay/Voronoi, port of d3-geo-voronoi)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Polygon clipping and triangulation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of d3-geo-voronoi whose WebAssembly demo rendered the 600-point spherical Delaunay workload in 8.165 ms against 16 ms for the JavaScript original.

| | |
|---|---|
| **Beats** | d3-geo-voronoi, the JavaScript library it ports, running its own sphereCanvas benchmark page |
| **Claimed result** | JavaScript renders 600 points in 16ms; the Rust/WebAssembly version takes 8.165ms ("a factor 1.95 speedup"), and renders 1220 points in 16ms ("An increase of just under 2") |
| **Workload** | Ported d3-geo-voronoi sphereCanvas demo: computing the spherical Delaunay mesh of random points and drawing it to a canvas each frame, tuned for 60 frames per second |
| **Metric** | time per frame (ms) and points per 16 ms frame |
| **Toolchain** | wasm-pack build of the benchmark crate (release profile, LTO); browser not stated |
| **Measured** | 2023-08 |
| **Last commit** | 2026-01-03 |
| **Platforms** | Any Rust target; demo built for wasm32 with wasm-pack |
| **Install** | cargo add d3_geo_voronoi_rs |
| **Links** | [repository](https://github.com/martinfrances107/rust_d3_geo_voronoi) · [documentation](https://docs.rs/d3_geo_voronoi_rs) · [benchmark](https://github.com/martinfrances107/rust_d3_geo_voronoi/blob/1505d1b6ae53c321695877007c9d66b9b58ab4db/README.md) |

## Verdict

The single published measurement supports the claim as stated: on the ported demo page the WebAssembly build drew the 600-point workload in 8.165 ms against 16 ms for JavaScript (1.95x) and fitted 1220 points into a 16 ms frame. It is one hand-tuned frame-time reading, not a repeated benchmark.

**Why tier C:** First-party; both demo pages are public (the Rust one is in the repository), but the result is a single frame-time reading with no browser, CPU, OS or d3-geo-voronoi version stated.

## Use it when

- You already render d3-geo maps from Rust/WebAssembly and need spherical Voronoi or Delaunay meshes
- You need the d3-geo-voronoi API from native Rust code

## Skip it when

- You need f32 geometry (the README says cells break with f32)
- You rely on the hull of difficult polygons, which has a known failing test

## How it is fast

Compiled, statically typed f64 geometry with no garbage collector, built on Rust ports of d3-geo and d3-delaunay, so each frame avoids the JavaScript object allocations and GC pauses of the original.

## What it costs

- A WebAssembly bundle and build step instead of a plain JavaScript import
- Not fully feature-complete (contours not yet ported)

## Problems with the evidence

- One frame-time reading per side, hand-tuned to 60 fps, with no browser, hardware or JavaScript library version
- The demo frame includes canvas drawing as well as the Voronoi computation
- Measured in August 2023

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> A) When I tune the benchmark for 60ps, I find the javascript can render 600 points in 16ms. The rust version performs the same workload in 8.165ms. ( a factor 1.95 speedup).
>
> — [github.com/martinfrances107/rust_d3_geo_voronoi/blob/1505d1b6ae53c3…](https://github.com/martinfrances107/rust_d3_geo_voronoi/blob/1505d1b6ae53c321695877007c9d66b9b58ab4db/README.md)

> B) When I increase the number of points given to the RUST version to render, I find I can render 1220 in 16ms. An increase of just under 2.
>
> — [github.com/martinfrances107/rust_d3_geo_voronoi/blob/1505d1b6ae53c3…](https://github.com/martinfrances107/rust_d3_geo_voronoi/blob/1505d1b6ae53c321695877007c9d66b9b58ab4db/README.md)

> The original javascript library has a benchmark in the form of web page which records the number of frames displayed per second. For comparison the benchmark has been ported.
>
> — [github.com/martinfrances107/rust_d3_geo_voronoi/blob/1505d1b6ae53c3…](https://github.com/martinfrances107/rust_d3_geo_voronoi/blob/1505d1b6ae53c321695877007c9d66b9b58ab4db/README.md)

</details>

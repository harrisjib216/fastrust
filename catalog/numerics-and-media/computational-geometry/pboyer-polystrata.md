# polystrata (2D polygon Boolean operations, Rust and WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Polygon clipping and triangulation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (WebAssembly for JavaScript)` · `MIT` · 🟢 active

> Float64 polygon clipping that beats clipper2-js on large polygons (up to 3x) and loses to it on small degenerate cases, measured in Node.js.

| | |
|---|---|
| **Beats** | clipper2-js 1.2.4 (a JavaScript port of Clipper2) and other JavaScript clipping libraries (polygon-clipping 0.15.7, polybool, martinez, manifold-3d CrossSection), all on Node.js |
| **Claimed result** | Up to 3.0x faster than clipper2-js (0.8x–3.0x across the suite), 4.7x–8.6x faster than polygon-clipping; Star N = 2048: 159 vs 52 op/s; bowties: 215,604 vs 279,815 op/s (clipper2-js faster) |
| **Workload** | union, intersect, difference and xor on 11 synthetic workloads (gears, perforated plates, stars of 64 to 2,048 vertices, degenerate cases, a 120-pair fuzz suite), including producing JS output |
| **Metric** | operations per second |
| **Toolchain** | Node.js (version not stated); Rust compiled to WebAssembly |
| **Last commit** | 2026-10-28 |
| **Platforms** | Any Rust target; browsers and Node.js through WebAssembly |
| **Install** | cargo add polystrata (npm install polystrata) |
| **Links** | [repository](https://github.com/pboyer/polystrata) · [documentation](https://docs.rs/polystrata) · [benchmark](https://github.com/pboyer/polystrata/blob/494f1ae8d896ae0c1330c07a3b8b21ad907c68f4/README.md) |

## Verdict

In the README's Node.js suite polystrata (as WebAssembly) is fastest on 7 of 11 workloads, up to about 3x clipper2-js on large star polygons (159 against 52 op/s at 2,048 vertices), but clipper2-js is faster on the other four (279,815 against 215,604 op/s on bowties; 16,182 against 15,371 on the 25-hole plate). The comparison is WebAssembly against JavaScript ports; native Clipper2 or Rust's geo boolean ops are not measured, and no machine or Node version is given.

**Why tier C:** First-party; the benchmark suite is public (npm run bench) but the hardware and Node.js version are not stated.

## Use it when

- JavaScript or Rust code clipping large or messy polygons in float coordinates, where robustness to self-intersection matters

## Skip it when

- Small polygons, where clipper2-js was faster in four of the eleven workloads
- Native Rust or C++ code already using Clipper2, which was not compared

## How it is fast

Normalizes coordinates, merges vertices and splits edges with 1D sort-and-sweep passes to a topological fixed point, builds a half-edge arrangement in flat CSR buffers, and classifies faces by winding number with a BFS over the dual graph.

## What it costs

- ~72 KB gzipped bundle including the WebAssembly

## Problems with the evidence

- No hardware or Node.js version
- Compared with JavaScript ports, not native Clipper2 or geo
- First-party, published October 2026; the repository carries AI-agent instruction files

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> - **Up to 3.0x faster than `clipper2-js`** on intersection-heavy workloads (0.8x–3.0x across the suite) and **4.7x–8.6x faster than `polygon-clipping`**
>
> — [github.com/pboyer/polystrata/blob/494f1ae8d896ae0c1330c07a3b8b21ad9…](https://github.com/pboyer/polystrata/blob/494f1ae8d896ae0c1330c07a3b8b21ad907c68f4/README.md)

> | **Star Scaling (N = 2048)** | 2,048 | **159 op/s** (PASS) | 56 op/s (PASS) | 52 op/s (PASS) | 21 op/s (PASS) | 23 op/s (PASS) | 58 op/s (FAIL) |
>
> — [github.com/pboyer/polystrata/blob/494f1ae8d896ae0c1330c07a3b8b21ad9…](https://github.com/pboyer/polystrata/blob/494f1ae8d896ae0c1330c07a3b8b21ad907c68f4/README.md)

> | **Bowties & Pinch Corners** | 12 | 215,604 op/s (PASS) | 153,666 op/s (PASS) | **279,815 op/s** (PASS) |
>
> — [github.com/pboyer/polystrata/blob/494f1ae8d896ae0c1330c07a3b8b21ad9…](https://github.com/pboyer/polystrata/blob/494f1ae8d896ae0c1330c07a3b8b21ad907c68f4/README.md)

> | **Swiss-Cheese 25-Hole Plate** | 224 | 15,371 op/s (PASS) | 9,715 op/s (PASS) | **16,182 op/s** (PASS) |
>
> — [github.com/pboyer/polystrata/blob/494f1ae8d896ae0c1330c07a3b8b21ad9…](https://github.com/pboyer/polystrata/blob/494f1ae8d896ae0c1330c07a3b8b21ad907c68f4/README.md)

> Measured across all 4 Boolean operations (`union`, `intersect`, `difference`, `xor`) on Node.js; each timing includes producing JS output
>
> — [github.com/pboyer/polystrata/blob/494f1ae8d896ae0c1330c07a3b8b21ad9…](https://github.com/pboyer/polystrata/blob/494f1ae8d896ae0c1330c07a3b8b21ad907c68f4/README.md)

</details>

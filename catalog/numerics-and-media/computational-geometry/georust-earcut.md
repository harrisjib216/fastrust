# earcut (Rust port of mapbox/earcut)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Polygon clipping and triangulation](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Port of mapbox/earcut that reuses its buffers; 1.35-5.4x faster than earcutr and 1.13x faster than earcut.hpp on map tiles, slower on some large outlines.

| | |
|---|---|
| **Beats** | earcutr 0.4.3 (the Rust earcut port geo used until 0.33.0) and mapbox's earcut.hpp (C++), the reference native port |
| **Claimed result** | README for 0.4.12 (MacBook Pro M4 Pro, public APIs: Rust reuses buffers, C++ allocates per call), earcut.hpp vs earcut Rust f64: building 189 ns vs 95.5 ns, degenerate 93.9 ns vs 23.8 ns, water 135 µs vs 138 µs, water4 34.4 µs vs 36.9 µs, water_huge3 18.1 ms vs 10.8 ms, MVT corpus 212 ms vs 175 ms. Same run with C++ also reusing its buffers, median ns, C++ vs Rust: MVT corpus 194773584.0 vs 171818792.0, holes_1024 plate 17240233.777778 vs 1649883.703297, water 129019.882212 vs 133726.345052; that is 1.13x faster, 10.4x faster and 1.04x slower (derived from page data). Against earcutr 0.4.3 on a MacBook Pro M1 Pro (April 2026 README), earcut.hpp / earcut-rs 0.4.7 / earcutr: building 351 / 158 / 604 ns, water 423 / 394.8 / 801.3 µs, water_huge 7.240 / 7.459 / 10.90 ms, water_huge2 15.86 / 16.57 / 22.35 ms, degenerate 154 / 38 / 206 ns; earcut-rs is 1.35x (water_huge2) to 5.4x (degenerate) faster than earcutr across the table (derived from page data). |
| **Workload** | Triangulating mapbox/earcut's test fixtures (building outlines, degenerate cases, the water outlines with hundreds of holes up to water_huge3), synthetic square plates with 64, 256 and 1,024 diamond holes, and a corpus of 119,680 polygons from map vector tiles. Inputs are prebuilt; each case runs in 3 processes of 11 samples after a 500 ms warm-up, reporting the median of process medians. |
| **Metric** | time per triangulation (median) |
| **Hardware** | Apple M4 Pro (MacBook Pro) for the November 2026 run; Apple M1 Pro (MacBook Pro) for the earcutr comparison |
| **OS** | macOS (arm64-apple-darwin25.3.0) |
| **Toolchain** | rustc 1.98.1, release profile with opt-level=3, codegen-units=1, lto=fat, panic=abort; earcut.hpp built with Apple clang 21.0.0 at -std=c++17 -O3 -DNDEBUG -ffp-contract=off; no target-cpu or -march flags. The earcutr table states no toolchain. |
| **Measured** | 2026-11-01 |
| **Last commit** | 2026-11-02 |
| **Platforms** | All Rust targets; no_std (needs alloc); edition 2024 |
| **Install** | cargo add earcut (or use geo 0.33+, whose TriangulateEarcut is built on it) |
| **Links** | [repository](https://github.com/georust/earcut) · [documentation](https://docs.rs/earcut) · [benchmark](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/README.md) |

## Verdict

Against earcutr the lead is clear: 1.35x to 5.4x on the same fixtures in the April 2026 table, which is why geo 0.33.0 switched to it. Against earcut.hpp the README's table times Rust reusing its buffers while C++ allocates on every call; in the same November 2026 run with C++ also reusing buffers, Rust is 1.13x faster on a 119,680-polygon map-tile corpus, about 10x faster on a plate with 1,024 holes (a hole-bridging change earcut.hpp lacks), and 3% to 10% slower on the water and water4 outlines. The maintainers mark the run provisional because power conditions were not recorded.

**Why tier A:** The Rust/C++ harness, its build flags and raw samples are in the repository, and the results file records the CPU, rustc 1.98.1, Apple clang 21 and both release profiles; first-party, run on a laptop whose power source was not recorded.

## Use it when

- You triangulate many polygons, such as map tiles or building footprints, and can keep one Earcut instance and output vector across calls
- You use earcutr directly: earcut was 1.35x to 5.4x faster on the same fixtures
- Polygons have many holes: hole bridging in 0.4.12 was about 10x faster than earcut.hpp at 1,024 holes

## Skip it when

- You already call geo's TriangulateEarcut on geo 0.33 or later: it uses this crate
- Your inputs are large single outlines like the water fixtures, where earcut.hpp was 3% to 10% faster even with buffer reuse
- You need guaranteed-valid triangulations of self-intersecting input: earcut does not guarantee correctness on bad data, so clean it first (for example with i_overlay) or use a constrained Delaunay triangulator

## How it is fast

It runs earcut's algorithm (ear clipping over a doubly linked ring, with z-order hashing to find points inside a candidate ear) on nodes stored in a Vec and addressed by index, and keeps that node storage, the z-order sort buffer and the output index vector in a reusable Earcut instance, so repeated calls allocate nothing. 0.4.12 adds slice inputs, specialized ear-clipping loops and a faster hole-bridging search, which is where the 10x on the 1,024-hole plate comes from. earcutr also keeps nodes in a Vec but follows an older earcut release and allocates per call.

## What it costs

- Uses unsafe code for unchecked node access in the linked-ring hot paths
- Triangulations can differ from earcutr's and from older geo releases for the same input
- The fast path needs you to keep an Earcut instance and output buffer around; the one-shot API allocates like any other port
- The integer EarcutI32 variant uses exact predicates but can be slower than the f64 version, as the README notes

## Problems with the evidence

- The README table compares Rust reusing its buffers with earcut.hpp allocating and freeing on every call, which inflates small-polygon gaps: degenerate is 93.9 vs 23.8 ns there but about 32.7 vs 23.9 ns when C++ also reuses its buffers.
- The maintainers mark the November 2026 run provisional: the laptop's power source during measurement was not recorded, and the Rust side was measured from an uncommitted working tree identified by source hashes.
- The holes_1024 result reflects an algorithmic change to hole bridging in this port, not a language difference; earcut.hpp keeps upstream's approach.
- The earcutr column was measured once (it is identical in the February 2025 and April 2026 READMEs) against earcutr 0.4.3, which follows an older earcut; earcutr 0.5.0 has since been released and was not measured.
- The README numbers have moved a lot between releases as both ports synced with upstream earcut 3.x (water_huge for earcut.hpp went from 6.674 ms to 834 µs between the May and November 2026 tables, on different machines), so compare only within one table.
- Single machine family (Apple silicon); no x86 results.

## Evidence

<details>
<summary>37 quotes from the sources, checked 2026-12-08</summary>

> Time per iteration (smaller is better). Measured on a MacBook Pro (M4 Pro).
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/README.md)

> | building | 189 ns | 95.5 ns |
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/README.md)

> | degenerate | 93.9 ns | 23.8 ns |
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/README.md)

> | water | 135 µs | 138 µs |
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/README.md)

> | water4 | 34.4 µs | 36.9 µs |
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/README.md)

> | water_huge3 | 18.1 ms | 10.8 ms |
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/README.md)

> | MVT corpus | 212 ms | 175 ms |
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/README.md)

> Public APIs: Rust reuses buffers; C++ allocates per call.
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/README.md)

> Also provides `earcut::int::EarcutI32` for integer coordinates with exact integer predicates, but it can be slower than the float-based `Earcut` on modern CPUs.
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/README.md)

> "date": "2026-11-01", "machine": "Apple M4 Pro", "rustc": "rustc 1.98.1 (48a229cea 2026-09-01)
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.json)

> "cpp_flags": [ "-std=c++17", "-O3", "-DNDEBUG", "-ffp-contract=off" ], "rust_profile": "release: opt-level=3, codegen-units=1, lto=fat, panic=abort"
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.json)

> "cpp_once": "public mapbox::earcut<uint32_t>, fresh instance and output per call; allocation and destruction included"
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.json)

> "measurement_status": "provisional: power conditions were not recorded during measurement"
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.json)

> "rust_working_tree_modified": true,
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.json)

> Each sample reuses an independent warmed workspace;
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.internal-reuse.json)

> "MVT_corpus": { "f64": { "median_ns": 171818792.0,
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.internal-reuse.json)

> "cpp_reuse": { "median_ns": 194773584.0,
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.internal-reuse.json)

> "holes_1024": { "f64": { "median_ns": 1649883.703297,
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.internal-reuse.json)

> "cpp_reuse": { "median_ns": 17240233.777778,
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.internal-reuse.json)

> "water": { "cpp_reuse": { "median_ns": 129019.882212,
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.internal-reuse.json)

> "median_ns": 133726.345052,
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.internal-reuse.json)

> "degenerate": { "f64": { "median_ns": 23.940203,
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.internal-reuse.json)

> "median_ns": 32.733577,
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/results-m4-pro.internal-reuse.json)

> assert_eq!(polygons.len(), 119_680);
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/benches/compare_hpp/main.rs)

> - Faster hole bridging and specialized ear-clipping loops.
>
> — [github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32…](https://github.com/georust/earcut/blob/a26280d9858108c16441248194a8e43f1c32be12/CHANGELOG.md)

> Measured on a MacBook Pro (M1 Pro).
>
> — [github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb48182085…](https://github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb481820858803/README.md)

> | Polygon | earcut.hpp | earcut-rs (0.4.7) | earcutr (0.4.3) |
>
> — [github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb48182085…](https://github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb481820858803/README.md)

> | building | 351 ns/i | 158 ns/i | 604 ns/i |
>
> — [github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb48182085…](https://github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb481820858803/README.md)

> | water | 423 µs/i | 394.8 µs/i | 801.3 µs/i |
>
> — [github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb48182085…](https://github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb481820858803/README.md)

> | water_huge | 7.240 ms/i | 7.459 ms/i | 10.90 ms/i |
>
> — [github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb48182085…](https://github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb481820858803/README.md)

> | water_huge2 | 15.86 ms/i | 16.57 ms/i | 22.35 ms/i |
>
> — [github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb48182085…](https://github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb481820858803/README.md)

> | degenerate | 154 ns/i | 38 ns/i | 206 ns/i |
>
> — [github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb48182085…](https://github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb481820858803/README.md)

> Note: earcutr 0.4.3 is not based on the latest mapbox/earcut release.
>
> — [github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb48182085…](https://github.com/georust/earcut/blob/f77cb962f6f88d796ff10be8dabb481820858803/README.md)

> | building | 397 ns/i | 180 ns/i | 604 ns/i |
>
> — [github.com/georust/earcut/blob/bbe952ecd4143608ed73ac8f7e5b2eedf7d9…](https://github.com/georust/earcut/blob/bbe952ecd4143608ed73ac8f7e5b2eedf7d96741/README.md)

> | water_huge | 6.674 ms/i | 7.059 ms/i |
>
> — [github.com/georust/earcut/blob/fffa65f0e5cefd15c84df560da6ece59b217…](https://github.com/georust/earcut/blob/fffa65f0e5cefd15c84df560da6ece59b217d761/README.md)

> - Replace `earcutr` crate with the faster `earcut` crate.
>
> — [github.com/georust/geo/blob/6c8c203ad636b551d4c00661c7d710be4372fc7…](https://github.com/georust/geo/blob/6c8c203ad636b551d4c00661c7d710be4372fc77/geo/CHANGES.md)

> ## 0.33.0 - 2026-4-15
>
> — [github.com/georust/geo/blob/6c8c203ad636b551d4c00661c7d710be4372fc7…](https://github.com/georust/geo/blob/6c8c203ad636b551d4c00661c7d710be4372fc77/geo/CHANGES.md)

</details>

# i_overlay (polygon boolean operations)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Polygon clipping and triangulation](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Integer-grid polygon boolean engine behind geo's BooleanOps; 6-80x faster than Clipper2 on million-edge inputs, level or slower on small ones.

| | |
|---|---|
| **Beats** | Clipper2 1.4.0 (C++), the reference polygon clipper and what the clipper2 crate wraps; also Boost.Geometry 1.86 |
| **Claimed result** | Seconds per operation, i_overlay Rust single-threaded vs Clipper2: checkerboard XOR of 8384513 squares 38.639666 vs 644.337867, of 481 squares 0.001117 vs 0.001017; lines-net intersection at 4096 squares 7.514548 vs 45.934461, at 64 squares 0.001013 vs 0.000749; spiral union at 1048576 3.188509 vs 259.866180, at 1024 0.003572 vs 0.002941; windows difference at 8388608 15.476744 vs 265.387333; nested squares XOR at 65536 4.031631 vs 3502.233611. That is 16.7x, 6.1x, 81x and 17x faster at the largest sizes, and 1.10x, 1.35x and 1.21x slower at the small sizes listed (derived from page data). Multithreaded i_overlay: 33.742216 s for the 8384513-square checkerboard. |
| **Workload** | Six synthetic layouts of integer-coordinate squares and rings, each with growing counts: a checkerboard of overlapping squares (XOR), non-overlapping squares, a net of crossing strips (intersection), a spiral (union), window frames (difference) and nested squares (XOR), all with the non-zero fill rule. Small cases repeat many times and report the mean. |
| **Metric** | time per boolean operation (seconds) |
| **Hardware** | 3 GHz 6-Core Intel Core i5, 40GB 2667 MHz DDR4 |
| **Toolchain** | Rust release profile with opt-level = 3, lto = false, codegen-units = 1; Clipper2 and Boost built with CMake in Release mode; rustc and compiler versions not stated. i_overlay 1.9.0 (Rust), Clipper2 1.4.0, Boost 1.86.0 |
| **Measured** | 2024-11 |
| **Last commit** | 2026-12-07 |
| **Platforms** | All Rust targets; no_std with alloc; MSRV 1.88; optional rayon multithreading (allow_multithreading feature) |
| **Install** | cargo add i_overlay (or use geo's BooleanOps, which is built on it) |
| **Links** | [repository](https://github.com/iShape-Rust/iOverlay) · [documentation](https://docs.rs/i_overlay) · [benchmark](https://ishape-rust.github.io/iShape-js/overlay/performance/performance.html) |

## Verdict

In the author's November 2024 run, i_overlay 1.9.0 beats Clipper2 1.4.0 by 6x to 80x once inputs reach hundreds of thousands to millions of edges, and Boost.Geometry by far more. At small and medium sizes the two are level and Clipper2 is often ahead (1.2x to 1.6x faster on the lines-net and spiral tests up to about a thousand shapes). The numbers are first-party, two years old against i_overlay 9.x today, and partly reflect Clipper2's superlinear growth on a few synthetic layouts, such as 3502 s against 4 s for 65,536 nested squares.

**Why tier A:** The benchmark apps for Rust, Clipper2 and Boost are public, the release profiles (opt-level 3, codegen-units 1; CMake Release) are in the repository and the CPU is stated; rustc and C++ compiler versions are not. First-party.

## Use it when

- Boolean operations on large polygon sets (hundreds of thousands to millions of edges), such as GIS overlays or CAD layers, where it was 6x to 80x faster than Clipper2
- You want a pure-Rust, no_std polygon clipper with offsetting and integer or float APIs instead of C++ bindings
- Deeply nested or heavily overlapping contours, where Clipper2's time grew superlinearly in the author's tests

## Skip it when

- You already call geo's BooleanOps or Buffer: they run on i_overlay
- Your operations are small (a few hundred edges) and you already use Clipper2: it was level or up to 1.6x faster there
- You need output identical to Clipper2's, for example to match an existing C++ or C# pipeline: clipper2-rust ports Clipper2 itself

## How it is fast

Float input is mapped onto an integer grid, so intersection tests and orientation predicates are exact integer arithmetic with no epsilon handling. All edges from both operands are split at their crossings in one sweep over sorted segments, and the split fragments are assembled into a graph from which the result contours are extracted according to the fill rule and operation. Sorting uses the author's key-sort crate, and the optional rayon feature parallelizes it for large inputs. Clipper2's Vatti scanline also sweeps once, but its run time grew much faster than i_overlay's on these layouts as the shape count rose.

## What it costs

- Coordinates are snapped to an integer grid, so float results are rounded to its resolution
- Uses unsafe code in places
- Results are not vertex-for-vertex identical to Clipper2 or GEOS, and geo's changelog warns that output vertex placement changes between i_overlay releases
- Major versions have changed the API often (1.x to 9.x in two years)

## Problems with the evidence

- First-party benchmark on synthetic grids of squares; no real-world GIS or CAD data.
- Measured in November 2024 with i_overlay 1.9.0 and Clipper2 1.4.0; i_overlay is now 9.2 and Clipper2 has had further releases, and the tables have not been rerun.
- Several of the largest gaps come from layouts where Clipper2's time grows much faster than linearly (nested squares, spiral), which ordinary inputs may not trigger.
- Each size is a mean over repeated runs with no variance reported; the largest sizes run once.
- Clipper2's BooleanOp wrapper allocates its result every call; the Rust app also built a new Overlay per iteration in the 2024 code, so allocation is counted on both sides, but it now reuses one Overlay.
- No rustc, compiler or OS version stated.

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> All tests were run on a machine with the following specifications: 3 GHz 6-Core Intel Core i5, 40GB 2667 MHz DDR4
>
> — [ishape-rust.github.io/iShape-js/overlay/performance/performance.html](https://ishape-rust.github.io/iShape-js/overlay/performance/performance.html)

> - **iOverlay(Rust)** v1.9.0 (multithreading on/off)
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/overlay/performance/performance.md)

> - **Clipper2(C++)** v1.4.0 - **Boost(C++)** v1.86.0
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/overlay/performance/performance.md)

> All results are presented in seconds.
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/overlay/performance/performance.md)

> | 481 | 0.004105 | 0.001117 | 0.001117 | 0.001017 | 0.060791 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/overlay/performance/performance.md)

> | 8384513 | 78.719305 | 38.639666 | 33.742216 | 644.337867 | ---- |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/overlay/performance/performance.md)

> | 64 | 0.004994 | 0.001013 | 0.001016 | 0.000749 | 0.055749 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/overlay/performance/performance.md)

> | 4096 | 20.190101 | 7.514548 | 7.696920 | 45.934461 | ---- |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/overlay/performance/performance.md)

> | 1024 | 0.006174 | 0.003572 | 0.003560 | 0.002941 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/overlay/performance/performance.md)

> | 1048576 | 8.254108 | 3.188509 | 3.232834 | 259.866180 |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/overlay/performance/performance.md)

> | 8388608 | 30.833973 | 15.476744 | 12.058687 | 265.387333 | ---- |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/overlay/performance/performance.md)

> | 65536 | 10.368794 | 4.031631 | 2.197493 | 3502.233611 | ---- |
>
> — [github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60…](https://github.com/iShape-Rust/iShape-js/blob/4981da10590b3ac022f49007cdc60575b6895629/docs-gen/src/overlay/performance/performance.md)

> [profile.release] opt-level = 3 lto = false codegen-units = 1
>
> — [github.com/iShape-Rust/iOverlayPerformance/blob/8cd94170ec3d6304a37…](https://github.com/iShape-Rust/iOverlayPerformance/blob/8cd94170ec3d6304a3734eba57bcfd8ce57d477d/iOverlayAppRust/Cargo.toml)

> let _ = Overlay::with_contours(&subj_paths, &clip_paths)
>
> — [github.com/iShape-Rust/iOverlayPerformance/blob/8cd94170ec3d6304a37…](https://github.com/iShape-Rust/iOverlayPerformance/blob/8cd94170ec3d6304a3734eba57bcfd8ce57d477d/iOverlayAppRust/src/test/test_0_checkerboard.rs)

> cmake -DCMAKE_BUILD_TYPE=Release ..
>
> — [github.com/iShape-Rust/iOverlayPerformance/blob/8cd94170ec3d6304a37…](https://github.com/iShape-Rust/iOverlayPerformance/blob/8cd94170ec3d6304a3734eba57bcfd8ce57d477d/ClipperApp/build.sh)

> Paths64 solution = BooleanOp(clipType, FillRule::NonZero, subj, clip);
>
> — [github.com/iShape-Rust/iOverlayPerformance/blob/8cd94170ec3d6304a37…](https://github.com/iShape-Rust/iOverlayPerformance/blob/8cd94170ec3d6304a3734eba57bcfd8ce57d477d/ClipperApp/test_0_checkerboard.cpp)

> CheckerboardTest::run(n, ClipType::Xor);
>
> — [github.com/iShape-Rust/iOverlayPerformance/blob/8cd94170ec3d6304a37…](https://github.com/iShape-Rust/iOverlayPerformance/blob/8cd94170ec3d6304a3734eba57bcfd8ce57d477d/ClipperApp/main.cpp)

> LinesNetTest::run(n, ClipType::Intersection);
>
> — [github.com/iShape-Rust/iOverlayPerformance/blob/8cd94170ec3d6304a37…](https://github.com/iShape-Rust/iOverlayPerformance/blob/8cd94170ec3d6304a3734eba57bcfd8ce57d477d/ClipperApp/main.cpp)

> iOverlay powers polygon boolean operations in [geo](https://github.com/georust/geo).
>
> — [github.com/iShape-Rust/iOverlay/blob/6866c219de9659494ad4ff52b7b810…](https://github.com/iShape-Rust/iOverlay/blob/6866c219de9659494ad4ff52b7b810aecc125517/iOverlay/README.md)

> - Buffer and boolean operation outputs may differ slightly in vertex placement from previous releases.
>
> — [github.com/georust/geo/blob/6c8c203ad636b551d4c00661c7d710be4372fc7…](https://github.com/georust/geo/blob/6c8c203ad636b551d4c00661c7d710be4372fc77/geo/CHANGES.md)

</details>

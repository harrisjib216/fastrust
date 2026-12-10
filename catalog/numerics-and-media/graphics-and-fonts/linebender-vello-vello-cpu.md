# Vello CPU (sparse-strips 2D renderer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Linebender's CPU 2D renderer; about 3-5x faster than Cairo and 3-8x faster than tiny-skia single-threaded in the Blend2D benchmark, more with threads.

| | |
|---|---|
| **Beats** | Cairo 1.18 (image surface) through bindings, single-threaded; tiny-skia as the pure-Rust alternative |
| **Claimed result** | README: 'Performance benchmarks can be found [here](https://laurenzv.github.io/vello_chart/), As can be seen, Vello CPU achieves compelling performance on both, aarch64 and x86 platforms.' Blend2D harness, 2026-11-24, render calls per ms at 256x256, single-threaded: i9-14900K, FillWorld Vello CPU 9.23 vs Cairo 1.49 vs tiny-skia 2.15 (6.2x and 4.3x faster), FillRectA 60.4 vs 43.3 (1.39x faster), StrokeRectA 61.6 vs 369 (6.0x slower), Vello CPU with 8 threads FillWorld 36.8 (24.7x Cairo) (ratios derived from page data). Apple M1 Pro, FillWorld Vello CPU 14.9 vs Cairo 2.18 vs Skia 3.48 (6.8x and 4.3x faster), FillRectA 126 vs 52.5 (2.4x faster) (ratios derived from page data). Geometric mean over the 145 tests Cairo also runs, Vello CPU single-threaded vs Cairo across sizes 8x8 to 256x256, 2.85x to 3.91x on x86 and 3.80x to 5.31x on the M1 Pro, vs tiny-skia 2.91x to 4.83x and 3.26x to 8.34x, vs Skia on the M1 Pro 1.62x to 3.75x over 174 tests, Vello CPU with 8 threads vs Cairo 7.28x to 13.87x on x86, Blend2D single-threaded vs Vello CPU 1.49x to 1.78x (derived from page data) |
| **Workload** | Blend2D's bl_bench: 29 fill and stroke shapes (aligned, unaligned and rotated rectangles, rounded rectangles, triangles, 10-, 20- and 40-vertex polygons, and the Butterfly, Fish, Dragon and World paths) in solid, linear, radial and nearest or bilinear pattern styles at 8x8 to 256x256 pixels, SrcOver on a 512x600 PRGB32 surface; render calls per millisecond. |
| **Metric** | render calls per millisecond (higher is better) |
| **Hardware** | Intel Core i9-14900K; Apple M1 Pro |
| **OS** | Windows (x86); macOS (ARM) |
| **Toolchain** | Cairo 1.18.2 (Windows) and 1.18.6 (macOS), Blend2D 0.21.3; Vello CPU and tiny-skia versions, rustc and flags not stated |
| **Measured** | 2026-11-24 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; runtime-detected SIMD (fearless_simd) on x86_64 and aarch64, wasm32 simd128; optional multithreading feature; no_std with libm |
| **Install** | cargo add vello_cpu |
| **Links** | [repository](https://github.com/linebender/vello) · [documentation](https://docs.rs/vello_cpu) · [benchmark](https://laurenzv.github.io/vello_chart/) |

## Verdict

In the November 2026 run of the Blend2D benchmark, single-threaded Vello CPU beats Cairo 1.18 in 129 to 141 of 145 tests, with a geometric mean of 2.9x to 3.9x on an i9-14900K and 3.8x to 5.3x on an M1 Pro, and beats tiny-skia by 2.9x to 8.3x. With 8 threads the lead over single-threaded Cairo grows to 7x to 14x. It is still slower than Cairo on axis-aligned stroked rectangles and pixel-aligned pattern fills, and Blend2D is 1.5x to 1.8x faster than it.

**Why tier B:** Partly independent. The Cairo numbers are first-party, from Vello CPU's author running the public Blend2D harness with his own backends, with CPUs and OSes stated but versions and build flags not recorded. The tiny-skia comparison has been rerun by the competing 2D-Engine project, single-threaded on an i7-8700K, with vello_cpu 0.4 2.8x to 3.6x faster on three shape scenes, inside the 2.9x to 4.8x range of the first-party x86 run.

## Use it when

- You need pure-Rust 2D vector rendering on the CPU and draw complex paths, strokes or gradients, where it led Cairo and tiny-skia by the widest margins.
- You can use several cores per frame: with 8 threads it ran 7x to 14x faster than single-threaded Cairo on x86.

## Skip it when

- Your scene is mostly axis-aligned stroked rectangles or pixel-aligned image blits, where Cairo was up to 6x faster.
- You need filter graphs or filters in multi-threaded mode, which the README says are not supported and will panic.
- You can link Blend2D, which was faster still in the same run.

## How it is fast

Paths are flattened and rasterized into sparse strips: runs of anti-aliased coverage only where an edge crosses a 4-pixel-high tile row, with the solid spans between them filled directly. Fine rasterization and compositing then run over those strips with SIMD kernels selected at runtime, in a u8 pipeline by default, and the multithreading feature splits the work across threads.

## What it costs

- Pre-1.0 (0.5.0) with an API the README calls still suboptimal; glyph caching and some features are experimental.
- Multithreading pulls in rayon and is a separate feature.
- Larger dependency tree than tiny-skia (kurbo, peniko, fearless_simd, and glifo for text).

## Problems with the evidence

- The benchmark was run and published by Vello CPU's author, and the Vello CPU and tiny-skia versions and Rust build flags are not recorded in the data.
- Cairo ran on Windows for the x86 numbers; Cairo's SIMD paths may differ from a Linux build.
- Skia was only measured on the M1 Pro, and the backends for Vello CPU and tiny-skia live in a fork of blend2d-apps, not upstream.
- Synthetic shape-throughput tests; text rendering and full-scene workloads are not measured.
- The authors of the competing 2D-Engine renderer timed vello_cpu 0.4 against tiny-skia 0.11 in 2026 (one thread, i7-8700K, 1920x1080 scenes): level on one full-surface rectangle and 2.8x to 3.6x faster on 960 rounded rectangles, 256 circles and 192 stroked rings (derived from page data); Cairo was not in that comparison.

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-10</summary>

> Performance benchmarks can be found [here](https://laurenzv.github.io/vello_chart/), As can be seen, Vello CPU achieves compelling performance on both, aarch64 and x86 platforms.
>
> — [github.com/linebender/vello/blob/a31d1448f3788c3b802fc4530e35e02a8a…](https://github.com/linebender/vello/blob/a31d1448f3788c3b802fc4530e35e02a8aa2eabc/vello_cpu/README.md)

> Complex filter graphs are currently not supported at all and will panic. In   multi-threaded mode, even simple filters are currently unsupported.
>
> — [github.com/linebender/vello/blob/a31d1448f3788c3b802fc4530e35e02a8a…](https://github.com/linebender/vello/blob/a31d1448f3788c3b802fc4530e35e02a8aa2eabc/vello_cpu/README.md)

> "updated": "2026-11-24"
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> "os":"windows"
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> "brand":"Intel(R) Core(TM) i9-14900K"
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> "sizes":["8x8","16x16","32x32","64x64","128x128","256x256"]
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> "name":"vello-cpu ST", "records":[ {"test":"FillRectA", "compOp":"SrcOver", "style":"Solid","rcpms":[2414,1819,950,446,186,60.4]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> "name":"Cairo", "version":"1.18.2", "records":[ {"test":"FillRectA", "compOp":"SrcOver", "style":"Solid","rcpms":[1647,1444,986,466,156,43.3]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> {"test":"FillWorld", "compOp":"SrcOver", "style":"Solid","rcpms":[19.7,19.4,17.9,15.4,12.7,9.23]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> {"test":"FillWorld", "compOp":"SrcOver", "style":"Solid","rcpms":[12.7,9.97,7.05,4.72,2.85,1.49]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> {"test":"FillWorld", "compOp":"SrcOver", "style":"Solid","rcpms":[23.3,12.6,8.26,5.16,3.45,2.15]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> {"test":"FillWorld", "compOp":"SrcOver", "style":"Solid","rcpms":[71.1,71.0,67.8,71.2,49.8,36.8]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> {"test":"StrokeRectA", "compOp":"SrcOver", "style":"Solid","rcpms":[716,543,355,214,121,61.6]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> {"test":"StrokeRectA", "compOp":"SrcOver", "style":"Solid","rcpms":[1142,1064,939,762,563,369]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> "name": "Apple M1 Pro",
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/manifest.json)

> "name":"vello-cpu ST", "records":[ {"test":"FillRectA", "compOp":"SrcOver", "style":"Solid","rcpms":[5125,3256,1834,671,319,126]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/arm/2026-11-24.json)

> "name":"Cairo", "version":"1.18.6", "records":[ {"test":"FillRectA", "compOp":"SrcOver", "style":"Solid","rcpms":[3399,1979,1272,535,171,52.5]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/arm/2026-11-24.json)

> {"test":"FillWorld", "compOp":"SrcOver", "style":"Solid","rcpms":[39.3,34.6,32.2,27.1,21.0,14.9]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/arm/2026-11-24.json)

> {"test":"FillWorld", "compOp":"SrcOver", "style":"Solid","rcpms":[17.4,14.2,10.0,6.61,3.76,2.18]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/arm/2026-11-24.json)

> {"test":"FillWorld", "compOp":"SrcOver", "style":"Solid","rcpms":[55.8,30.2,13.6,8.99,5.84,3.48]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/arm/2026-11-24.json)

> This chart was generated using the Blend2D benchmark harness.
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/index.html)

> message("-- [blend2d-apps] adding support for vello-cpu")
>
> — [github.com/LaurenzV/blend2d-apps/blob/d9117a3d0ef64be6a2f7664ee0b63…](https://github.com/LaurenzV/blend2d-apps/blob/d9117a3d0ef64be6a2f7664ee0b63383e045d6a3/CMakeLists.txt)

> Median ms per frame at 1920×1080, one thread, i7-8700K:
>
> — [github.com/Open-Tech-Foundation/2D-Engine/blob/fec7219610e2931c65c0…](https://github.com/Open-Tech-Foundation/2D-Engine/blob/fec7219610e2931c65c0a3913da8061a31121a74/README.md)

> | Scene | **2D-Engine** | tiny-skia 0.11 | vello_cpu 0.4 |
>
> — [github.com/Open-Tech-Foundation/2D-Engine/blob/fec7219610e2931c65c0…](https://github.com/Open-Tech-Foundation/2D-Engine/blob/fec7219610e2931c65c0a3913da8061a31121a74/README.md)

> | One full-surface rect | 2.3 | 0.53 | 0.53 |
>
> — [github.com/Open-Tech-Foundation/2D-Engine/blob/fec7219610e2931c65c0…](https://github.com/Open-Tech-Foundation/2D-Engine/blob/fec7219610e2931c65c0a3913da8061a31121a74/README.md)

> | 960 rounded rects | 42.4 | 8.6 | 3.1 |
>
> — [github.com/Open-Tech-Foundation/2D-Engine/blob/fec7219610e2931c65c0…](https://github.com/Open-Tech-Foundation/2D-Engine/blob/fec7219610e2931c65c0a3913da8061a31121a74/README.md)

> | 256 circles | 64.5 | 13.2 | 3.7 |
>
> — [github.com/Open-Tech-Foundation/2D-Engine/blob/fec7219610e2931c65c0…](https://github.com/Open-Tech-Foundation/2D-Engine/blob/fec7219610e2931c65c0a3913da8061a31121a74/README.md)

> | 192 stroked rings | 42.5 | 12.3 | 3.6 |
>
> — [github.com/Open-Tech-Foundation/2D-Engine/blob/fec7219610e2931c65c0…](https://github.com/Open-Tech-Foundation/2D-Engine/blob/fec7219610e2931c65c0a3913da8061a31121a74/README.md)

</details>

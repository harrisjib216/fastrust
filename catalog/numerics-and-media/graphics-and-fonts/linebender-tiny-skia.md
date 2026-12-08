# tiny-skia (CPU 2D rasterizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Pure-Rust port of a Skia subset; beats Cairo on gradients, filtered patterns and hairlines but loses on rectangles and blending, and is level with Cairo overall.

| | |
|---|---|
| **Beats** | Cairo 1.16 through bindings in the author's 2021-2022 runs; Cairo 1.18 in the 2026 Blend2D-harness run |
| **Claimed result** | README: 'Currently, `tiny-skia` is 20-100% slower than Skia on x86-64 and about 100-300% slower on ARM. Which is still faster than [cairo] and [raqote] in many cases.' tiny-skia's x86 run, ns per operation, tiny-skia SSE2 vs Cairo: linear two-stop gradient 1922451 vs 2455481, bicubic pattern 26177309 vs 162408109, bilinear pattern 7936619 vs 17396620, anti-aliased hairline 3225440 vs 13508248, spiral 1780929 vs 3428583 (1.28x, 6.20x, 2.19x, 4.19x, 1.93x faster); slower on anti-aliased rect fill 710933 vs 206799, anti-aliased path fill 655224 vs 549199, source-over blend 470794 vs 211778, nearest pattern 2673518 vs 759332 (3.44x, 1.19x, 2.22x, 3.52x slower) (ratios derived from page data). Apple M1 run, tiny-skia vs Cairo: anti-aliased path fill 647468 vs 1610197 ns (2.49x faster), anti-aliased rect fill 2414187 vs 1649679 ns (1.46x slower) (ratios derived from page data). Blend2D harness, November 2026, render calls per ms at 256x256, tiny-skia vs Cairo 1.18.2 on an i9-14900K: FillRectA 6.18 vs 43.3 (7.0x slower), FillWorld 2.15 vs 1.49 (1.44x faster) (ratios derived from page data). Geometric mean over the 145 shared tests, tiny-skia vs Cairo, 0.81x to 0.98x on x86 and 0.64x to 1.17x on the Apple M1 Pro across the six sizes, with Skia 1.9x to 2.3x faster than tiny-skia on the M1 Pro (derived from page data) |
| **Workload** | tiny-skia's own benches: fills, 29 blend modes, gradients, image patterns with nearest, bilinear and bicubic filtering, clipping, hairlines and a stroked spiral, time per operation. Blend2D's bl_bench: 29 fill and stroke shapes (rectangles, rounded rectangles, polygons, Butterfly, Fish, Dragon, World paths) in solid, gradient and pattern styles at 8x8 to 256x256, render calls per millisecond, single-threaded. |
| **Metric** | time per operation (ns); render calls per millisecond |
| **Hardware** | tiny-skia runs: AMD Ryzen 7 3700X (x86-64), Apple M1 (ARM). Blend2D-harness run: Intel Core i9-14900K and Apple M1 Pro |
| **OS** | tiny-skia runs: Gentoo Linux (x86-64), macOS (M1). Blend2D-harness run: Windows (x86) and macOS |
| **Toolchain** | x86 run (July 2021): Rust 1.53, clang 12, Skia m85; tiny-skia SSE2 built with -Ctarget-cpu=x86-64, AVX2 with -Ctarget-cpu=haswell; Cairo 1.16.0 built by gcc with -march=native. ARM run (August 2022): Rust 1.62, clang 13, Skia m90. Blend2D-harness run: Cairo 1.18.2 (x86) and 1.18.6 (ARM); tiny-skia version and rustc not stated |
| **Measured** | 2021-07 |
| **Last commit** | 2026-08-20 |
| **Platforms** | Any; SSE2 by default and AVX2 with -Ctarget-cpu=haswell on x86_64 (no runtime detection), NEON on aarch64, simd128 on wasm32; no_std with the no-std-float feature |
| **Install** | cargo add tiny-skia |
| **Links** | [repository](https://github.com/linebender/tiny-skia) · [documentation](https://docs.rs/tiny-skia) · [benchmark](https://linebender.org/tiny-skia/x86_64.html) |

## Verdict

The README's claim is only that tiny-skia is faster than Cairo "in many cases", and the data bears out exactly that and no more. In its own 2021 x86 run it beats Cairo 1.3x to 6.2x on gradients, filtered patterns, anti-aliased hairlines and a stroked spiral but is 2.2x to 3.5x slower on source-over blending, rectangle fills and nearest-neighbour patterns. In a November 2026 run of the Blend2D benchmark it is slightly slower than Cairo 1.18 overall (geometric mean 0.81x to 0.98x on x86 and 0.64x to 1.17x on an M1 Pro), 7x slower on axis-aligned rectangles and level or slightly ahead on complex paths.

**Why tier A:** tiny-skia's benchmark crate is public and its README states the CPU, OS, rustc version, target-cpu flags and the Cairo and Skia versions and build flags; the results are the chart data in the published page source. The 2026 cross-check is the Blend2D benchmark harness with public C++ backends, run on stated CPUs by the author of Vello CPU, a renderer from the Linebender project that now hosts tiny-skia.

## Use it when

- You need a pure-Rust CPU rasterizer with no C dependencies and Skia's anti-aliasing and blend semantics, for example for SVG rendering through resvg.
- Your drawing is dominated by gradients, filtered image patterns or anti-aliased hairlines, where it beat Cairo 1.3x to 6.2x.

## Skip it when

- Speed is the goal: Vello CPU measured about 3x to 8x faster than tiny-skia in the same 2026 run, and Skia is about 2x faster.
- Your workload is mostly axis-aligned rectangles, solid fills or source-over blits, where Cairo was 2x to 7x faster.
- You need text rendering, which tiny-skia does not do.

## How it is fast

It ports Skia's raster pipeline: each draw is compiled into a list of small stages (load, blend, store) that run over pixels with SIMD, in a low-precision u16 pipeline where possible and an f32 one for gradients and filtered patterns. Without -Ctarget-cpu set it uses only SSE2 on x86_64, because there is no runtime CPU detection.

## What it costs

- No text rendering, and the README says it is not a Skia replacement.
- No runtime SIMD detection: portable x86_64 binaries get SSE2 only.
- Clipping uses a simple alpha mask, slower than Skia's algorithm per the README.
- Uses unsafe SIMD intrinsics internally.

## Problems with the evidence

- The x86 chart data was last regenerated in July 2021 (Rust 1.53, Skia m85); the benches README now lists Rust 1.62 and Skia m90, which describe the August 2022 ARM run, not the x86 page.
- In tiny-skia's x86 run Cairo was built with -march=native while tiny-skia's SSE2 numbers used the baseline x86-64 target.
- The 2026 Blend2D-harness run was made by the author of Vello CPU, a competing Linebender renderer, and does not state the tiny-skia version or rustc flags; Cairo ran on Windows for the x86 numbers.
- The results exist as Chart.js data in page source and JSON, not as tables in prose.

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-08</summary>

> Currently, `tiny-skia` is 20-100% slower than Skia on x86-64 and about 100-300% slower on ARM. Which is still faster than [cairo] and [raqote] in many cases.
>
> — [github.com/linebender/tiny-skia/blob/5d4754777746eef0828be166896eaf…](https://github.com/linebender/tiny-skia/blob/5d4754777746eef0828be166896eaf482c49f8f2/README.md)

> - x86-64 test were run on Gentoo Linux with AMD 3700X. - ARM test were run on Apple M1. - tiny-skia SSE2 is built with `-Ctarget-cpu=x86-64` - tiny-skia AVX is built with `-Ctarget-cpu=haswell`
>
> — [github.com/linebender/tiny-skia/blob/5d4754777746eef0828be166896eaf…](https://github.com/linebender/tiny-skia/blob/5d4754777746eef0828be166896eaf482c49f8f2/benches/README.md)

> - cairo is built using gcc with `-march=native`, because it's the system one
>
> — [github.com/linebender/tiny-skia/blob/5d4754777746eef0828be166896eaf…](https://github.com/linebender/tiny-skia/blob/5d4754777746eef0828be166896eaf482c49f8f2/benches/README.md)

> - Rust 1.53 - clang 12
>
> — [github.com/linebender/tiny-skia/blob/48d21dfb95ae80675faec14c56dee5…](https://github.com/linebender/tiny-skia/blob/48d21dfb95ae80675faec14c56dee5f4c66d3613/benches/README.md)

> const fillLabels = [ 'All', 'Rect', 'Rect AA', 'Rect AA transformed', 'Path AA', 'Source', 'Opaque', ]
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> label: 'tiny-skia SSE2', backgroundColor: '#fc7f37', borderColor: '#fc7f37', data: [60601, 663447, 710933, 362138, 655224, 56991, 57481],
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> label: 'cairo', backgroundColor: '#fcc100', borderColor: '#fcc100', data: [311838, 204938, 206799, 172809, 549199, 48613, 45962],
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> label: 'tiny-skia SSE2', backgroundColor: '#fc7f37', borderColor: '#fc7f37', data: [52546, 51396, 17, 470794,
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> label: 'cairo', backgroundColor: '#fcc100', borderColor: '#fcc100', data: [66686, 64119, 4, 211778,
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> label: 'tiny-skia SSE2', backgroundColor: '#fc7f37', borderColor: '#fc7f37', data: [1922451, 2266654, 2177343, 2652463, 2649479, 2938836, 2911164],
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> label: 'cairo', backgroundColor: '#fcc100', borderColor: '#fcc100', data: [2455481, 2459418, 2487829, 2462315, 2451399, 4656612, 4582991],
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> const patternsLabels = [ 'Nearest', 'Bilinear', 'Bicubic/Gauss', ]
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> label: 'tiny-skia SSE2', backgroundColor: '#fc7f37', borderColor: '#fc7f37', data: [2673518, 7936619, 26177309],
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> label: 'cairo', backgroundColor: '#fcc100', borderColor: '#fcc100', data: [759332, 17396620, 162408109],
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> label: 'tiny-skia SSE2', backgroundColor: '#fc7f37', borderColor: '#fc7f37', data: [1432026, 3225440],
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> label: 'cairo', backgroundColor: '#fcc100', borderColor: '#fcc100', data: [2575912, 13508248],
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> label: 'tiny-skia SSE2', backgroundColor: '#fc7f37', borderColor: '#fc7f37', data: [1780929],
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> label: 'cairo', backgroundColor: '#fcc100', borderColor: '#fcc100', data: [3428583],
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/x86_64.html)

> data: [41636, 2241037, 2414187, 396733, 647468, 54864, 54843],
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/arm.html)

> data: [2592972, 1651899, 1649679, 822982, 1610197, 239191, 239075],
>
> — [github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205…](https://github.com/linebender/tiny-skia/blob/4cbc6e87acb4d352f4e64aa6aaa205783ef2e680/arm.html)

> "updated": "2026-11-24"
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> "brand":"Intel(R) Core(TM) i9-14900K"
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> "sizes":["8x8","16x16","32x32","64x64","128x128","256x256"]
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> "name":"tiny-skia", "records":[ {"test":"FillRectA", "compOp":"SrcOver", "style":"Solid","rcpms":[964,740,111,75.3,20.4,6.18]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> "name":"Cairo", "version":"1.18.2", "records":[ {"test":"FillRectA", "compOp":"SrcOver", "style":"Solid","rcpms":[1647,1444,986,466,156,43.3]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> {"test":"FillWorld", "compOp":"SrcOver", "style":"Solid","rcpms":[23.3,12.6,8.26,5.16,3.45,2.15]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> {"test":"FillWorld", "compOp":"SrcOver", "style":"Solid","rcpms":[12.7,9.97,7.05,4.72,2.85,1.49]},
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/x86/2026-11-24.json)

> "name": "Apple M1 Pro",
>
> — [github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e…](https://github.com/LaurenzV/vello_chart/blob/86a746a647a51825628878bbefa54e0f7687fab9/data/manifest.json)

> message("-- [blend2d-apps] adding support for tiny-skia")
>
> — [github.com/LaurenzV/blend2d-apps/blob/d9117a3d0ef64be6a2f7664ee0b63…](https://github.com/LaurenzV/blend2d-apps/blob/d9117a3d0ef64be6a2f7664ee0b63383e045d6a3/CMakeLists.txt)

</details>

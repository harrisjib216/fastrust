# AGG.rs (agg-rust, safe-Rust port of Anti-Grain Geometry, against C++ AGG 2.6)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Safe-Rust port of the Anti-Grain Geometry software renderer with byte-identical output, measured as fast as or faster than C++ AGG 2.6 on 9 of 11 demos.

| | |
|---|---|
| **Beats** | The original Anti-Grain Geometry 2.6 C++ library compiled with MSVC 19.44 in Release, rendering the same demo scenes |
| **Claimed result** | Best Rust / C++ render time, i7-7660U: simple_line 0.66x, lion_outline 0.86x, rasterizers2 1.08x, conv_dash_marker 1.02x, image_transforms 0.73x, flash_rasterizer 0.79x, flash_rasterizer2 0.76x, compositing2 0.99x; medians 0.56x-1.26x |
| **Workload** | Rendering 11 AGG demo scenes (lines, the lion, rasterizers, dashes, perspective and image transforms, image filters, compositing, flash rasterizer) at 430x340 to 655x520, render call only |
| **Metric** | best (minimum) and median render time over 4 passes x 25 timed iterations |
| **Hardware** | Intel Core i7-7660U @ 2.50GHz |
| **OS** | Windows 10 (19045) |
| **Toolchain** | rustc 1.91.0; MSVC 19.44.35219.0 for the C++ reference |
| **Measured** | 2026-07-22 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Any Rust target including WebAssembly; #![forbid(unsafe_code)] |
| **Install** | cargo add agg-rust |
| **Links** | [repository](https://github.com/larsbrubaker/agg-rust) · [documentation](https://docs.rs/agg-rust) · [benchmark](https://github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba41cc3a21366e/docs/BENCHMARKS.md) |

## Verdict

On 11 of the original AGG demos, each pinned byte-for-byte to the C++ output by a committed test, the safe-Rust port's best-of-100 render time was 0.66x-1.08x of C++ (faster on 9, within 8% slower on 2), with medians from 0.56x to 1.26x. The claim is modest (performance parity or better) and holds, but the absolute differences are fractions of a millisecond on one old laptop CPU against an MSVC build.

**Why tier A:** First-party, but the pixel-compare harness and the C++ reference renderer build are in the repository, the CPU, OS, rustc and MSVC versions are recorded in the generated BENCHMARKS.md, and the method (4 passes x 25 iterations, interleaved, pooled best and median) is described.

## Use it when

- You want AGG-quality anti-aliased CPU rendering in Rust or WebAssembly without a C++ build
- You are porting an AGG-based C++ code base and need byte-identical output

## Skip it when

- GPU-accelerated 2D (vello and similar) fits your workload better
- You need tiny-skia's or Cairo's API rather than AGG's template-style pipeline

## How it is fast

It is a close port of AGG's scanline rasterizer and span generators, so speed is mostly parity; the wins come from Rust codegen on the hot loops and selective fixes where the C++ did redundant work, all in safe code.

## What it costs

- AGG's API is low-level and template-heavy; the port keeps it rather than offering a high-level canvas

## Problems with the evidence

- One laptop CPU (Kaby Lake) and MSVC; clang or GCC builds of the C++ may compare differently
- Absolute differences are below 1 ms per frame, below the README's own ±2 ms per-run noise floor, which is why best-of-pooled samples is the primary signal
- Two demos (rasterizers2, conv_dash_marker) are slightly slower in Rust

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> - **Machine:** Intel(R) Core(TM) i7-7660U CPU @ 2.50GHz - **OS:** Microsoft Windows [Version 10.0.19045.7548] - **Rust compiler:** rustc 1.91.0 (f8297e351 2025-10-28) - **C++ compiler:** MSVC 19.44.35219.0 - **Iterations:** 4 passes x 25 timed + 2 warmups per pass
>
> — [github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba4…](https://github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba41cc3a21366e/docs/BENCHMARKS.md)

> | simple_line | 512x512 | yes | 0.34 | 0.22 | 0.66x | 0.52 | 0.29 | 0.56x | | lion_outline | 512x512 | yes | 2.65 | 2.28 | 0.86x | 4.05 | 3.10 | 0.77x | | rasterizers2 | 500x450 | yes | 1.86 | 2.00 | 1.08x | 2.46 | 3.09 | 1.26x | | conv_dash_marker | 500x330 | yes | 1.40 | 1.42 | 1.02x | 1.71 | 2.10 | 1.22x |
>
> — [github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba4…](https://github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba41cc3a21366e/docs/BENCHMARKS.md)

> | image_transforms | 430x340 | yes | 2.23 | 1.62 | 0.73x | 2.92 | 2.33 | 0.80x |
>
> — [github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba4…](https://github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba41cc3a21366e/docs/BENCHMARKS.md)

> | compositing2 | 600x400 | yes | 4.84 | 4.77 | 0.99x | 6.80 | 6.71 | 0.99x | | flash_rasterizer | 655x520 | yes | 2.73 | 2.15 | 0.79x | 3.69 | 2.93 | 0.79x | | flash_rasterizer2 | 655x520 | yes | 2.58 | 1.97 | 0.76x | 3.38 | 2.63 | 0.78x |
>
> — [github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba4…](https://github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba41cc3a21366e/docs/BENCHMARKS.md)

> Timings cover **the render call only** — no process startup, asset loading, or file I/O is included.
>
> — [github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba4…](https://github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba41cc3a21366e/docs/BENCHMARKS.md)

> Single runs are noise, and differences under roughly ±2 ms are at the measurement floor on this machine.
>
> — [github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba4…](https://github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba41cc3a21366e/README.md)

> Every benchmarked demo currently matches the C++ output byte for byte, each locked by a committed reference test
>
> — [github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba4…](https://github.com/larsbrubaker/agg-rust/blob/1786c44cde8cba3fedc31fb528ba41cc3a21366e/README.md)

</details>

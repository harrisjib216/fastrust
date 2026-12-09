# butteraugli (pure Rust perceptual image-difference metric)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Pure Rust port of libjxl's Butteraugli image-difference metric that matches its scores to within 0.0002% and runs 1.5x to 2.2x faster single-threaded, more with rayon.

| | |
|---|---|
| **Beats** | libjxl's C++ Butteraugli (ButteraugliDiffmap through an FFI shim, libjxl revision b8773895, built -O3 -march=x86-64-v2 with Highway runtime dispatch) |
| **Claimed result** | Single-threaded, median of alternating process pairs: GB82 baby photo 576² 40.115 ms vs libjxl 86.754 ms (2.16×); CLIC photo 2048×1360 484.403 ms vs 730.243 ms (1.51×); GB82 screenshot 2940×1912 700.268 ms vs 1352.992 ms (1.93×); screenshot at 3840×2160 1016.223 ms vs 1996.722 ms (1.96×). A 12-thread Rust run on the 4K pair took 605–657 ms against libjxl's single-thread 1997 ms. README's earlier synthetic-gradient run: ~2–3× faster single-threaded. |
| **Workload** | One-shot Butteraugli comparison (reference build plus compare, p-norm-3 score) of real PNG photos and screenshots against their JPEG quality-75 versions; PNG/JPEG decoding and sRGB-to-linear conversion outside the timer |
| **Metric** | wall-clock time per comparison (median), single-threaded |
| **Hardware** | AMD Ryzen 9 7900X |
| **Toolchain** | rustc 1.98.1, Cargo release profile (no target-cpu=native; runtime SIMD dispatch); libjxl built Release -O3 -march=x86-64-v2 |
| **Measured** | 2026-09-24 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Any Rust target (MSRV 1.89); runtime SIMD dispatch for x86-64 AVX2/AVX-512 and aarch64 NEON |
| **Install** | cargo add butteraugli |
| **Links** | [repository](https://github.com/imazen/butteraugli) · [documentation](https://docs.rs/butteraugli) · [benchmark](https://github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5176ed355/benchmarks/libjxl-head-to-head-2026-09-24.md) |

## Verdict

A September 2026 head-to-head on four real image pairs, both sides single-threaded and fed identical linear planar f32 pixels, has the Rust crate 1.51x to 2.16x faster than unmodified libjxl, with scores agreeing to within 0.00021%. An earlier synthetic-gradient run on a 7950X put the single-thread gap at 2x to 3x. The numbers are the porting team's own, on one CPU, but the harness, the pinned libjxl revision, the rustc version and the flags are all published.

**Why tier A:** Benchmark harness and reproduction script in the repository, libjxl revision and C++ flags pinned, rustc 1.98.1 and the CPU stated; first-party.

## Use it when

- Scoring encoder output (JPEG, WebP, AVIF, JPEG XL) by Butteraugli distance in a Rust pipeline without building libjxl
- Batch quality sweeps where multi-threaded scoring of each image pair helps

## Skip it when

- Inputs carry non-sRGB ICC profiles: libjxl's butteraugli_main converts them through its CMS and this crate assumes sRGB
- You need the scores to be bit-identical to libjxl rather than within FMA rounding

## How it is fast

Hand-vectorized blur, Malta-filter and mask kernels with runtime CPU dispatch (archmage), fused passes that cut memory traffic, and rayon parallelism over the blur and Malta passes, where libjxl's implementation runs single-threaded.

## What it costs

- sRGB input only; no ICC handling
- Not usable from C or other languages without your own bindings

## Problems with the evidence

- First-party numbers on one CPU (Ryzen 9 7900X) and four image pairs
- libjxl's time includes the FFI shim's copy into an Image3F, which the report calls small
- The README's synthetic-gradient run (7950X, WSL2) was against libjxl HEAD on 2026-04-27, not a pinned revision

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> On the AMD Ryzen 9 7900X, this Rust crate's one-shot Butteraugli path was 1.51–2.16× faster than the vendored libjxl C++ implementation with both sides running single-threaded. Their p-norm-3 scores agreed within 0.00021% on all four tested image pairs.
>
> — [github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5…](https://github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5176ed355/benchmarks/libjxl-head-to-head-2026-09-24.md)

> | GB82 baby photo, 576² | 20 | 40.115 ms | 86.754 ms | 2.16× | 63,260 KiB | 95,136 KiB |
>
> — [github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5…](https://github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5176ed355/benchmarks/libjxl-head-to-head-2026-09-24.md)

> | CLIC 2025 photo, 2048×1360 | 10 | 484.403 ms | 730.243 ms | 1.51× | 489,416 KiB | 731,244 KiB |
>
> — [github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5…](https://github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5176ed355/benchmarks/libjxl-head-to-head-2026-09-24.md)

> | GB82 screenshot, 2940×1912 | 8 | 700.268 ms | 1352.992 ms | 1.93× | 999,800 KiB | 1,464,208 KiB |
>
> — [github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5…](https://github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5176ed355/benchmarks/libjxl-head-to-head-2026-09-24.md)

> | Screenshot resized to 3840×2160 | 4 | 1016.223 ms | 1996.722 ms | 1.96× | 1,447,176 KiB | 2,151,420 KiB |
>
> — [github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5…](https://github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5176ed355/benchmarks/libjxl-head-to-head-2026-09-24.md)

> An indicative 12-thread Rust run on the 4K pair measured 605–657 ms over three calls in one process, versus libjxl's single-thread 1997 ms median above;
>
> — [github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5…](https://github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5176ed355/benchmarks/libjxl-head-to-head-2026-09-24.md)

> Highway runtime dispatch including AVX3 and AVX3_ZEN4.
>
> — [github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5…](https://github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5176ed355/benchmarks/libjxl-head-to-head-2026-09-24.md)

> built with Cargo's release profile and rustc 1.98.1.
>
> — [github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5…](https://github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5176ed355/benchmarks/libjxl-head-to-head-2026-09-24.md)

> Single-threaded, this crate runs ~2–3× faster than the C++ pipeline on this hardware;
>
> — [github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5…](https://github.com/imazen/butteraugli/blob/326942f3bcb0b61143efffd156433cb5176ed355/README.md)

</details>

# heic-rs (pure-Rust HEIC decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Permissively licensed, unsafe-free HEIC decoder; 1.07x to 4.28x faster than the AGPL heic crate on four synthetic images, mostly from decoding grid tiles in parallel.

| | |
|---|---|
| **Beats** | imazen's heic 0.1.6 (AGPL pure-Rust decoder) with its parallel feature; in the browser, libheif-js 1.23.5 (C libheif compiled to wasm). Native libheif through libheif-rs, the usual choice, is not measured. |
| **Claimed result** | Apple M3 Max, whole file to RGB8, heic-rs vs heic (AGPL): flat-64.heic 64x64 0.023 ms vs 0.025 ms (1.07x); gradient-512.heic 1.42 ms vs 2.30 ms (1.62x); checker-1024.heic 2.60 ms vs 4.94 ms (1.90x); photo-2048.heic 2048x1536 1.77 ms vs 7.58 ms (4.28x). heic-rs serial vs pooled: photo-2048 17.00 ms vs 1.83 ms (9.3x), checker-1024 9.76 ms vs 2.67 ms (3.7x). Chromium warm decode median, libheif-js vs heic-rs: simd build checker-1024 4.8 ms vs 4.4 ms, photo-2048 34.7 ms vs 24.2 ms; baseline build 5.1 ms vs 6.3 ms and 35.5 ms vs 36.0 ms. The wasm SIMD build is 1.09x and 1.43x faster than libheif-js warm; serial heic-rs is 0.45x the speed of the parallel heic crate on photo-2048 (derived from page data). |
| **Workload** | Decoding four synthetic HEIC files (64x64 to 2048x1536, 1 to 12 tiles, made from synthetic PNGs with sips) from file to RGB8; in Chromium, cold and warm decodes of two of them in a Web Worker |
| **Metric** | time |
| **Hardware** | Apple M3 Max (12 performance and 4 efficiency cores, 64 GB); heic-rs on rayon's 16-thread default pool |
| **OS** | macOS 27.0 |
| **Toolchain** | rustc 1.98.0, --release |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Any Rust target; no_std with alloc; wasm (with optional wasm SIMD) |
| **Install** | cargo add heic-rs |
| **Links** | [repository](https://github.com/tbraun96/heic-rs) · [documentation](https://docs.rs/heic-rs) · [benchmark](https://github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3cda9324/README.md) |

## Verdict

Against the heic crate the headline 4.28x (1.77 vs 7.58 ms) is one synthetic 12-tile image decoded on a 16-thread pool; on single-tile images the lead is 1.07x and 1.62x, and run serially heic-rs takes 17.00 ms on that photo, slower than heic's parallel 7.58 ms. In Chromium the wasm SIMD build beat libheif-js warm by 1.09x and 1.43x, while the non-SIMD build was slower warm on both images. There is no comparison with native libheif.

**Why tier C:** First-party with the machine, OS, rustc version and method stated and the heic-rs harness and browser benchmark in the repository, but the corpus is four synthetic images and the harness used for the heic crate is not published.

## Use it when

- You need HEIC decoding without a C toolchain, unsafe code or LGPL/GPL codec plugins, including in wasm
- Decoding multi-tile photos on many-core machines, where parallel tile decoding pays off

## Skip it when

- You already ship native libheif: no comparison with it is published
- Single-threaded or single-tile decoding, where its lead over the heic crate is small or reversed

## How it is fast

HEIC photos are grids of independent 512x512 HEVC pictures, which it decodes concurrently on a rayon pool; colour conversion was rewritten as row-at-a-time integer fixed point, and the serial HEVC path uses table lookups for the last significant coefficient and bounded dequantisation.

## What it costs

- Decode only; a young 0.1 crate
- Without wasm SIMD the browser build was slower than libheif-js on warm decodes

## Problems with the evidence

- Four synthetic test images generated with sips, not camera photos
- The harness for the heic crate is described but not in the repository
- 16 threads for heic-rs; the heic crate ran with its own parallel feature
- The browser comparison is against libheif compiled to wasm, not native libheif

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> **Machine.** Apple M3 Max — 12 performance cores, 4 efficiency — macOS 27.0, 64 GB, `rustc 1.98.0`, `--release`. `heic-rs` on rayon's default pool, which is 16 threads here. The alternative is the `heic` crate by imazen 0.1.6 with `std` and its own `parallel` feature, which is the configuration its README recommends.
>
> — [github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3c…](https://github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3cda9324/README.md)

> | `flat-64.heic` | 64x64 | **0.023 ms** | 0.025 ms | 1.07x | 177 against 165 Mpx/s | | `gradient-512.heic` | 512x512 | **1.42 ms** | 2.30 ms | 1.62x | 185 against 114 Mpx/s | | `checker-1024.heic` | 1024x1024 | **2.60 ms** | 4.94 ms | 1.90x | 403 against 212 Mpx/s | | `photo-2048.heic` | 2048x1536 | **1.77 ms** | 7.58 ms | 4.28x | 1777 against 415 Mpx/s |
>
> — [github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3c…](https://github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3cda9324/README.md)

> The same corpus of four HEICs for both, generated from our own synthetic PNGs with `sips`.
>
> — [github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3c…](https://github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3cda9324/README.md)

> | `checker-1024.heic` | 9.76 ms | 2.67 ms | 3.7x | 4 | | `photo-2048.heic` | 17.00 ms | 1.83 ms | 9.3x | 12 |
>
> — [github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3c…](https://github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3cda9324/README.md)

> | baseline | checker-1024.heic | libheif-js | 1.23.5 | 5,360,107 | 49.4 ms | 5.1 ms (n=9) | 1997 KB (697 KB) | 1024×1024 | identical | | baseline | checker-1024.heic | heic-rs | 0.1.5 | — | 22.9 ms | 6.3 ms (n=9) | 232 KB (91 KB) | 1024×1024 | (reference) | | baseline | photo-2048.heic | libheif-js | 1.23.5 | 5,360,107 | 87.7 ms | 35.5 ms (n=9) | 1997 KB (697 KB) | 2048×1536 | 51.8 dB | | baseline…
>
> — [github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3c…](https://github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3cda9324/README.md)

> The `baseline` build, without wasm SIMD, is slower warm on both, and is listed so the difference is on the record.
>
> — [github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3c…](https://github.com/tbraun96/heic-rs/blob/5a60c35c57050e3d0db6cc942dd95c4f3cda9324/README.md)

</details>

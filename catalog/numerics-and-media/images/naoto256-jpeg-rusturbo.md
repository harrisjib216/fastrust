# jpeg-rusturbo (SIMD JPEG encoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust JPEG encoder with SIMD kernels ported from libjpeg-turbo; about 5x faster than the image crate's scalar encoder on one thread, 7-10x with threads.

| | |
|---|---|
| **Beats** | The image crate's built-in JPEG encoder (image 0.25, scalar, 4:2:0 only); for decoding, image 0.25's decoder, which is zune-jpeg |
| **Claimed result** | Encode vs image 0.25, 4:2:0, q=80, 3840 x 2160: single thread 13.41 ms vs 67.61 ms (5.04×) on Apple M-series and 57.27 ms vs 320.93 ms (5.60×) on a Xeon Platinum 8272CL; threads=auto 6.83 ms vs 68.47 ms (10.02×) and 46.77 ms vs 320.95 ms (6.86×). Decode vs image at 4K: 1.03× to 1.22× (natural content on the Xeon 28.01 ms vs 34.26 ms), and 0.97× to 0.98× at 1592 x 1124 on the Xeon. |
| **Workload** | Encoding RGB images to baseline JPEG at q=80 (1592x1124, 1080p and 4K), and decoding them back, on a synthetic full-AC XOR pattern and a procedural natural-looking image |
| **Metric** | time per image (ms), 50 iterations after a 3-iteration warm-up |
| **Hardware** | Apple M-series (model not stated, 8 cores) and Intel Xeon Platinum 8272CL (Cascade Lake, AVX2, 4 vCPU) |
| **Toolchain** | release profile with lto = "fat" and codegen-units = 1; rustc version not stated (MSRV 1.85) |
| **Measured** | 2026-06-08 |
| **Last commit** | 2026-06-08 |
| **Platforms** | x86_64 (SSE/AVX2) and aarch64 (NEON) kernels with a scalar fallback; MSRV 1.85 |
| **Install** | cargo add jpeg-rusturbo |
| **Links** | [repository](https://github.com/naoto256/jpeg-rusturbo) · [documentation](https://docs.rs/jpeg-rusturbo) · [benchmark](https://github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d398dad6ac6d2/README.md) |

## Verdict

Against image's scalar encoder the like-for-like single-thread gain is about 5x on Apple M-series and 5.5-5.6x on a Cascade Lake Xeon at 4:2:0; the 9-10x headline adds MCU-row threading, which image's encoder does not have, and the README shows both. Decoding is roughly level with image's zune-jpeg decoder (0.97x to 1.22x), as the README itself says.

**Why tier C:** First-party harness in the repository (benches/vs_image.rs) with named CPUs and an LTO release profile, but one 50-iteration batch per row, no rustc version, synthetic images, and no comparison with other SIMD encoders.

## Use it when

- A pipeline emits many JPEGs from Rust and image's encoder is the bottleneck
- You need 4:2:2/4:4:4, progressive output or EXIF/ICC pass-through, which image's encoder lacks

## Skip it when

- Decode speed is what matters: image's zune-jpeg decoder is roughly as fast
- You can link libjpeg-turbo or mozjpeg, which were not in this comparison

## How it is fast

Color conversion, forward DCT, quantization with zig-zag, chroma downsampling and a nonzero-bitmap Huffman path all run in SSE/AVX2 or NEON kernels derived from libjpeg-turbo, where image's encoder is scalar throughout; set_threads splits the encode across MCU rows with bit-identical output.

## What it costs

- Optimized two-pass Huffman tables cost about 1.7x (AVX2) to 2.3x (NEON) encode time for ~5% smaller files

## Problems with the evidence

- Only the image crate is compared; libjpeg-turbo, mozjpeg and other SIMD Rust encoders are not
- The 9-10x and 6.6-6.9x headlines use threads=auto against image's single-threaded encoder
- Synthetic test images only, one timed batch per row with no statistical filtering
- Decode numbers are carried over from an earlier campaign

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> This crate exists because a real workload needed a **fast JPEG encoder in pure Rust** — `image`'s bundled encoder is solid but purely scalar and 4:2:0-only, which leaves throughput on the table for pipelines that emit a lot of JPEGs. The SIMD encoder here lifts whole-pipeline throughput roughly **9–10× on Apple Silicon** and **6.6–6.9× on Intel Cascade Lake** versus `image`'s encoder at
>
> — [github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d…](https://github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d398dad6ac6d2/README.md)

> 50-iteration single-batch timings from `benches/pipeline.rs` and `benches/vs_image.rs`, q=80. Two hosts: Apple M-series (NEON) and Intel Xeon Platinum 8272CL (Cascade Lake, AVX2). Encode-side numbers were refreshed on 2026-06-08 after the 0.9.x encoder hot-path work; decode numbers are retained because the decoder was not changed in this cycle.
>
> — [github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d…](https://github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d398dad6ac6d2/README.md)

> **Apple M-series (NEON)**  | Threads | Subsampling / resolution   | jpeg-rusturbo | image    | ratio | | ------- | -------------------------- | ------------: | -------: | ----: | | t=1     | 4:2:0  1592 × 1124         |       3.06 ms | 15.58 ms | 5.10× | | t=1     | 4:2:0  1920 × 1080         |       3.49 ms | 17.72 ms | 5.08× | | t=1     | 4:2:0  3840 × 2160         |      13.41 ms | 67.61 ms | 5…
>
> — [github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d…](https://github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d398dad6ac6d2/README.md)

> proxy for typical web/photo input.  **Apple M-series (NEON)**  | Corpus / resolution     | jpeg-rusturbo | image    | ratio | | ----------------------- | ------------: | -------: | ----: | | synthetic  1592 × 1124  |       4.22 ms |  4.39 ms | 1.04× | | synthetic  1080p        |       4.59 ms |  5.03 ms | 1.10× | | synthetic  4K           |      19.06 ms | 19.65 ms | 1.03× | | natural    1592 × 11…
>
> — [github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d…](https://github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d398dad6ac6d2/README.md)

> The single-thread lead is **~5× on Apple M** and **~5.5–5.6× on Cascade Lake** at 4:2:0; `threads=auto` lifts that to **9–10×** and **6.6–6.9×**
>
> — [github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d…](https://github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d398dad6ac6d2/README.md)

> `image` 0.25 ships `zune-jpeg` as its JPEG decoder, also fully SIMD-accelerated. Our decoder gained per-stage SIMD kernels in
>
> — [github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d…](https://github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d398dad6ac6d2/README.md)

> The release profile is `lto = "fat"` + `codegen-units = 1`; all numbers are with that profile. Pipeline encode timings use the 4-byte RGBA input
>
> — [github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d…](https://github.com/naoto256/jpeg-rusturbo/blob/4e6b1d05a1ba612121510234681d398dad6ac6d2/BENCH.md)

</details>

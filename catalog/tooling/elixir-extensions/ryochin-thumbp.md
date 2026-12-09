# Thumbp (WebP thumbnail NIF for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A single-purpose Rust NIF that turns images (with a fast path for JPEG) into small WebP thumbnails, about 1.3x faster than doing the same with the libvips-based image package.

| | |
|---|---|
| **Beats** | The image package (Elixir bindings to libvips through Vix): Image.open, Image.thumbnail and Image.write to WebP |
| **Claimed result** | 1280x960 JPEG (171.5KB) to 320x240 WebP at quality 60, Apple M4, macOS Sequoia 15.7.3: thumbp 174.05 ips (5.75 ms) vs image (libvips) 130.71 ips (7.65 ms), 1.33x slower |
| **Workload** | Decoding one 1280x960 JPEG, resizing to 320x240 and encoding WebP (quality 60, effort 3) in memory |
| **Metric** | iterations per second (Benchee defaults) |
| **Hardware** | Apple M4 (10 cores) @ 4.46 GHz |
| **OS** | macOS Sequoia 15.7.3 (arm64) |
| **Toolchain** | Rust 1.85 or later (edition 2024), release profile with lto = true and codegen-units = 1; image 0.65.0 (libvips via Vix) |
| **Last commit** | 2026-08-06 |
| **Platforms** | Elixir on the BEAM via Rustler; links libwebp through libwebp-sys |
| **Install** | {:thumbp, "~> 0.2"} in mix.exs |
| **Links** | [repository](https://github.com/ryochin/thumbp) · [documentation](https://hexdocs.pm/thumbp) · [benchmark](https://github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a644a3/README.md) |

## Verdict

Making a 320x240 WebP thumbnail from a 1280x960 JPEG took 5.75 ms with Thumbp against 7.65 ms with image/libvips, 1.33x faster, in the repository's Benchee script on an Apple M4. The gap is modest and comes from a narrower pipeline: the WebP encoder is libwebp (C) in both, and Thumbp only does JPEG-in, WebP-out thumbnails.

**Why tier A:** Runnable Benchee script and input image in the repository, with the machine and OS stated and the crate's minimum Rust version and release profile (LTO, one codegen unit) in Cargo.toml; first-party, one input.

## Use it when

- A Phoenix app generates WebP thumbnails from uploaded JPEGs and you want no libvips system dependency
- Thumbnails are the only image operation you need

## Skip it when

- You need other formats, crops, color management or metadata handling: the image package (libvips) does far more
- You already ship libvips: a 1.33x gain on one operation may not justify a second image stack

## How it is fast

For JPEG input it uses jpeg-decoder's DCT-domain scaling to decode straight to roughly the target size, so it never materializes the full 1280x960 bitmap, then resizes the remainder with the image crate (other formats go through image::load_from_memory) and encodes with libwebp, all inside one dirty-CPU NIF call. libvips also shrinks on load, so the margin is small.

## What it costs

- WebP output only, and only resizing: no crops, color management or metadata handling
- Builds with Rust and a C compiler for libwebp-sys

## Problems with the evidence

- One input image and one output size
- The WebP encoding, likely most of the time, is libwebp (C) in both pipelines
- No benchmark date or Elixir/OTP versions given

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> * Input: [1280x960 JPEG](https://github.com/ryochin/thumbp/blob/main/test/assets/images/sample.jpg) (85% quality), 171.5KB * Output: 320x240 WebP (60% quality), ~2.4KB
>
> — [github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a6…](https://github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a644a3/README.md)

> thumbp                 174.05        5.75 ms     ±3.17%        5.73 ms        6.23 ms image (libvips)        130.71        7.65 ms     ±3.13%        7.62 ms        8.43 ms
>
> — [github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a6…](https://github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a644a3/README.md)

> image (libvips)        130.71 - 1.33x slower +1.91 ms
>
> — [github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a6…](https://github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a644a3/README.md)

> Measured on macOS Sequoia 15.7.3 arm64, Apple M4 (10) @ 4.46 GHz.
>
> — [github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a6…](https://github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a644a3/README.md)

> {:ok, image} = image |> Image.thumbnail("#{@width}x#{@height}")
>
> — [github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a6…](https://github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a644a3/benchmark/benchmark.exs)

> libwebp-sys = "0.9"
>
> — [github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a6…](https://github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a644a3/native/thumbp/Cargo.toml)

> // JPEG fast path: use DCT-domain scale decoding so we only ever materialize the
>
> — [github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a6…](https://github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a644a3/native/thumbp/src/lib.rs)

> #[rustler::nif(schedule = "DirtyCpu")]
>
> — [github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a6…](https://github.com/ryochin/thumbp/blob/ab375b2b867ec017c0ed53980bc91de930a644a3/native/thumbp/src/lib.rs)

</details>

# webp (libwebp bindings, decoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust bindings to C (libwebp)` · `MIT OR Apache-2.0` · 🟢 active

> Rust bindings to Google's libwebp; decodes lossy WebP faster than the image crate's pure-Rust decoder, by up to 1.4x or by 2.5-3x depending on who measured.

| | |
|---|---|
| **Beats** | image-webp 0.2, the pure-Rust WebP decoder the image crate uses by default |
| **Claimed result** | image-webp README: decoding speed is generally in the range of 70-100% of the speed of libwebp (libwebp 1.0x to 1.43x faster, ratios derived from page data). zenwebp benchmark, lossy decode time relative to libwebp: image-webp 2.78x slower on CLIC2025 photos (15 images, 42.6 MP), 2.46x slower on screenshots (9 images, 64.4 MP) and 2.98x slower on CID22 (15 images, 3.9 MP) |
| **Workload** | Decoding lossy WebP files that libwebp encoded from corpus PNGs at quality 75, method 5 (CLIC2025 photos, screenshots, CID22) to RGB in memory; mean of 10 timed iterations per image, reported as each decoder's time relative to libwebp. |
| **Metric** | time |
| **Toolchain** | image-webp 0.2 (0.2.4 was current), libwebp through webpx 0.1.3; rustc version and flags not stated |
| **Measured** | 2026-02-04 |
| **Last commit** | 2026-10-30 |
| **Platforms** | Wherever libwebp-sys can build the bundled libwebp sources |
| **Install** | cargo add webp |
| **Links** | [repository](https://github.com/jaredforth/webp) · [documentation](https://docs.rs/webp) · [benchmark](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/README.md) |

## Verdict

libwebp does decode lossy WebP faster than the image crate's pure-Rust decoder, but the size of the gap is disputed: image-webp's maintainers put their decoder at 70-100% of libwebp's speed, while the authors of the zenwebp fork measured image-webp 2.46x to 2.98x slower on three corpora. Nothing was published for lossless or animated files, and the gain costs a C dependency.

**Why tier B:** The only measured head-to-head is by zenwebp's authors, independent of libwebp, the webp crate and image-webp but maintaining a competing fork; the example program is public, but it times 10 wall-clock iterations per image with no hardware or toolchain stated and calls libwebp through webpx rather than webp. image-webp's 70-100% is a first-party statement with no benchmark attached.

## Use it when

- Decoding large lossy WebP images is a measurable cost and you can ship a C library.
- You also need libwebp's mature lossy encoder; image-webp only added initial lossy encoding in 0.2.5.

## Skip it when

- You decode through image and want no C and no unsafe code: image-webp and all its dependencies contain none.
- WebP decoding is a small part of your pipeline; by image-webp's own account the gap can be nil.

## How it is fast

libwebp's decoder has hand-written SIMD kernels (SSE2 and SSE4.1 for lossy VP8, AVX2 for lossless VP8L, NEON on ARM) for the inverse transforms, loop filter and YUV-to-RGB conversion, chosen at runtime. image-webp is safe Rust with no intrinsics and relies on the compiler's auto-vectorization.

## What it costs

- C code behind FFI; libwebp's lossless decoder had a heap overflow exploited in the wild in 2023 (CVE-2023-4863).
- Needs a C compiler at build time and adds unsafe code to the dependency tree.

## Problems with the evidence

- The two sources disagree by roughly 2x on the size of the gap, and neither publishes per-image numbers with hardware.
- The 2.5x-3x figures come from a competing fork's README, dated February 2026 and dropped from that README in March 2026; it timed libwebp through webpx, not the webp crate.
- Only lossy images encoded at quality 75 were measured; lossless and animated WebP have no published comparison.
- webp 0.3.1 depends on the libwebp-sys 0.9 series (last release September 2024), so it builds an older libwebp than libwebp-sys 0.14 does.
- zenwebp, the AGPL-licensed fork that ran the comparison, now reports decoding lossy 4000x3000 photos about 11% faster than C libwebp 1.6.0, so a pure-Rust option faster than libwebp exists under a copyleft or commercial license.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-05</summary>

> Decoding speed is generally in the range of **70-100%** of the speed of libwebp.
>
> — [github.com/image-rs/image-webp/blob/a82237884975794e69cdeee16226ab0…](https://github.com/image-rs/image-webp/blob/a82237884975794e69cdeee16226ab0c7be20c6c/README.md)

> Both this crate and all of its dependencies currently contain no unsafe code.
>
> — [github.com/image-rs/image-webp/blob/a82237884975794e69cdeee16226ab0…](https://github.com/image-rs/image-webp/blob/a82237884975794e69cdeee16226ab0c7be20c6c/README.md)

> webp = ["dep:image-webp"]
>
> — [github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406…](https://github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406b15e/Cargo.toml)

> | CLIC2025 | 15 | 42.6 | 1.28x slower | 2.78x slower | **2.2x faster** |
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/README.md)

> | Screenshots | 9 | 64.4 | 1.22x slower | 2.46x slower | **2.0x faster** |
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/README.md)

> | CID22 | 15 | 3.9 | 1.67x slower | 2.98x slower | **1.8x faster** |
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/README.md)

> *All ratios vs libwebp (C). Lower is better. zenwebp consistently ~2x faster than image-webp.*
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/README.md)

> let webp_data = webpx::EncoderConfig::with_preset(webpx::Preset::Default, 75.0)
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/examples/comprehensive_benchmark.rs)

> let iterations = 10;
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/examples/comprehensive_benchmark.rs)

> let mut d = image_webp::WebPDecoder::new(std::io::Cursor::new(&webp_data)).unwrap();
>
> — [github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb208…](https://github.com/imazen/zenwebp/blob/db17b877b6fb22434628374d8ec2d87bb2087aed/examples/comprehensive_benchmark.rs)

> Peer: C `libwebp v1.6.0` (SSE2/SSE4.1 VP8 DSP, AVX2 VP8L DSP).
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benchmarks/lossy_decode_2026-12-02.md)

> | `photo-4000-q75` (663 KB) | 122.77 ms | **47.13 ±0.22 ms** | 52.95 ±0.15 ms | **2.60x** (-61.6%) | **-11.0%** | 0/12 |
>
> — [github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809…](https://github.com/imazen/zenwebp/blob/d6cd78857131313d9311983938f0c532b809cce2/benchmarks/lossy_decode_2026-12-02.md)

> libwebp-sys = "0.9.3"
>
> — [github.com/jaredforth/webp/blob/f8294db30d710595925622c65e2dc54bfff…](https://github.com/jaredforth/webp/blob/f8294db30d710595925622c65e2dc54bfff9e729/Cargo.toml)

</details>

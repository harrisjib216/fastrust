# png (image-rs PNG decoder, 0.18)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> The image crate's safe-Rust PNG codec; decodes about 1.9x faster than libpng and 1.4x-1.9x faster than spng across the 2848-image QOI corpus.

| | |
|---|---|
| **Beats** | libpng and libspng (C, built against zlib-ng), the decoders Rust code reaches through FFI bindings such as the spng crate; also stb_image, Wuffs and zune-png |
| **Claimed result** | Megapixels per second, average over the QOI corpus: Ryzen 9 7950X image-png 410.8 vs libpng 218.5, spng 298.7, zune-png 394.6; Apple M4 image-png 387.7 vs libpng 207.8, spng 209.4, zune-png 327.6. png is 1.88x and 1.87x faster than libpng, 1.38x and 1.85x faster than spng, 1.04x and 1.18x faster than zune-png (ratios derived from page data). Geometric mean on the 7950X: 339.9 vs 180.4 MP/s for libpng |
| **Workload** | Decoding every PNG in the QOI benchmark suite (icons, screenshots, photos, textures and more) from memory, one image at a time; throughput in megapixels per second, reported as average and geometric mean. The harness skips gray+alpha images and decodes png through image::load_from_memory. |
| **Metric** | throughput |
| **Hardware** | AMD Ryzen 9 7950X; Apple M4 |
| **Toolchain** | Release profile (with debug info) at the default target, so SSE2 only on x86_64; rustc version not stated. png 0.18.0 through image 0.25.8, zune-png 0.5.0-rc1, spng crate 0.1.0 (libspng 0.6.3), Wuffs v0.4; C libraries built with zlib-ng. |
| **Measured** | 2026-06-18 |
| **Last commit** | 2026-09-23 |
| **Platforms** | Any; no unsafe code and no platform intrinsics (auto-vectorized), with optional std::simd paths behind the nightly-only unstable feature |
| **Install** | cargo add png (or decode through image, which uses it by default) |
| **Links** | [repository](https://github.com/image-rs/image-png) · [documentation](https://docs.rs/png) · [benchmark](https://blog.image-rs.org/2026/06/18/png-adoption.html) |

## Verdict

Across the 2848-image QOI benchmark corpus, png 0.18 decoded 1.88x faster than libpng on a Ryzen 9 7950X and 1.87x faster on an Apple M4, ahead of spng by 1.38x and 1.85x, and ahead of zune-png by 1.04x and 1.18x. The README's "on par with or better than libpng" undersells it. The image crate decodes PNG with this crate, so the default is already the fast option.

**Why tier B:** The corpus numbers come from png's own maintainers, with a public harness branch, a public corpus and the CPUs stated, but no rustc version. An independent run by zune-png's author (unspecified Darwin machine) also has png 1.6x to 3.3x faster than spng and within 1.1x to 1.7x of zune-png either way.

## Use it when

- You decode PNGs in Rust and are considering libpng or libspng bindings for speed; the pure-Rust default is faster on a broad corpus.
- You want PNG and APNG decoding with no unsafe code and no C toolchain.

## Skip it when

- Your workload is dominated by 8-bit Adam7-interlaced images: zune-png's author measured zune-png 1.67x faster there.
- You are choosing a PNG encoder for speed: the post gives no encoder numbers against libpng, only that png's fdeflate-based fast mode is far quicker than libpng's fastest setting.

## How it is fast

Decompression uses fdeflate, image-rs's own inflate tuned for PNG data. Unfiltering is written for auto-vectorization and since 0.18 runs in place, with smaller internal buffers so data stays in cache between inflate and unfilter. Adam7 de-interlacing was rewritten during the Chromium adoption, and the Adler-32 and CRC-32 checks use simd-adler32 and crc32fast, which now use AVX-512 and NEON.

## What it costs

- No hand-written SIMD: performance depends on what LLVM auto-vectorizes for the target.
- 0.18 changed the decoder API (BufRead + Seek readers, new streaming types), so upgrading from 0.17 is a breaking change.

## Problems with the evidence

- First-party: the post is by a png maintainer and the harness is by another image-rs maintainer. The independent zune-image run covers spng and zune-png but not libpng.
- The spng crate used is 0.1.0, which bundles libspng 0.6.3 from 2021, not the current 0.7.4. The libpng version is not stated.
- png is timed through image::load_from_memory, which adds the image crate's overhead; spng runs with Adler-32 checking turned off; gray+alpha images are skipped for every decoder.
- The zune-png in the corpus run is 0.5.0-rc1 from April 2024, not the 0.5.1 and 0.5.2 releases of 2026, so the margin over zune-png may be smaller today.
- No published numbers compare png 0.18 with earlier png releases; the post only says that a year earlier png was already the fastest PNG decoder.
- In Google's 2022 benchmark (png 0.17 era), spng was faster than png on images of 500x750 and larger (126% on 2000x3000), so the lead is recent.

## Evidence

<details>
<summary>27 quotes from the sources, checked 2026-12-05</summary>

> To avoid bias, we compare performance across all 2848 images from the independent, third-party QOI benchmark corpus that contains many different kinds of images.
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> Ryzen 9 7950X image-png: 410.8 MP/s (average) 339.9 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> zune-png: 394.6 MP/s (average) 313.2 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> libpng: 218.5 MP/s (average) 180.4 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> spng: 298.7 MP/s (average) 233.1 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> Apple M4 image-png: 387.7 MP/s (average) 310.5 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> zune-png: 327.6 MP/s (average) 253.7 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> libpng: 207.8 MP/s (average) 177.6 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> spng: 209.4 MP/s (average) 159.1 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> Note that the C implementations are built with zlib-ng to give them the best possible chance.
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> Right now image-png is confined to the baseline SSE2 instruction set.
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> Performing unfiltering in-place instead of copying data to another buffer first.
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> A year ago it was already the fastest PNG decoder in the world.
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> png = ["dep:png"]
>
> — [github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406…](https://github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406b15e/Cargo.toml)

> name = "zune-png" version = "0.5.0-rc1"
>
> — [github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede166…](https://github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede16633f6d251127/Cargo.lock)

> Includes a fast encoding mode powered by [fdeflate](https://crates.io/crates/fdeflate) that is dramatically faster than the fastest mode of libpng
>
> — [github.com/image-rs/image-png/blob/b2f10c6a7e3127d4aaf231f3eae731a3…](https://github.com/image-rs/image-png/blob/b2f10c6a7e3127d4aaf231f3eae731a33e6eb0bc/README.md)

> name = "png" version = "0.18.0"
>
> — [github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede166…](https://github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede16633f6d251127/Cargo.lock)

> let _ = image::load_from_memory(bytes).unwrap();
>
> — [github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede166…](https://github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede16633f6d251127/decode-png/src/main.rs)

> if let ColorType::La8 | ColorType::La16 = decoder.color_type() {
>
> — [github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede166…](https://github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede16633f6d251127/decode-png/src/main.rs)

> .with_context_flags(spng::ContextFlags::IGNORE_ADLER32)
>
> — [github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede166…](https://github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede16633f6d251127/decode-png/src/main.rs)

> spng = "0.1.0"
>
> — [github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede166…](https://github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede16633f6d251127/decode-png/Cargo.toml)

> | `0.1.0`         | [`0.6.3`]
>
> — [github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8…](https://github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8c99a2/README.md)

> Performance is typically on par with or better than libpng.
>
> — [github.com/image-rs/image-png/blob/b2f10c6a7e3127d4aaf231f3eae731a3…](https://github.com/image-rs/image-png/blob/b2f10c6a7e3127d4aaf231f3eae731a33e6eb0bc/README.md)

> |                                  | spng         | 297.4 ms    | 20.15 MiB/s       | 2.20× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                  | spng         | 541.2 ms    | 14.19 MiB/s       | 3.31× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | **PNG decoding interlaced 8bpp** | image-rs/png | 232.8 ms    | 43.33 MiB/s       | 1.67× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | venice-2000x3000.png | 128.9 | 102.4 | 126% |
>
> — [github.com/google/decoder-benchmarks-for-rust/blob/69a91163a6894dc4…](https://github.com/google/decoder-benchmarks-for-rust/blob/69a91163a6894dc4778ef061d42d18fc04a4a29e/README.md)

</details>

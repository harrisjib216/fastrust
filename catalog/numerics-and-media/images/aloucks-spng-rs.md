# spng (Rust bindings to libspng)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust bindings to C (libspng)` · `MIT OR Apache-2.0` · 🟡 stale

> Rust bindings to the C libspng decoder; its 3-5x lead over the png crate is from png 0.17, and png 0.18 now decodes faster than spng.

| | |
|---|---|
| **Beats** | The png crate (image-rs), the image crate's PNG decoder: png 0.17 in the README's January 2024 numbers, png 0.18 in the current comparisons |
| **Claimed result** | spng README: png_decode 1.7372 ms vs spng_decode 570.86 µs, and 312.45 µs with zlib-ng (3.0x and 5.6x) (ratios derived from page data). QOI corpus, megapixels per second (average): Ryzen 9 7950X image-png 410.8 vs spng 298.7; Apple M4 image-png 387.7 vs spng 209.4 (png 1.38x and 1.85x faster) (ratios derived from page data). zune-image run: image-rs/png 149.3 ms vs spng 297.4 ms on a baseline 8-bit image and 163.7 ms vs 541.2 ms at 16 bpp |
| **Workload** | The claim: criterion decode of one 380x287 8-bit RGBA PNG (spng/tests/test-002.png). The rebuttals: decoding every PNG of the QOI benchmark suite from memory (megapixels per second), and zune-image's criterion runs on baseline 8-bit, Adam7-interlaced, 16-bit and palette images. |
| **Metric** | time |
| **Hardware** | README run: not stated. QOI corpus run: AMD Ryzen 9 7950X and Apple M4. zune-image run: unspecified Darwin machine. |
| **Toolchain** | README: criterion, png 0.17, libspng 0.7.4, with and without zlib-ng. QOI corpus run: release build, rustc not stated, png 0.18.0 vs spng crate 0.1.0 (libspng 0.6.3) built with zlib-ng. zune-image run: png 0.18.1 vs spng 0.1.0. |
| **Measured** | 2026-06-18 |
| **Last commit** | 2024-11-26 |
| **Platforms** | Wherever the bundled libspng C sources build; optional zlib-ng backend |
| **Install** | cargo add spng |
| **Links** | [repository](https://github.com/aloucks/spng-rs) · [documentation](https://docs.rs/spng) · [benchmark](https://blog.image-rs.org/2026/06/18/png-adoption.html) |

## Verdict

The README's "~3-5x faster than the png crate" comes from one 380x287 RGBA image decoded against png 0.17. On the 2848-image QOI corpus png 0.18 decodes 1.38x faster than spng on a Ryzen 9 7950X and 1.85x faster on an Apple M4, and zune-png's author measured png 1.6x to 3.3x faster on four image types. Binding the C library no longer beats the default.

**Why tier B:** The contradicting numbers come from two parties independent of spng-rs and libspng (the image-rs maintainers, with a public harness and the CPUs stated, and zune-image's author on an unspecified Darwin machine), though both maintain competing Rust decoders. The README claim itself is a first-party criterion run with no hardware stated.

## Use it when

- You need the same libspng behaviour as a C or C++ part of your system, for example identical handling of malformed files; not for speed.

## Skip it when

- You want faster PNG decoding than image or png gives you; png 0.18 is faster on a broad corpus.
- You want to avoid a C build step and unsafe FFI in the PNG path.

## How it is fast

libspng is a C PNG decoder that reuses libpng's SIMD-optimized unfiltering code and decodes into a caller-provided buffer; with the zlib-ng feature its inflate is zlib-ng's SIMD-accelerated one. Against png 0.17 that was enough for a large lead on small images; png has since moved to fdeflate, in-place unfiltering and smaller buffers.

## What it costs

- C code behind FFI, so memory-safety bugs in the decoder are possible.
- The latest release is an alpha (0.2.0-alpha.3, August 2024) and the repository has been quiet since November 2024.

## Problems with the evidence

- Both rebuttals use spng crate 0.1.0, which bundles libspng 0.6.3; the README's numbers use the newer 0.2.0-alpha.3 with libspng 0.7.4, which no published head-to-head has re-measured against png 0.18.
- The README figure is one small image (380x287 RGBA) and was measured against png 0.17 in January 2024, before png's 2024-2025 decoder work.
- In Google's 2022 benchmark spng was faster than png 0.17 on images of 500x750 and larger (126% on 2000x3000) and slower on small ones, so the lead was always size-dependent.
- The QOI corpus run disabled spng's Adler-32 check, which favours spng, and was published by png's maintainers.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-05</summary>

> This [test image] is decoded ~ 3-5x faster than with the [png] crate.
>
> — [github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8…](https://github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8c99a2/README.md)

> png_decode              time:   [1.7354 ms 1.7372 ms 1.7392 ms]
>
> — [github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8…](https://github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8c99a2/README.md)

> spng_decode             time:   [569.27 µs 570.86 µs 572.45 µs]
>
> — [github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8…](https://github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8c99a2/README.md)

> spng_decode             time:   [311.84 µs 312.45 µs 313.13 µs] (--features=zlib-ng)
>
> — [github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8…](https://github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8c99a2/README.md)

> | `0.2.0-alpha.3` | [`0.7.4`]
>
> — [github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8…](https://github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8c99a2/README.md)

> | `0.1.0`         | [`0.6.3`]
>
> — [github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8…](https://github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8c99a2/README.md)

> png = "0.17"
>
> — [github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8…](https://github.com/aloucks/spng-rs/blob/d3f69ff2c5e5a0abcd3bb5f7b32d7eae7e8c99a2/spng-benchmarks/Cargo.toml)

> To avoid bias, we compare performance across all 2848 images from the independent, third-party QOI benchmark corpus that contains many different kinds of images.
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> Ryzen 9 7950X image-png: 410.8 MP/s (average) 339.9 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> spng: 298.7 MP/s (average) 233.1 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> Apple M4 image-png: 387.7 MP/s (average) 310.5 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> spng: 209.4 MP/s (average) 159.1 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> spng = "0.1.0"
>
> — [github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede166…](https://github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede16633f6d251127/decode-png/Cargo.toml)

> .with_context_flags(spng::ContextFlags::IGNORE_ADLER32)
>
> — [github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede166…](https://github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede16633f6d251127/decode-png/src/main.rs)

> | **PNG decoding baseline**        | image-rs/png | 149.3 ms    | 40.12 MiB/s       | 1.11× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                  | spng         | 297.4 ms    | 20.15 MiB/s       | 2.20× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | **PNG decoding  16 bpp**         | image-rs/png | 163.7 ms    | 46.92 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                  | spng         | 541.2 ms    | 14.19 MiB/s       | 3.31× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                  | spng         | 378.0 ms    | 26.69 MiB/s       | 2.71× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                  | spng         | 53.59 ms    | 97.27 MiB/s       | 1.89× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> name = "spng" version = "0.1.0"
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/Cargo.lock)

> | venice-2000x3000.png | 128.9 | 102.4 | 126% |
>
> — [github.com/google/decoder-benchmarks-for-rust/blob/69a91163a6894dc4…](https://github.com/google/decoder-benchmarks-for-rust/blob/69a91163a6894dc4778ef061d42d18fc04a4a29e/README.md)

</details>

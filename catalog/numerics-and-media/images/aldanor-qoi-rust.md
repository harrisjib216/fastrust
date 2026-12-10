# qoi (QOI image format encoder and decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust QOI codec; QOI encodes about 29x faster than libpng's PNG, but its decode lead shrinks against today's png crate and files are 16% larger.

| | |
|---|---|
| **Beats** | Lossless PNG through the png crate (the image crate's PNG codec); the format's own benchmark compares against libpng |
| **Claimed result** | qoi crate vs qoi.h on an Apple M1, 2846 images: decode 427.4 vs 282.9 Mp/s, encode 290.0 vs 225.3 Mp/s (1.51x and 1.29x) (ratios derived from page data). qoi.h vs libpng on an i7-6700K, grand total: decode 226.03 vs 66.56 mpps, encode 161.99 vs 5.54 mpps, size 463 vs 398 kb. That is 3.4x faster decode and 29x faster encode, with files 16% larger (derived from page data). png 0.18 on the same corpus: 410.8 MP/s on a Ryzen 9 7950X and 387.7 MP/s on an Apple M4, vs libpng 218.5 and 207.8 MP/s |
| **Workload** | Encoding and decoding the QOI benchmark suite (about 2,850 PNG screenshots, icons, photos and textures) to and from raw RGB/RGBA pixels, single-threaded; megapixels per second. |
| **Metric** | throughput |
| **Hardware** | qoi crate: Apple M1 laptop. qoi.h vs libpng: Intel i7-6700K. png 0.18: AMD Ryzen 9 7950X and Apple M4 |
| **Toolchain** | qoi crate: not stated. qoi.h vs libpng: gcc -O3, single-threaded |
| **Measured** | 2022-01-06 |
| **Last commit** | 2025-07-28 |
| **Platforms** | All Rust targets; no_std supported; no unsafe code |
| **Install** | cargo add qoi (also the image crate's QOI codec, on by default in image's default-formats) |
| **Links** | [repository](https://github.com/aldanor/qoi-rust) · [documentation](https://docs.rs/qoi) · [benchmark](https://github.com/aldanor/qoi-rust#benchmarks) |

## Verdict

QOI's encode lead is large: the format's 2021 benchmark has the C reference encoder 29x faster than libpng at the cost of files 16% larger. The decode lead of 3.4x was measured against libpng, which png 0.18 now beats 1.9x on the same image corpus, and png 0.18's 388-411 MP/s on newer CPUs is close to the qoi crate's 427 Mp/s on an M1. The one run that puts the qoi crate and the png crate on the same machine, by a competing encoder's authors on a loaded laptop, had qoi 0.4 encoding a 2560x1600 screenshot 9.5x faster than png's default but no faster than png's fdeflate Fast mode (12.0 against 13.2 ms best, 27.0 against 15.0 ms median).

**Why tier B:** First-party numbers: the crate's README states the CPU and corpus and ships its benchmark harness, but no rustc version or flags, and compares only with the C reference implementation; the PNG comparison comes from the format author's C benchmark. A November 2026 third-party run by a competing encoder's authors times the qoi crate against the png crate's encoder on one machine with CPU, OS and rustc stated, though on a loaded laptop and one synthetic image, and encode only.

## Use it when

- You write many lossless images and encode time matters more than file size, such as screenshots, frame dumps, caches or intermediate assets.
- You control both ends of the pipeline, so readers that only understand PNG are not a concern.

## Skip it when

- Files leave your system: browsers and most tools do not read QOI.
- Size matters more than speed: QOI files were 16% larger than libpng's on the reference corpus.
- Your workload is decode-only: png 0.18 decodes at a similar rate, and its fast encoding mode also narrows the encode gap.

## How it is fast

QOI is a byte-oriented lossless format: each pixel is coded as a run, an index into a 64-entry hash of recent colors, a small difference from the previous pixel, or a literal, in one pass with no entropy coder and no filter search. PNG encoders spend most of their time in Deflate's match search, which QOI skips entirely. The qoi crate adds a tight safe-Rust loop that runs faster than the C reference implementation.

## What it costs

- Larger files than PNG at default compression.
- A niche format with little support outside custom pipelines; no metadata, color profiles or 16-bit channels.

## Problems with the evidence

- The 29x encode figure compares the C reference encoder with libpng at default compression in 2021; png's fdeflate-based fast mode, which its README calls dramatically faster than libpng's fastest mode, has been measured against the qoi crate only in the third-party run described below.
- The qoi crate's numbers are from an Apple M1 in January 2022 against qoi.h, not against any PNG codec; the png 0.18 numbers are from a different harness on a Ryzen 9 7950X and an Apple M4, so they cannot be divided into a ratio.
- png 0.18 was timed through image::load_from_memory, which includes the image crate's overhead.
- The QOI page states the compression ratio is usually between libpng's and stb_image_write's; the gap depends heavily on image type.
- On 2026-11-29 the authors of cu-image, a competing screenshot encoder with its own QOI encoder, timed qoi 0.4 and png 0.18 encoding a synthetic 2560x1600 desktop on a 15-core Apple M5 Pro shared with about twenty other build jobs (rustc 1.98.1, fat LTO): qoi took 12.0 ms best and 27.0 ms median for 2.0 MiB, png's default 113.4 / 124.4 ms for 1.4 MiB and png's Fast mode 13.2 / 15.0 ms for 2.2 MiB; at 5120x2880 qoi took 45.6 ms best against 51.7 ms for png Fast. Decoding with the qoi crate was not compared.

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-10</summary>

>              decode:Mp/s  encode:Mp/s  decode:MB/s  encode:MB/s qoi.h              282.9        225.3        978.3        778.9 qoi-rust           427.4        290.0       1477.7       1002.9
>
> — [github.com/aldanor/qoi-rust/blob/81c14c4b637c326a801e40701460b654d4…](https://github.com/aldanor/qoi-rust/blob/81c14c4b637c326a801e40701460b654d46e8fbe/README.md)

> Benchmark timings were collected on an Apple M1 laptop.
>
> — [github.com/aldanor/qoi-rust/blob/81c14c4b637c326a801e40701460b654d4…](https://github.com/aldanor/qoi-rust/blob/81c14c4b637c326a801e40701460b654d46e8fbe/README.md)

> 2846 images from the suite provided upstream
>
> — [github.com/aldanor/qoi-rust/blob/81c14c4b637c326a801e40701460b654d4…](https://github.com/aldanor/qoi-rust/blob/81c14c4b637c326a801e40701460b654d46e8fbe/README.md)

> Grand total for images (AVG) decode ms encode ms decode mpps encode mpps size kb rate libpng: 7.0 83.8 66.56 5.54 398 24.2%
>
> — [qoiformat.org/benchmark/](https://qoiformat.org/benchmark/)

> qoi: 2.1 2.9 226.03 161.99 463 28.2%
>
> — [qoiformat.org/benchmark/](https://qoiformat.org/benchmark/)

> qoibench ran single threaded on an Intel i7-6700K and was compiled with
>
> — [qoiformat.org/benchmark/](https://qoiformat.org/benchmark/)

> The compression ratio is usually somewhere in between libpng and stbi_image_write, while throughput is a _lot_ higher.
>
> — [qoiformat.org/benchmark/](https://qoiformat.org/benchmark/)

> To avoid bias, we compare performance across all 2848 images from the independent, third-party QOI benchmark corpus that contains many different kinds of images.
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> Ryzen 9 7950X image-png: 410.8 MP/s (average) 339.9 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> libpng: 218.5 MP/s (average) 180.4 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> Apple M4 image-png: 387.7 MP/s (average) 310.5 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> libpng: 207.8 MP/s (average) 177.6 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> name = "png" version = "0.18.0"
>
> — [github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede166…](https://github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede16633f6d251127/Cargo.lock)

> let _ = image::load_from_memory(bytes).unwrap();
>
> — [github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede166…](https://github.com/fintelia/corpus-bench/blob/dd6b409ee7685bc5a47a238ede16633f6d251127/decode-png/src/main.rs)

> Includes a fast encoding mode powered by [fdeflate](https://crates.io/crates/fdeflate) that is dramatically faster than the fastest mode of libpng
>
> — [github.com/image-rs/image-png/blob/b2f10c6a7e3127d4aaf231f3eae731a3…](https://github.com/image-rs/image-png/blob/b2f10c6a7e3127d4aaf231f3eae731a33e6eb0bc/README.md)

> qoi = { version = "0.4", optional = true }
>
> — [github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406…](https://github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406b15e/Cargo.toml)

> Measured on 2026-11-29 from the code at the commit that last touched this file.
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> Apple M5 Pro (15 cores), 24 GB, macOS 26.6, rustc 1.98.1, release profile (fat LTO, `codegen-units = 1`).
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> About twenty other agents were compiling and testing Rust on it at the same time.
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> Times are best / median in ms, from the bake-off below.
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> | `png` 0.18 default (`Balanced`) | 113.4 / 124.4 | 1.4 MiB | 506.5 / 599.0 | 5.1 MiB |
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> | `png` 0.18 `Fast` (fdeflate) | 13.2 / 15.0 | 2.2 MiB | 51.7 / 58.8 | 8.3 MiB |
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

> | `qoi` 0.4 | 12.0 / 27.0 | 2.0 MiB | 45.6 / 50.4 | 7.3 MiB |
>
> — [raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51b…](https://raw.githubusercontent.com/samfiainc/Computer-Use/9527fee941cd5ca51be65f919e4a2158e60dba13/crates/cu-image/BENCHMARKS.md)

</details>

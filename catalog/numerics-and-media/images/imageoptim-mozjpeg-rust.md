# mozjpeg (MozJPEG/libjpeg-turbo bindings, decoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust bindings to C (MozJPEG, a libjpeg-turbo fork)` · `IJG` · 🟢 active

> Rust bindings to MozJPEG's libjpeg-turbo decoder; 1.1-1.3x faster than the image crate's zune-jpeg on baseline JPEGs, about even on progressive ones.

| | |
|---|---|
| **Beats** | zune-jpeg 0.5, the JPEG decoder of image 0.25 |
| **Claimed result** | Decode time, mozjpeg vs zune-jpeg: baseline 50.00 vs 54.83 ms, horizontal subsampling 41.06 vs 50.68 ms, HV subsampling 36.28 vs 48.31 ms, vertical subsampling 40.84 vs 54.55 ms, grayscale output 28.64 vs 37.96 ms (mozjpeg 1.097x, 1.23x, 1.33x, 1.34x and 1.33x faster); progressive 121.2 vs 110.3 ms (zune-jpeg 1.099x faster), progressive HV subsampling 95.18 vs 98.16 ms (mozjpeg 1.031x faster) |
| **Workload** | Decoding single JPEG files from memory to interleaved RGB (one test decodes the colour image to grayscale): a baseline image without subsampling, horizontally, vertically and 4:2:0 subsampled versions, and progressive versions of each; criterion with a 20-second measurement time. |
| **Metric** | time |
| **Hardware** | Not stated (Darwin) |
| **OS** | Darwin (macOS) |
| **Toolchain** | criterion; mozjpeg 0.10.13 (mozjpeg-sys 2.2.3) vs zune-jpeg from the zune-image repository (0.5.16 pre-release); rustc version not stated |
| **Measured** | 2026-09-21 |
| **Last commit** | 2026-02-04 |
| **Platforms** | Wherever mozjpeg-sys can build the bundled MozJPEG sources; SIMD via nasm on x86 (default nasm_simd feature) |
| **Install** | cargo add mozjpeg |
| **Links** | [repository](https://github.com/ImageOptim/mozjpeg-rust) · [documentation](https://docs.rs/mozjpeg) · [benchmark](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md) |

## Verdict

In zune-jpeg's author's own run, mozjpeg's libjpeg-turbo-derived decoder was 1.10x to 1.34x faster than zune-jpeg on baseline, subsampled and grayscale-output decodes, but progressive JPEGs were a wash (zune-jpeg up to 1.10x faster, mozjpeg at most 1.03x faster). The gain is real for baseline JPEGs but modest, and it costs a C library with panic-based error handling.

**Why tier B:** Measured by zune-jpeg's author, independent of MozJPEG and the bindings and reporting a result against his own decoder; the criterion code is public, but the machine is identified only as Darwin and no rustc version is stated.

## Use it when

- You decode large volumes of baseline (non-progressive) chroma-subsampled JPEGs and a 10-30% decode saving matters more than a C dependency.
- You also want MozJPEG's encoder, which is the main reason to use this crate.

## Skip it when

- Your JPEGs are mostly progressive (common on the web): the two decoders were within 10% and zune-jpeg won the 4:4:4 case.
- You build with panic=abort: the crate reports libjpeg errors by unwinding, so any corrupt JPEG aborts the process.
- You decode through image and want no C code: zune-jpeg is already the default.

## How it is fast

MozJPEG inherits libjpeg-turbo's decoder, with hand-written SIMD assembly (SSE2/AVX2 through nasm on x86, NEON on ARM) for the inverse DCT, chroma upsampling and colour conversion, which are the stages subsampled JPEGs stress most. zune-jpeg has SIMD paths too, which is why the gap is small.

## What it costs

- C code behind FFI, with errors signalled by panics that must be caught with catch_unwind.
- Needs a C compiler (and nasm for x86 SIMD) at build time.
- IJG license plus Zlib and BSD-3-Clause terms in mozjpeg-sys, rather than MIT or Apache-2.0.

## Problems with the evidence

- One run on an unspecified Darwin machine (CPU not named), with no Linux or Windows numbers alongside.
- The zune-jpeg tested is a pre-release from the repository, newer than the 0.5.x versions image 0.25.10 requires at minimum.
- The grayscale test converts a colour JPEG to grayscale output rather than decoding a grayscale file.
- In Google's 2022 benchmark libjpeg-turbo (via turbojpeg) was 1.4x to 5.5x faster than jpeg-decoder, image's JPEG decoder at the time; switching image to zune-jpeg closed most of that gap.

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-05</summary>

> | Benchmark | Library | Darwin Time | Darwin Throughput | Darwin Comparison |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | **No sampling Baseline decode**         | mozjpeg                      | 50.00 ms    | 24.30 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                         | zune-jpeg                    | 54.83 ms    | 22.16 MiB/s       | 1.097× slower     |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | **Horizontal Sub Sampling**             | mozjpeg                      | 41.06 ms    | 26.09 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                         | zune-jpeg                    | 50.68 ms    | 21.14 MiB/s       | 1.23× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | **HV sampling**                         | mozjpeg                      | 36.28 ms    | 26.93 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                         | zune-jpeg                    | 48.31 ms    | 20.23 MiB/s       | 1.33× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | **Vertical sub sampling**               | mozjpeg                      | 40.84 ms    | 26.10 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                         | zune-jpeg                    | 54.55 ms    | 19.54 MiB/s       | 1.34× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | **Grayscale decoding**                  | mozjpeg                      | 28.64 ms    | 42.43 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                         | zune-jpeg                    | 37.96 ms    | 32.01 MiB/s       | 1.33× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | **No sampling Progressive decoding**    | mozjpeg                      | 121.2 ms    | 10.92 MiB/s       | 1.099× slower     |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                         | zune-jpeg                    | 110.3 ms    | 11.99 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | **Progressive HV sampling**             | mozjpeg                      | 95.18 ms    | 12.04 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                         | zune-jpeg                    | 98.16 ms    | 11.67 MiB/s       | 1.031× slower     |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> let d = mozjpeg::Decompress::with_markers(mozjpeg::ALL_MARKERS)
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benches/decode_jpeg.rs)

> c.measurement_time(Duration::from_secs(20))
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benches/decode_jpeg.rs)

> name = "mozjpeg" version = "0.10.13"
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/Cargo.lock)

> jpeg = ["dep:zune-core", "dep:zune-jpeg"]
>
> — [github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406…](https://github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406b15e/Cargo.toml)

> This library adds a safe(r) interface on top of libjpeg-turbo and MozJPEG for reading and writing well-compressed JPEG images.
>
> — [github.com/ImageOptim/mozjpeg-rust/blob/6166db88da4580338c8f7f4d38d…](https://github.com/ImageOptim/mozjpeg-rust/blob/6166db88da4580338c8f7f4d38d8ab9a2d9b7313/README.md)

> In crates compiled with `panic=abort` setting, any JPEG error will abort the process.
>
> — [github.com/ImageOptim/mozjpeg-rust/blob/6166db88da4580338c8f7f4d38d…](https://github.com/ImageOptim/mozjpeg-rust/blob/6166db88da4580338c8f7f4d38d8ab9a2d9b7313/README.md)

> | venice-2000x3000.jpg | 126.2 | 84.25 | 150% |
>
> — [github.com/google/decoder-benchmarks-for-rust/blob/69a91163a6894dc4…](https://github.com/google/decoder-benchmarks-for-rust/blob/69a91163a6894dc4778ef061d42d18fc04a4a29e/README.md)

> | venice-10x15.jpg | 0.1101 | 0.01993 | 552% |
>
> — [github.com/google/decoder-benchmarks-for-rust/blob/69a91163a6894dc4…](https://github.com/google/decoder-benchmarks-for-rust/blob/69a91163a6894dc4778ef061d42d18fc04a4a29e/README.md)

</details>

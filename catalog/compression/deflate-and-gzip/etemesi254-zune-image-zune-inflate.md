# zune-inflate (DEFLATE/zlib/gzip decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0 OR Zlib` · 🟢 active

> Pure-Rust whole-buffer inflate modelled on libdeflate: about 1.85x faster than flate2/miniz_oxide on zlib data, level on gzip, and 1.5x to 2.5x slower than libdeflate.

| | |
|---|---|
| **Beats** | flate2 1.1.5 on miniz_oxide 0.8.9 through read::ZlibDecoder / GzDecoder (labelled 'flate/zlib-ng' in the results), and libdeflate through libdeflater 1.25.0 |
| **Claimed result** | Decode time, flate2 vs zune-inflate vs libdeflate: enwiki zlib 123.1 / 65.40 / 37.99 ms, PNG zlib stream 101.5 / 54.85 / 35.83 ms (zune-inflate 1.88x and 1.85x faster than flate2, 1.72x and 1.53x slower than libdeflate); tokio source gzip 37.48 / 36.33 / 21.88 ms, rustdoc JSON gzip 3.95 / 3.85 / 1.54 ms (1.03x faster than flate2, 1.66x and 2.51x slower than libdeflate) (ratios derived from page data) |
| **Workload** | Whole-buffer decompression of a zlib-compressed slice of English Wikipedia, a PNG's zlib stream, the tokio source tarball (gzip) and image-rs rustdoc JSON (gzip); criterion time per file. |
| **Metric** | time |
| **Hardware** | Not stated (Darwin) |
| **OS** | Darwin (macOS) |
| **Measured** | 2026-09-21 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Any; pure Rust with no SIMD intrinsics; no_std with alloc |
| **Install** | cargo add zune-inflate |
| **Links** | [repository](https://github.com/etemesi254/zune-image) · [documentation](https://docs.rs/zune-inflate) · [benchmark](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md) |

## Verdict

Against flate2's default miniz_oxide backend it is about 1.85x faster on zlib streams but only about 3% faster on gzip files, and libdeflate, the design it ports, is 1.53x to 2.51x faster than it on every input. The results also label the flate2 baseline as zlib-ng, which the lockfile does not support.

**Why tier C:** First-party criterion results; the benchmark code is public but the machine is identified only as Darwin, with no CPU or rustc version.

## Use it when

- You decompress zlib data held fully in memory (PNG IDAT, zlib blobs) and want pure Rust without unsafe
- You know or can bound the output size and can pass it as a size hint

## Skip it when

- You need streaming decompression or real compression levels; the README lists streaming as unsupported, and flate2 does both
- Raw speed matters more than avoiding C: libdeflate (libdeflater) was faster on every input
- Your data is gzip: the gain over flate2 was about 3%

## How it is fast

A port of libdeflate's approach: decode the whole buffer at once into a pre-sized output, refill a 64-bit bit buffer with one little-endian load, decode literals and lengths from packed lookup-table entries, and copy matches with over-wide fixed-size copies in a fast loop that only runs when there is slack at both ends. Not supporting streaming removes the sliding-window bookkeeping a streaming inflater needs.

## What it costs

- Whole-buffer API: input and output must fit in memory
- Compression is only a simple encoder (added in 0.2.54)
- Output is capped by a configurable limit (1 GiB by default)

## Problems with the evidence

- The flate2 rows are labelled 'flate/zlib-ng', but the benchmark crate enables no flate2 backend feature and the lockfile resolves flate2 1.1.5 to miniz_oxide 0.8.9; miniz_oxide 0.9 and flate2's zlib-rs backend were not measured
- flate2 reads through a streaming Read into a growing Vec, while zune-inflate gets a 50 MiB size hint and libdeflate a preallocated 50 MiB buffer
- Single first-party run on an unspecified Darwin machine; no x86_64 numbers are published alongside
- The benchmark builds zune-inflate from the workspace (version string 0.2.0, with commits through November 2026); the newest release on crates.io is 0.2.54 from April 2023, so `cargo add` gets older code than was measured

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-05</summary>

> | Benchmark                                | Library       | Darwin Time | Darwin Throughput | Darwin Comparison |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> | **enwiki zlib decoding**                 | flate/zlib-ng | 123.1 ms    | 108.2 MiB/s       | 3.24× slower      |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> |                                          | libdeflate    | 37.99 ms    | 350.6 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> |                                          | zune-inflate  | 65.40 ms    | 203.6 MiB/s       | 1.72× slower      |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> | **gzip decoding, image-rs rustdoc json** | flate/zlib-ng | 3.95 ms     | 101.5 MiB/s       | 2.57× slower      |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> |                                          | libdeflate    | 1.54 ms     | 261.0 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> |                                          | zune-inflate  | 3.85 ms     | 104.1 MiB/s       | 2.51× slower      |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> | **gzip decoding, tokio-rs source code**  | flate/zlib-ng | 37.48 ms    | 339.2 MiB/s       | 1.71× slower      |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> |                                          | libdeflate    | 21.88 ms    | 581.2 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> |                                          | zune-inflate  | 36.33 ms    | 349.9 MiB/s       | 1.66× slower      |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> | **zlib decoding-png zlib**               | flate/zlib-ng | 101.5 ms    | 116.3 MiB/s       | 2.83× slower      |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> |                                          | libdeflate    | 35.83 ms    | 329.3 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> |                                          | zune-inflate  | 54.85 ms    | 215.1 MiB/s       | 1.53× slower      |
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benchmark-results.md)

> flate2 = { version = "1.0.25", default-features = false }
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/Cargo.toml)

> name = "flate2" version = "1.1.5" source = "registry+https://github.com/rust-lang/crates.io-index" checksum = "bfe33edd8e85a12a67454e37f8c75e730830d83e313556ab9ebf9ee7fbeb3bfb" dependencies = [  "crc32fast",  "miniz_oxide 0.8.9", ]
>
> — [github.com/etemesi254/zune-image/blob/0875e779240db6863e9220c76a4b1…](https://github.com/etemesi254/zune-image/blob/0875e779240db6863e9220c76a4b1c6017179dd8/Cargo.lock)

> let mut deflater = flate2::read::ZlibDecoder::new(Cursor::new(bytes));
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benches/decode_inflate.rs)

> let options = zune_inflate::DeflateOptions::default().set_size_hint((1 << 20) * 50);
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benches/decode_inflate.rs)

> group.bench_function("flate/zlib-ng", |b| {
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/benchmarks/benches/decode_inflate.rs)

> The implementation is heavily based on Eric Biggers [libdeflate] and hence has similar characteristics.
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/crates/zune-inflate/README.md)

> There's actually nothing riding in for us, except...it's wickedly fast...
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/crates/zune-inflate/README.md)

> name = "zune-inflate" version = "0.2.0"
>
> — [github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7…](https://github.com/etemesi254/zune-image/blob/1cb5863675ee5a05d04d2dbec3dd7b0b720f489e/crates/zune-inflate/Cargo.toml)

</details>

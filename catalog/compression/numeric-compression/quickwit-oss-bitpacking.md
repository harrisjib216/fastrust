# bitpacking (SIMD integer bit-packing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Integer and float compression](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of Lemire's simdcomp: SIMD bit-packing of u32 blocks, 3x-5x faster than its own scalar format in a 2018 benchmark.

| | |
|---|---|
| **Beats** | The crate's own scalar BitPacker1x (plain concatenated bit-packing of 32-integer blocks) |
| **Claimed result** | On an i5-8250U, one thread: BitPacker4x (SSE3) compress 5.3 vs 1.4 billions int/s and decompress 5.5 vs 1.8 billions int/s for scalar BitPacker1x; BitPacker8x (AVX2) compress 7 and decompress 6.5 billions int/s. Delta coding: 4x decompress_delta 5 vs 1.4 billions int/s, but 8x compress_delta 600 millions int/s vs 1.0 billions int/s for 1x. Ratios 3.8x-5.0x pack, 3.1x-3.6x unpack, 0.6x for AVX2 delta pack (derived from page data) |
| **Workload** | Packing and unpacking blocks of u32 at fixed bit widths (32, 128 or 256 integers per block for 1x, 4x and 8x), plain and delta-coded; synthetic blocks where every value is the same power of two. |
| **Metric** | throughput (integers per second) |
| **Hardware** | Intel Core i5-8250U @ 1.60GHz laptop, one thread |
| **Measured** | 2018-04 |
| **Last commit** | 2026-10-06 |
| **Platforms** | Any Rust target; SSE3 and AVX2 on x86_64 and NEON on aarch64 with runtime detection, scalar fallback elsewhere |
| **Install** | cargo add bitpacking |
| **Links** | [repository](https://github.com/quickwit-oss/bitpacking) · [documentation](https://docs.rs/bitpacking) · [benchmark](https://github.com/quickwit-oss/bitpacking/blob/bb6341a3e160f3566351b47e4b0dee6a17f80a39/README.md) |

## Verdict

The SIMD formats packed 3.8x to 5x and unpacked 3.1x to 3.6x faster than the scalar format, but only in a 2018 run on synthetic blocks of constant values. BitPacker8x's delta compression was slower than scalar.

**Why tier C:** First-party README table with the laptop CPU named; the bench code is public but no rustc version or flags are given, and the numbers predate the current bench.

## Use it when

- Posting lists, doc IDs, sorted IDs or other u32 arrays of small or delta-coded integers, as in tantivy
- You decode far more often than you encode and want billions of integers per second per core

## Skip it when

- Your integers are not u32, or a few outliers make every block wide; bit-packing pays the widest value's width for the whole block
- You need a general-purpose numeric codec; pco or zstd will compress floats and irregular data much better
- You use BitPacker8x for delta compression; it measured slower than the scalar format

## How it is fast

Values in a block are stored in the fewest bits that fit the block's largest value. BitPacker4x and 8x interleave the bits of 4 or 8 integers so one SSE3 or AVX2 shift-and-mask instruction packs or unpacks a whole lane group, with the code for each bit width fully unrolled; the CPU check runs once at construction and falls back to a scalar version of the same format.

## What it costs

- BitPacker1x, 4x and 8x write incompatible formats, so the block layout is fixed once data is stored
- Fixed block sizes of 32, 128 or 256 integers; the tail of an array needs separate handling
- unsafe SIMD intrinsics and unaligned pointer reads throughout

## Problems with the evidence

- Numbers date from April 2018 and were not rerun on a current rustc or a current CPU
- Synthetic input: each block repeats one power of two, ten blocks per sample
- The baseline is the crate's own scalar format; there is no comparison with simdcomp in C or with another Rust crate

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> The following benchmarks have been run on one thread on my laptop's CPU: Intel(R) Core(TM) i5-8250U CPU @ 1.60GHz.
>
> — [github.com/quickwit-oss/bitpacking/blob/bb6341a3e160f3566351b47e4b0…](https://github.com/quickwit-oss/bitpacking/blob/bb6341a3e160f3566351b47e4b0dee6a17f80a39/README.md)

> ### BitPacker1x | operation | throughput | |:-----------------|:---------------------| | compress | 1.4 billions int/s | | compress_delta | 1.0 billions int/s | | decompress | 1.8 billions int/s | | decompress_delta | 1.4 billions int/s |
>
> — [github.com/quickwit-oss/bitpacking/blob/bb6341a3e160f3566351b47e4b0…](https://github.com/quickwit-oss/bitpacking/blob/bb6341a3e160f3566351b47e4b0dee6a17f80a39/README.md)

> ## BitPacker4x (assuming SSE3 instructions are available) | operation | throughput | |:-----------------|:-------------------| | compress | 5.3 billions int/s | | compress_delta | 2.8 billions int/s | | decompress | 5.5 billions int/s | | decompress_delta | 5 billions int/s |
>
> — [github.com/quickwit-oss/bitpacking/blob/bb6341a3e160f3566351b47e4b0…](https://github.com/quickwit-oss/bitpacking/blob/bb6341a3e160f3566351b47e4b0dee6a17f80a39/README.md)

> ## BitPacker8x (assuming AVX2 instructions are available) | operation | throughput | |:-----------------|:-------------------| | compress | 7 billions int/s | | compress_delta | 600 millions int/s | | decompress | 6.5 billions int/s | | decompress_delta | 5.6 billions int/s |
>
> — [github.com/quickwit-oss/bitpacking/blob/bb6341a3e160f3566351b47e4b0…](https://github.com/quickwit-oss/bitpacking/blob/bb6341a3e160f3566351b47e4b0dee6a17f80a39/README.md)

> This crate is a **Rust port of [Daniel Lemire's simdcomp C library](https://github.com/lemire/simdcomp)**.
>
> — [github.com/quickwit-oss/bitpacking/blob/bb6341a3e160f3566351b47e4b0…](https://github.com/quickwit-oss/bitpacking/blob/bb6341a3e160f3566351b47e4b0dee6a17f80a39/README.md)

</details>

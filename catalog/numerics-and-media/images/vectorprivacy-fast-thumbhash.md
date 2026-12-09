# fast-thumbhash (ThumbHash image placeholder encoder and decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rewrite of the thumbhash crate's ThumbHash encoder and decoder; the author measured both about 12x faster on a 100x75 image, with perceptually identical but not bit-identical hashes.

| | |
|---|---|
| **Beats** | The thumbhash crate 0.1, the Rust port of Evan Wallace's ThumbHash reference |
| **Claimed result** | 100x75 RGBA, 10,000 iterations: encode 172.7 µs (thumbhash) vs 14.4 µs, 12.0x; decode 18.3 µs vs 1.5 µs, 12.4x. The README also puts BlurHash encoding at ~180 µs against 14 µs |
| **Workload** | Encoding one 100x75 RGBA image to a ThumbHash and decoding a hash back to pixels, 10,000 iterations each |
| **Metric** | time per operation (µs) |
| **Hardware** | Apple M-series (model not stated) |
| **OS** | macOS (implied, not stated) |
| **Measured** | 2026-02-21 |
| **Last commit** | 2026-02-21 |
| **Platforms** | Any Rust target (pure Rust, no dependencies) |
| **Install** | cargo add fast-thumbhash |
| **Links** | [repository](https://github.com/vectorprivacy/fast-thumbhash) · [documentation](https://docs.rs/fast-thumbhash) · [benchmark](https://github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d2a0c560e29f0b8ed38/README.md) |

## Verdict

The README's table has encoding a 100x75 RGBA image in 14.4 µs against 172.7 µs for thumbhash, and decoding in 1.5 µs against 18.3 µs, about 12x both ways, and the listed changes (separable DCT, Chebyshev cosine recurrence, stack buffers) are the kind that cut the work by that much. The numbers are the author's single table with no harness in the repository.

**Why tier C:** First-party; the README gives one table for one image size on an unnamed Apple M-series chip, with no benchmark code in the repository, no rustc version and no flags.

## Use it when

- You generate ThumbHash placeholders for many images on a server, for example at upload time
- You decode many hashes on the client and want the cheapest possible preview

## Skip it when

- You need hashes byte-identical to other ThumbHash implementations, for example to compare or deduplicate stored hashes
- Placeholders are generated once per image and the 170 µs encode is already negligible

## How it is fast

The encoder splits the 2D DCT into two 1D passes (about 3x fewer multiply-adds), builds cosine tables with a Chebyshev recurrence instead of one cos() call per pixel, keeps all buffers on the stack, averages colours in integers and skips alpha work for opaque images. The decoder precomputes per-column contributions and accumulates rows in a loop that auto-vectorizes. Inner loops use get_unchecked to drop bounds checks.

## What it costs

- Uses unsafe get_unchecked in the inner loops, where thumbhash is safe code
- Hashes differ slightly from the reference implementation's

## Problems with the evidence

- One image size on an unnamed Apple chip; no benchmark harness is in the repository, so the numbers cannot be rerun as published
- Output is not bit-identical to thumbhash: the README reports sub-nibble AC differences and pixel deltas of 2 to 3 out of 255 after decoding
- The BlurHash comparison (~180 µs) names no BlurHash implementation or setup
- A new crate (three commits, all on 2026-02-21) with little use so far

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> Benchmarked on Apple M-series, 100x75 RGBA input, 10,000 iterations:
>
> — [github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d…](https://github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d2a0c560e29f0b8ed38/README.md)

> | Encode    | 172.7 µs    | 14.4 µs           | **12.0x** | | Decode    | 18.3 µs     | 1.5 µs            | **12.4x** |
>
> — [github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d…](https://github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d2a0c560e29f0b8ed38/README.md)

> | **Encode speed** | ~180 µs | **14 µs** (12x faster) |
>
> — [github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d…](https://github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d2a0c560e29f0b8ed38/README.md)

> `fast-thumbhash` is a **perceptually identical** replacement — not bit-identical.
>
> — [github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d…](https://github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d2a0c560e29f0b8ed38/README.md)

> Both paths use `unsafe get_unchecked` to eliminate bounds checks in inner loops.
>
> — [github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d…](https://github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d2a0c560e29f0b8ed38/README.md)

> thumbhash = "0.1"
>
> — [github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d…](https://github.com/vectorprivacy/fast-thumbhash/blob/9e949a22693ae0823e8d2d2a0c560e29f0b8ed38/Cargo.toml)

</details>

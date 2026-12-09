# zx0 (Rust ZX0 compressor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🔴 abandoned

> Pure-Rust port of the ZX0 8-bit compressor, said to be about 40% faster than the C original; salvador is orders of magnitude faster still.

| | |
|---|---|
| **Beats** | Einar Saukas' reference ZX0 compressor in C |
| **Claimed result** | about 40% faster compared to the original C-based implementation |
| **Workload** | Compressing a small Rust source file with default settings, 10 runs each for the C reference and the Rust port |
| **Metric** | Compression time |
| **Measured** | 2022-06 |
| **Last commit** | 2022-06-22 |
| **Platforms** | Any (pure Rust) |
| **Install** | cargo add zx0 (or cargo install zx0 for the CLI) |
| **Links** | [repository](https://github.com/thedjinn/zx0-rs) · [documentation](https://docs.rs/zx0) · [benchmark](https://github.com/thedjinn/zx0-rs/blob/021192858c195fb2d479b81bd3d63ec45999f624/README.md) |

## Verdict

"About 40% faster" than the reference C compressor is stated without timings, and the bundled benchmark compresses one file (the crate's own src/lib.rs) ten times. More importantly, the reference zx0 packer is not the fast option for this format: salvador, a C compressor for the same ZX0 bitstream, says it is several orders of magnitude faster than zx0 with output within 0.02% on average, which dwarfs a 40% gain.

**Why tier C:** First-party; a benchmark example comparing against the bundled C reference is in the repository, but no figures, hardware or toolchain are given.

## Use it when

- You want ZX0 compression inside a Rust build tool without a C toolchain
- Thread-safe, leak-free compression of many small assets in parallel

## Skip it when

- Compression speed matters: salvador (C) produces near-identical output several orders of magnitude faster

## How it is fast

The same optimal-parse algorithm as the C original, with tighter data structures and no global state, so it can also run on several threads compressing different files.

## What it costs

- Still the quadratic-time optimal parser of the reference, only constant factors improved

## Problems with the evidence

- No timings published; benchmark is one small input
- Baseline is the slow optimal reference packer, not the fastest ZX0 compressor

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> The algorithm provided in this crate is a more optimized variant of the original C-based implementation, and is therefore about 40% faster compared to the original.
>
> — [github.com/thedjinn/zx0-rs/blob/021192858c195fb2d479b81bd3d63ec4599…](https://github.com/thedjinn/zx0-rs/blob/021192858c195fb2d479b81bd3d63ec45999f624/README.md)

> let input = std::fs::read("src/lib.rs").unwrap();
>
> — [github.com/thedjinn/zx0-rs/blob/021192858c195fb2d479b81bd3d63ec4599…](https://github.com/thedjinn/zx0-rs/blob/021192858c195fb2d479b81bd3d63ec45999f624/examples/benchmark.rs)

> The tool outputs compressed files that are within 0.02% on average, of the files produced by the zx0 packer itself. The compressor is, however, several orders of magnitude faster
>
> — [github.com/emmanuel-marty/salvador/blob/1662b625a8dcd6f3f7e3491c888…](https://github.com/emmanuel-marty/salvador/blob/1662b625a8dcd6f3f7e3491c88840611776533f5/README.md)

</details>

# ruzstd (pure-Rust zstd)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust zstd decoder and partial encoder; 1.4x to 3.5x slower than the C library behind the zstd crate.

| | |
|---|---|
| **Beats** | The zstd crate's bindings to the C reference zstd library |
| **Claimed result** | None: decoder about 3.5 times slower than C zstd on enwik9 and about 1.4 times slower on less compressible data; libzstd-rs-sys decompression a few percent (~3%) slower than C by default. |
| **Workload** | Decoding enwik9.zst and an Ubuntu ISO compressed with zstd, from a ramfs. |
| **Metric** | time |
| **Measured** | 2019 |
| **Adoption** | 455 stars |
| **Last commit** | 2026-10-16 |
| **Platforms** | Any Rust target (pure Rust, no C toolchain) |
| **Install** | cargo add ruzstd |
| **Links** | [repository](https://github.com/KillingSpark/zstd-rs) · [documentation](https://docs.rs/ruzstd) · [benchmark](https://github.com/KillingSpark/zstd-rs/blob/da53f315692c1340c5e4d0998e249c1ff2372053/Readme.md) |

## Verdict

No pure-Rust zstd beats the C bindings. ruzstd's own README puts its decoder 1.4x to 3.5x slower, its encoder lacks the default level, and Trifecta's newer libzstd-rs-sys port is about 3% slower than C by default.

**Why tier B:** The README figures are first-party, taken with the time utility and no hardware or compiler stated, but two third parties that build competing zstd codecs (yolowzstd on a stated i7-10700 with crate versions locked, and shiguredo's WebAssembly bench on GitHub Actions) independently measured ruzstd decoding 2.5x to 4.4x slower than C zstd.

## Use it when

- You need zstd decoding on wasm, no_std or targets without a C toolchain and can accept slower decoding

## Skip it when

- Speed matters: use the zstd crate (C bindings)
- You need compression levels beyond Fastest; Default and higher are not implemented

## How it is fast

It is not faster. It is a clean-room Rust implementation of RFC 8878 without the C library's hand-tuned decoding loops; its value is portability and no C toolchain.

## What it costs

- Encoder supports only uncompressed and Fastest (about level 1) blocks
- libzstd-rs-sys can match C only with an unsafe-performance-experimental flag that drops four bounds checks

## Problems with the evidence

- The README's speed figures date from 2019 and were not rerun for later releases
- Single-run time measurements with no hardware named
- Two independent 2026 runs by authors of competing zstd implementations agree: yolowzstd's README (i7-10700, single core, Silesia, rustc 1.99) has ruzstd 0.9.1 decoding at 305.1 and 319.5 MB/s against C libzstd 1.5.7's 1,356.0 and 1,216.9 MB/s at levels 3 and 19 (about 4.4x and 3.8x slower, derived from page data), and shiguredo's WebAssembly bench (GitHub Actions, Chromium 159) has it decoding Silesia at 208.1 MiB/s against 522.6 MiB/s for the Emscripten build of C zstd.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

> In terms of speed, `ruzstd` is behind the original C implementation
>
> — [github.com/KillingSpark/zstd-rs/blob/da53f315692c1340c5e4d0998e249c…](https://github.com/KillingSpark/zstd-rs/blob/da53f315692c1340c5e4d0998e249c1ff2372053/Readme.md)

> decoding the same enwik9.zst file from a ramfs
>
> — [github.com/KillingSpark/zstd-rs/blob/da53f315692c1340c5e4d0998e249c…](https://github.com/KillingSpark/zstd-rs/blob/da53f315692c1340c5e4d0998e249c1ff2372053/Readme.md)

> my decoder is about 3.5 times slower.
>
> — [github.com/KillingSpark/zstd-rs/blob/da53f315692c1340c5e4d0998e249c…](https://github.com/KillingSpark/zstd-rs/blob/da53f315692c1340c5e4d0998e249c1ff2372053/Readme.md)

> my decoder comes close to only being 1.4 times slower.
>
> — [github.com/KillingSpark/zstd-rs/blob/da53f315692c1340c5e4d0998e249c…](https://github.com/KillingSpark/zstd-rs/blob/da53f315692c1340c5e4d0998e249c1ff2372053/Readme.md)

> It also provides a compressor which is usable, but it does not yet reach the speed, ratio or configurability of the original zstd library.
>
> — [github.com/KillingSpark/zstd-rs/blob/da53f315692c1340c5e4d0998e249c…](https://github.com/KillingSpark/zstd-rs/blob/da53f315692c1340c5e4d0998e249c1ff2372053/Readme.md)

> By default decompression performance of our implementation is a few percent slower than the C reference implementation.
>
> — [trifectatech.org/blog/announcing-zstandard-in-rust/](https://trifectatech.org/blog/announcing-zstandard-in-rust/)

> For most users a ~3% performance regression is likely an acceptable price to pay for increased memory safety.
>
> — [trifectatech.org/blog/announcing-zstandard-in-rust/](https://trifectatech.org/blog/announcing-zstandard-in-rust/)

> | Workload (`MB/s ↑` / Ratio `↑`) | `yolowzstd` | `c_libzstd` | `rust-zstd` | `zstd-pure-rs` | `structured-zstd` | `zstd-rs` | `oxiarc-zstd` | `ruzstd` |
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> | **Decode L3 streams** | **1,110.7** | 1,356.0 | 1,204.2 | 1,038.7 | 1,003.8 | 684.2 | 368.2 | 305.1 |
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> | **Decode L19 streams** | **1,068.3** | 1,216.9 | 1,093.1 | 1,026.7 | 914.0 | 636.3 | 359.9 | 319.5 |
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> **Other Rust Zstd crates**: `structured-zstd 0.3.0`, `zstd-rs 0.1.0`, `oxiarc-zstd 0.4.2`, `ruzstd 0.9.1`
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/benchmarks/README.md)

> **CPU model**: Intel(R) Core(TM) i7-10700 CPU @ 2.90 GHz
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/benchmarks/README.md)

> | `bokuweb/zstd-wasm` (レベル 1) |        212.9 |                0.365 |        522.6 | | `ruzstd` (`Fastest`)           |         55.2 |                0.442 |        208.1 |
>
> — [github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deac…](https://github.com/shiguredo/zstd-rs/blob/6fcc490dbf50fd60282db18ea10d3deacf65eb8a/wasm-bench/MEASUREMENTS.md)

</details>

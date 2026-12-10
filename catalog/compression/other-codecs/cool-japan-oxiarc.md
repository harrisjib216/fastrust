# oxiarc-zstd (pure-Rust Zstandard decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Hardened pure-Rust Zstandard decoder and encoder that decodes at roughly half to four-fifths of libzstd's speed on typical data.

| | |
|---|---|
| **Beats** | libzstd 1.5.7 (zstd -b -d, its in-memory benchmark), the C library behind the zstd crate |
| **Claimed result** | Decode, MB/s of output, best oxiarc path vs zstd -b -d: text corpus 50 MB level 3 702 vs 1531 (0.46x); RGB8 TIFF strip 288 KiB level 19 213 vs 359 (0.59x); RGB8 TIFF strip 1 MiB level 1 957 vs 1259 (0.76x); incompressible 8 MiB 9507 vs 11815 (0.80x); highly repetitive 8 MiB 10220 vs 2846 (3.59x). Re-measured 50 MB text at level 3: 0.43x-0.54x. |
| **Workload** | Decode the same .zst frames (TIFF strips, a 50 MB text corpus, incompressible and highly repetitive 8 MiB buffers at levels 1 to 19) with decompress_into, decompress and the ZstdStream push decoder, against zstd -b -d, in interleaved rounds. |
| **Metric** | throughput (MB/s of output) |
| **Hardware** | Apple Silicon (model not stated), 8 cores, shared with other builds at load averages 27-37 |
| **OS** | macOS |
| **Measured** | 2026-09 |
| **Last commit** | 2026-09-12 |
| **Platforms** | All Rust targets (pure Rust); MSRV 1.85 |
| **Install** | cargo add oxiarc-zstd |
| **Links** | [repository](https://github.com/cool-japan/oxiarc) · [documentation](https://docs.rs/oxiarc-zstd) · [benchmark](https://github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb072a32c8/oxiarc-zstd/README.md) |

## Verdict

The README calls decode throughput at parity with libzstd, but its own table has the best of three decode paths at 0.46x to 0.80x of zstd -b -d on 11 of 12 shapes; only highly repetitive data (3.59x) is faster.

**Why tier B:** The README table is first-party on a shared, heavily loaded Apple Silicon machine with no exact model or toolchain, but yolowzstd's author, who builds a competing pure-Rust zstd, independently measured the same 0.4.2 release against libzstd 1.5.7 on a stated i7-10700 with locked crate versions and found it slower still.

## Use it when

- You need a pure-Rust, no-C-toolchain zstd decoder with bounded memory, a push-style streaming API and hardened header handling

## Skip it when

- Decode throughput matters and linking libzstd through the zstd crate is acceptable
- Compression ratio matters: the encoder emits only predefined or RLE FSE sequence tables

## How it is fast

The decoder follows libzstd's data layout (bulk bit-container refills, four-stream lockstep Huffman literals, pattern-doubling overlapping match copies), but decodes one Huffman symbol per lookup where libzstd's double-symbol tables decode two, which is where literal-heavy frames lose.

## What it costs

- Slower than libzstd on literal-heavy and typical data
- The encoder's ratio is below the reference because custom sequence tables are not emitted

## Problems with the evidence

- Measured on a machine shared with other builds at high load; the authors ask readers to trust ratios, not absolute numbers
- No comparison with ruzstd, the other pure-Rust zstd decoder
- Decode only; encoder speed was not re-measured
- An independent 2026 run in the README of yolowzstd, a competing pure-Rust zstd, measured oxiarc-zstd 0.4.2 on one pinned core of an i7-10700 over the Silesia corpus (rustc 1.99, fat LTO) at 368.2 and 359.9 MB/s decoding level 3 and level 19 streams against C libzstd 1.5.7's 1,356.0 and 1,216.9 MB/s (0.27x and 0.30x), and encoding at 55.7 and 46.1 MB/s against 479.9 and 255.2 MB/s at levels 1 and 3 (ratios derived from page data), below the README's own 0.46x-0.80x decode range.

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-10</summary>

> | text corpus 50 MB (3) | 702 | 622 | 698 | 1531 | 0.46x |
>
> — [github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb0…](https://github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb072a32c8/oxiarc-zstd/README.md)

> | RGB8 TIFF strip 288 KiB (19) | 193 | 213 | 196 | 359 | 0.59x |
>
> — [github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb0…](https://github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb072a32c8/oxiarc-zstd/README.md)

> | RGB8 TIFF strip 1 MiB (1) | 945 | 957 | 926 | 1259 | **0.76x** |
>
> — [github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb0…](https://github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb072a32c8/oxiarc-zstd/README.md)

> | incompressible 8 MiB (3) | 9507 | 6900 | 8190 | 11815 | **0.80x** |
>
> — [github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb0…](https://github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb072a32c8/oxiarc-zstd/README.md)

> | highly repetitive 8 MiB (3) | 10220 | 6899 | 9082 | 2846 | **3.59x** |
>
> — [github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb0…](https://github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb072a32c8/oxiarc-zstd/README.md)

> MB/s of *output* (1 MB = 1e6 B), Apple Silicon, `zstd` 1.5.7, best of two 7-round interleaved runs taken back to back inside one window on a machine shared with other builds at load averages 27-37 on 8 cores.
>
> — [github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb0…](https://github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb072a32c8/oxiarc-zstd/README.md)

> libzstd's double-symbol (`HUF_DECOMPRESS_X2`) tables decode two literals per lookup where this crate decodes one.
>
> — [github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb0…](https://github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb072a32c8/oxiarc-zstd/README.md)

> | `oxiarc-zstd` vs `zstd -b -d`, 50 MB text L3 | 0.43x-0.55x | 0.43x-0.54x (confirmed) |
>
> — [github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb0…](https://github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb072a32c8/README.md)

> at parity with `zstd -b -d` (0.5x-4x) on 11 of 12 measured shapes
>
> — [github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb0…](https://github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb072a32c8/README.md)

> encoder: Huffman literals + predefined/RLE FSE sequences (custom sequence tables not emitted — ratio, not correctness)
>
> — [github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb0…](https://github.com/cool-japan/oxiarc/blob/f99d13bd9aca42f68864e9ed237a9afb072a32c8/README.md)

> | Workload (`MB/s ↑` / Ratio `↑`) | `yolowzstd` | `c_libzstd` | `rust-zstd` | `zstd-pure-rs` | `structured-zstd` | `zstd-rs` | `oxiarc-zstd` | `ruzstd` |
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> | **Decode L3 streams** | **1,110.7** | 1,356.0 | 1,204.2 | 1,038.7 | 1,003.8 | 684.2 | 368.2 | 305.1 |
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> | **Decode L19 streams** | **1,068.3** | 1,216.9 | 1,093.1 | 1,026.7 | 914.0 | 636.3 | 359.9 | 319.5 |
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> | **Encode L1** | 312.1 (**2.92x**) | 479.9 (`2.89x`) | 440.7 (`2.89x`) | 395.6 (`2.89x`) | 460.4 (`2.89x`) | 107.4 (`2.87x`) | 55.7 (`2.71x`) | — |
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> | **Encode L3** | 218.4 (`3.15x`) | 255.2 (`3.20x`) | 238.2 (`3.20x`) | 195.0 (`3.20x`) | 236.2 (`3.19x`) | 91.3 (`3.18x`) | 46.1 (`2.88x`) | — |
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/README.md)

> **Other Rust Zstd crates**: `structured-zstd 0.3.0`, `zstd-rs 0.1.0`, `oxiarc-zstd 0.4.2`, `ruzstd 0.9.1`
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/benchmarks/README.md)

> **CPU model**: Intel(R) Core(TM) i7-10700 CPU @ 2.90 GHz
>
> — [github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd3…](https://github.com/YOLOW92/yolowzstd/blob/24d60245e96da07e8947be54fde468bd31c1b245/benchmarks/README.md)

</details>

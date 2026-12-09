# oxiarc-zstd (pure-Rust Zstandard decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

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

**Why tier C:** First-party, with the measuring example in the repository, interleaved runs and the libzstd version stated, but on a shared, heavily loaded Apple Silicon machine with no exact model or toolchain.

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

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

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

</details>

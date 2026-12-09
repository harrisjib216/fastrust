# lz-fear (safe pure-Rust LZ4)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> Safe pure-Rust LZ4 whose "as fast as C" decompression measured 5.7x to 7.5x slower than C lz4 in lz4_flex's benchmark.

| | |
|---|---|
| **Beats** | The C LZ4 library (lz4 1.9.3 through the lzzzz bindings); lz4_flex as the pure-Rust alternative |
| **Claimed result** | lz-fear README: decompressor "at least as fast as the official C implementation in my tests"; compressor "takes ~2-3x as long as the C implementation". lz4_flex benchmark (Ryzen 7 5900HX, rustc 1.69.0): 66Kb JSON, lz4_fear 662 MiB/s compress, 939 MiB/s decompress, lzzz (lz4 1.9.3) 1469 and 5313 MiB/s; 10 Mb dickens, lz4_fear 201 and 370 MiB/s, lz4 324 and 2759 MiB/s. Decompression 5.7x and 7.5x slower than C (derived from page data). |
| **Workload** | LZ4 block-format compression and decompression of a 66 KB JSON file and the 10 MB dickens text with criterion, same compression ratio for all LZ4 implementations. |
| **Metric** | throughput (MiB/s) |
| **Hardware** | AMD Ryzen 7 5900HX, CPU boost disabled, performance governor |
| **OS** | Manjaro Linux |
| **Toolchain** | rustc 1.69.0 |
| **Measured** | 2023-06 |
| **Last commit** | 2024-02-08 |
| **Platforms** | Any Rust target |
| **Install** | cargo add lz-fear |
| **Links** | [repository](https://github.com/main--/rust-lz-fear) · [documentation](https://docs.rs/lz-fear) · [benchmark](https://github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b2704fc9/README.md) |

## Verdict

The README calls the decompressor "blazingly fast (at least as fast as the official C implementation in my tests)" with no numbers. The only published measurement, lz4_flex's criterion benchmark, has lz-fear decompressing at 939 MiB/s against 5313 MiB/s for C lz4 on 66 KB of JSON (5.7x slower) and 370 against 2759 MiB/s on dickens (7.5x slower); it also compresses 1.6x to 2.2x slower than C. The code has not changed since 2020 apart from a dependency update.

**Why tier A:** Independent of lz-fear (run by the lz4_flex author), public criterion benchmark with CPU, OS, governor and rustc version stated.

## Use it when

- You need LZ4 frame-format output identical to the C library's and want no unsafe code, and speed is secondary

## Skip it when

- Speed matters: lz4_flex in safe mode decompressed 4.8x to 6.3x faster in the same benchmark
- You need a maintained crate

## How it is fast

It follows the C implementation's structure in about 400 lines of safe Rust: a hash table of 4-byte sequences for match finding, and a decoder that copies literals and matches with slice operations. Bounds checks on every output write remain, which the author says cost about a quarter of the compressor's cycles.

## What it costs

- No unsafe code at the cost of range checks in the hot loops
- Compressor marked alpha, with output that can differ from C for non-default block sizes

## Problems with the evidence

- The measurement comes from a competing crate's author; it uses lz-fear from git
- Results from 2023 with lz4 1.9.3; lz-fear's code is the same since 2020

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> Decompressor status: Beta. Works well, and is blazingly fast (at least as fast as the official C implementation in my tests).
>
> — [github.com/main--/rust-lz-fear/blob/6725e3ee722e650d9800c8a7d07c8da…](https://github.com/main--/rust-lz-fear/blob/6725e3ee722e650d9800c8a7d07c8da1297ea467/README.md)

> Performance is good, but takes ~2-3x as long as the C implementation.
>
> — [github.com/main--/rust-lz-fear/blob/6725e3ee722e650d9800c8a7d07c8da…](https://github.com/main--/rust-lz-fear/blob/6725e3ee722e650d9800c8a7d07c8da1297ea467/README.md)

> At the time of writing, this is also the *fastest* no-unsafe implementation that I'm aware of.
>
> — [github.com/main--/rust-lz-fear/blob/6725e3ee722e650d9800c8a7d07c8da…](https://github.com/main--/rust-lz-fear/blob/6725e3ee722e650d9800c8a7d07c8da1297ea467/README.md)

> AMD Ryzen 7 5900HX, rustc 1.69.0 (84c898d65 2023-04-16), Manjaro, CPU Boost Disabled, CPU Governor: Performance
>
> — [github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b27…](https://github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b2704fc9/README.md)

> 66Kb JSON
>
> — [github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b27…](https://github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b2704fc9/README.md)

> | lzzz (lz4 1.9.3)     | 1469 MiB/s   | 5313 MiB/s    | 0.2283   	 | | lz4_fear             | 662 MiB/s   | 939 MiB/s     | 0.2283	     |
>
> — [github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b27…](https://github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b2704fc9/README.md)

> | lzzz (lz4 1.9.3)     | 324 MiB/s | 2759 MiB/s    | 0.6372 | | lz4_fear             | 201 MiB/s   | 370 MiB/s     | 0.6372 |
>
> — [github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b27…](https://github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b2704fc9/README.md)

> | lz4_flex safe        | 1272 MiB/s   | 4540 MiB/s    | 0.2284   	 |
>
> — [github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b27…](https://github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b2704fc9/README.md)

> | lz4_flex safe        | 259 MiB/s   | 2338 MiB/s    | 0.6372 |
>
> — [github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b27…](https://github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b2704fc9/README.md)

> 10 Mb dickens
>
> — [github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b27…](https://github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b2704fc9/README.md)

> [dev-dependencies.lz-fear] git = "https://github.com/main--/rust-lz-fear"
>
> — [github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b27…](https://github.com/PSeitz/lz4_flex/blob/5080e9a917675dc1427fb15009c03d73b2704fc9/Cargo.toml)

</details>

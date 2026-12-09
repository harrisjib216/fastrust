# pbz2 (parallel bzip2)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A pure-Rust bzip2 compressor and decompressor whose single-core compression is 2.2-2.4x the speed of the reference bzip2 and whose all-core speed beats lbzip2 by 1.3-1.8x.

| | |
|---|---|
| **Beats** | The reference bzip2 command (libbzip2) at level 9, plus lbzip2 and pbzip2 (the established parallel tools) and 7-Zip |
| **Claimed result** | Level 9, fastest of five interleaved runs. Apple M4 (10 cores), 300 MB tarball: compress bzip2 10.9 s, pbz2 one core 4.6 s, pbz2 all cores 0.73 s, lbzip2 1.11 s, pbzip2 1.70 s, 7-Zip 21.2 s; decompress 3.9, 1.5, 0.30, 0.54, 3.8 and 1.7 s. Intel i7-13700K (24 threads, Linux): compress 10.3, 4.5, 0.36, 0.47 and 0.75 s; decompress 4.0, 1.5, 0.19, 0.27 and 4.0 s; 126 MB Silesia compress 5.4, 2.4, 0.20, 0.28 and 0.39 s. One-core pbz2 is 2.2-2.4x bzip2 for compression, and all-core pbz2 is 1.3-1.8x lbzip2 (derived from page data). |
| **Workload** | Compressing and decompressing a 300 MB tarball and the 126 MB Silesia corpus at level 9, one core and all cores |
| **Metric** | time |
| **Hardware** | Apple M4 (10 cores); Intel Core i7-13700K (24 threads) |
| **OS** | Linux for the i7-13700K; not stated for the M4 |
| **Toolchain** | Default release build; a target-cpu=native (AVX2) build is reported separately; rustc not stated (MSRV 1.89) |
| **Measured** | 2026-09-30 |
| **Last commit** | 2026-09-30 |
| **Platforms** | Linux and macOS (Windows not supported by the CLI); NEON on aarch64, SSE4.2/AVX2 on x86 when the build target enables them; no_std core |
| **Install** | cargo add pbz2 (or cargo install pbz2 for the CLI) |
| **Links** | [repository](https://github.com/soof-golan/pbz2) · [documentation](https://docs.rs/pbz2) · [benchmark](https://github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efccccae41d/README.md) |

## Verdict

On an Apple M4 and an i7-13700K, pbz2 on one core compresses 2.2-2.4x faster than bzip2 and decompresses 2.6-2.8x faster; on all cores it is 15-29x bzip2 and 1.3-1.8x lbzip2, the fastest established parallel tool. The numbers are first-party, with unnamed inputs and no versions for the other tools, and output size is not reported.

**Why tier C:** First-party hyperfine runs with both CPUs and the OS for one of them stated, and the measuring commands documented, but no rustc or tool versions and no description of the 300 MB tarball.

## Use it when

- You must produce or read .bz2 files and want them faster, from Rust or as a drop-in CLI
- Decompressing bzip2 on many cores, where pbzip2 stays single-threaded on other tools' files

## Skip it when

- You can pick the format: zstd or xz give better speed/ratio trade-offs
- Windows, or workflows that rely on byte-identical output with bzip2 or on bzip2recover

## How it is fast

bzip2 blocks are independent, so each block is compressed or decompressed on its own core, with block boundaries found by scanning for the 48-bit block markers. On one core, divsufsort on the block's least rotation replaces bzip2's sort and touches less memory, Huffman lengths use package-merge, and CRCs use carry-less multiplication.

## What it costs

- Output is valid bzip2 but not byte-for-byte what bzip2 produces
- Uses all cores by default

## Problems with the evidence

- Compressed sizes are not reported, so speed is not shown at equal ratio
- Versions of bzip2, lbzip2, pbzip2 and 7-Zip are not given, and the 300 MB tarball is not identified
- A very young project (first release September 2026)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Level 9, fastest of five interleaved runs. "All cores" is pbz2's default; the other parallel tools get the same thread count.
>
> — [github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efcccc…](https://github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efccccae41d/README.md)

> Apple M4, 10 cores:
>
> — [github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efcccc…](https://github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efccccae41d/README.md)

> | Compress 300 MB tarball | 10.9 s | 4.6 s | 0.73 s | 1.11 s | 1.70 s | 21.2 s | | Decompress it | 3.9 s | 1.5 s | 0.30 s | 0.54 s | 3.8 s | 1.7 s | | Compress 126 MB Silesia | 5.6 s | 2.4 s | 0.38 s | 0.62 s | 0.90 s | 11.5 s | | Decompress it | 2.1 s | 0.77 s | 0.17 s | 0.31 s | 2.1 s | 0.96 s |
>
> — [github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efcccc…](https://github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efccccae41d/README.md)

> Intel i7-13700K, 24 threads, Linux, default build:
>
> — [github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efcccc…](https://github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efccccae41d/README.md)

> | Compress 300 MB tarball | 10.3 s | 4.5 s | 0.36 s | 0.47 s | 0.75 s | | Decompress it | 4.0 s | 1.5 s | 0.19 s | 0.27 s | 4.0 s | | Compress 126 MB Silesia | 5.4 s | 2.4 s | 0.20 s | 0.28 s | 0.39 s | | Decompress it | 2.1 s | 0.76 s | 0.11 s | 0.16 s | 2.1 s |
>
> — [github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efcccc…](https://github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efccccae41d/README.md)

> Compressed files are valid bzip2 but not byte for byte the same as `bzip2` makes.
>
> — [github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efcccc…](https://github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efccccae41d/README.md)

> hyperfine -N --output=null 'target/release/pbz2 -c -n1 file' 'target/release/pbz2 -dc -n1 file.bz2'
>
> — [github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efcccc…](https://github.com/soof-golan/pbz2/blob/16f835f40f76bb803af6f7e90dec2efccccae41d/docs/how-it-works.md)

</details>

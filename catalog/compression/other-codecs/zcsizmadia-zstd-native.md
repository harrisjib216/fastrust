# zstd-native (pure-Rust Zstandard, against C libzstd)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Dependency-free pure-Rust zstd whose output is byte-identical to libzstd 1.6.0; on one Zen 3 core it compressed 1.06x-1.41x and decompressed about 1.03x as fast as the C library.

| | |
|---|---|
| **Beats** | C libzstd 1.6.0 as built by the zstd crate (zstd-sys 2.2.0, -O3, run-time BMI2 dispatch, x86-64 asm Huffman decoder), the usual way Rust programs get zstd |
| **Claimed result** | Geometric mean over the 12 Silesia files, one AMD EPYC 7543 core, zstd-native 0.2.1 vs libzstd 1.6.0: compression 1.07x (level 1), 1.06x (level 3), 1.19x (level 9), 1.41x (level 19); decompression 1.03x-1.04x on frames of levels 1-19. With 16 threads compression is 1.11x-1.52x. |
| **Workload** | Whole-file in-memory compression and decompression of each Silesia corpus file with reused contexts and preallocated output; decompression inputs are frames libzstd itself produced |
| **Metric** | throughput (MiB/s of uncompressed data), reported as speed ratios; best of 6-12 runs |
| **Hardware** | AMD EPYC 7543 (Zen 3), one core pinned with taskset; two sockets used for parallel tables |
| **OS** | Ubuntu |
| **Toolchain** | Rust release profile (fat LTO, codegen-units = 1), rustc version not stated; libzstd 1.6.0 via zstd-sys 2.2.0 with -O3 |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target, no_std + alloc; x86-64 BMI2 and assembly fast paths with a portable feature that disables them; MSRV 1.89 |
| **Install** | cargo add zstd-native |
| **Links** | [repository](https://github.com/zcsizmadia/zstd-native) · [documentation](https://docs.rs/zstd-native) · [benchmark](https://github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57c63d9f8623b7/BENCHMARK.md) |

## Verdict

On one Zen 3 core over the Silesia corpus, the pure-Rust encoder is 1.06x-1.41x faster than libzstd (geomean, levels 1-19) while producing byte-identical output, and decoding is 1.03x-1.04x faster. The claim is modest and carefully measured; the decode margin is small enough that other CPUs could reverse it.

**Why tier A:** First-party, but the harness (zstd-bench examples) is in the repository, the CPU, OS, libzstd build flags and Rust profile (fat LTO, one codegen unit) are stated, and the method controls for binary-layout noise with three copies of each binary and randomized order; only the rustc version is missing.

## Use it when

- You want zstd without a C toolchain or build script (cross-compiling, wasm, no_std) and do not want to give up speed
- You compress at high levels (9-19), where it was 1.19x-1.41x faster than libzstd
- You need output identical to libzstd, for reproducible artifacts or content hashes

## Skip it when

- You decode small frames with a dictionary at level 19, which the README says is still slower than libzstd
- You need the full libzstd API surface or a 1.0 API guarantee; the README says the API may still change before 1.0

## How it is fast

It reimplements libzstd's match finders, Huffman and FSE coders and sequence decoding with hand-tuned hot loops (bit readers, short-offset match copies) and x86-64 BMI2 and assembly paths, while keeping the same parsing decisions so the output matches libzstd byte for byte. The largest gains are at high levels, where libzstd's binary-tree and optimal-parser match finders dominate the time.

## What it costs

- unsafe and x86-64 assembly in the hot loops, with a portable feature that turns them off
- A younger codebase than libzstd, which has years of fuzzing and deployment behind it

## Problems with the evidence

- Measured on one Zen 3 server CPU; decompression wins of 3-4% are within the range other CPUs or compilers could reverse
- Some cells are bimodal (the method notes copies of the same binary up to 14% apart); figures are best-of-runs, though the README says medians give the same geomeans within 0.01x
- The crate is young (0.1 in November 2026, 0.2.2 in December) and largely one author's work
- rustc version is not recorded

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> - **Machine:** AMD EPYC 7543 (Zen 3), Ubuntu, one core per run (`taskset`).
>
> — [github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57…](https://github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57c63d9f8623b7/BENCHMARK.md)

> (zstd-sys 2.2.0, libzstd 1.6.0, `-O3`, run-time BMI2 dispatch, the   x86-64 asm Huffman decoder): what Rust users of C zstd get.
>
> — [github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57…](https://github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57c63d9f8623b7/BENCHMARK.md)

> | Compression, level 1 | 1.07x (1.04-1.22) | 1.09x (1.01-1.19) | 1.00x (1.00-1.01) | | Compression, level 3 | 1.06x (1.03-1.11) | 1.05x (1.01-1.14) | 1.00x (1.00-1.00) | | Compression, level 9 | 1.19x (1.15-1.28) | 1.13x (1.10-1.18) | 1.00x (0.99-1.00) | | Compression, level 19 | 1.41x (1.24-1.70) | 1.14x (1.06-1.24) | 1.00x (1.00-1.00) | | Decompression, level 1 frames | 1.03x (1.02-1.06) | 1.02x…
>
> — [github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57…](https://github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57c63d9f8623b7/BENCHMARK.md)

> Each figure is the   best of the runs. The median gives the same geomeans within 0.01x.
>
> — [github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57…](https://github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57c63d9f8623b7/BENCHMARK.md)

> | Compression, 16 threads (levels 1-19) | 1.11-1.52x | no multithreading |
>
> — [github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57…](https://github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57c63d9f8623b7/README.md)

> Decoding small frames with one   dictionary is still slower at level 19
>
> — [github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57…](https://github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57c63d9f8623b7/README.md)

> **zstd-native's output is byte-identical to libzstd 1.6.0's**, so their ratios are the same
>
> — [github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57…](https://github.com/zcsizmadia/zstd-native/blob/a348e4107594306fbd5b6e526c57c63d9f8623b7/BENCHMARK.md)

</details>

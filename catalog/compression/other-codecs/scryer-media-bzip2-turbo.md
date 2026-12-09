# bzip2-turbo (BZip2 codec translated from 7-Zip)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `LGPL-2.1-or-later AND MIT` · 🟢 active

> BZip2 codec translated from 7-Zip with the bzip2 crate's API; 1.5-1.8x faster encoding and 1.25-1.3x faster decoding on one thread, and it scales across threads.

| | |
|---|---|
| **Beats** | The bzip2 crate 0.6.1 on both of its backends: libbz2 1.0.8 (C) and libbz2-rs-sys 0.2.6 (pure Rust) |
| **Claimed result** | JSON, 16.8 MB, level 9, MB/s, Xeon Platinum 8488C: encode 1T 25 vs 14 (bzip2 crate, C and Rust backends), 8T 97; decode 1T 43 vs 32 (C) and 33 (Rust), 8T 170. Graviton3: encode 1T 21 vs 14, 8T 116; decode 1T 35 vs 28, 8T 135. Single-thread encode is 1.8x (Intel) and 1.5x (Graviton3) the bzip2 crate's, single-thread decode 1.3x and 1.25x (derived from page data) |
| **Workload** | Compressing and decompressing 16.8 MB of generated JSON at level 9 (900 kB blocks) through each engine's command-line harness; the full tables add logs, a 3.9 MB Linux binary, an H.264 video and a repeated sentence, at levels 1, 5 and 9 and 1 to 8 threads. Whole-process wall time, output to /dev/null |
| **Metric** | throughput (MB/s of uncompressed data, median of four rounds) |
| **Hardware** | AWS c7i.2xlarge (Intel Xeon Platinum 8488C, 4 cores, 8 threads) and AWS c7g.2xlarge (Graviton3, 8 cores) |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | cargo build --release with opt-level 3, fat LTO, codegen-units 1, no target-cpu (rustc version not stated; the repository pins 1.97.1) |
| **Measured** | 2026-11-08 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any std target, MSRV 1.94; single-threaded on WebAssembly |
| **Install** | cargo add bzip2-turbo, or bzip2 = { package = "bzip2-turbo", version = "0.2" } to keep bzip2:: imports |
| **Links** | [repository](https://github.com/scryer-media/bzip2-turbo) · [documentation](https://docs.rs/bzip2-turbo) · [benchmark](https://github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd09827af0733dd2/docs/benchmarking.md) |

## Verdict

On one thread bzip2-turbo encoded 16.8 MB of JSON at level 9 at 25 MB/s against 14 MB/s for the bzip2 crate on either backend, and decoded at 43 against 32-33 MB/s; with 8 threads, which the bzip2 crate cannot use, it reached 97 and 170 MB/s. The full tables cover five inputs, three levels and two CPUs, and the single-thread lead holds on all of them, from a near tie on the Linux binary to about 10x on repeated text.

**Why tier A:** First-party, but the harness is in the repository with build commands, input checksums and executable hashes; both AWS instance types, the OS and the Cargo profile (opt-level 3, fat LTO, one codegen unit, no target-cpu) are stated.

## Use it when

- You compress or decompress large bzip2 files in Rust and the bzip2 crate is the bottleneck
- You can give the codec several cores: decoding scales where 7-Zip's levels off after two threads

## Skip it when

- You cannot take an LGPL-2.1 dependency: the translated codec is LGPL, unlike the bzip2 crate (MIT/Apache-2.0)
- You need output byte-identical to libbz2: the encoder writes 7-Zip's bytes, which can differ
- You are memory-constrained: with 8 threads the encoder peaked at 85 MB on JSON, against about 9 MB for the bzip2 crate

## How it is fast

It is a translation of 7-Zip's BZip2 codec rather than libbz2: a faster block sorter (it now skips partition passes that move nothing on repetitive input), Huffman table selection that scores all six tables at once packed in one 64-bit integer, and a vectorized CRC from crc-turbo. Blocks are independent, so with threads above one, worker threads encode or decode blocks while the calling thread does I/O in order.

## What it costs

- LGPL-2.1-or-later licence for the codec
- More memory than libbz2, especially with several threads

## Problems with the evidence

- Timings are whole-process wall time including startup, median of four rounds after one warmup
- The Intel instance has 4 physical cores, so its 8-thread figures run two threads per core
- The project's own run; the rustc version used for the timed binaries is not stated
- Repeated text is a deliberate worst case for libbz2's block sorter, which inflates the best-case ratio

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> Intel Xeon Platinum 8488C (c7i.2xlarge, 4 cores, 8 threads):
>
> — [github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd…](https://github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd09827af0733dd2/README.md)

> | bzip2-turbo 0.2.0 | 25 | 97 | 43 | 170 | | 7-Zip 26.04 | 10 | 49 | 43 | 49 | | `bzip2`, C backend | 14 | – | 32 | – | | `bzip2`, Rust backend | 14 | – | 33 | – |
>
> — [github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd…](https://github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd09827af0733dd2/README.md)

> | bzip2-turbo 0.2.0 | 21 | 116 | 35 | 135 | | 7-Zip 26.04 | 10 | 60 | 35 | 41 | | `bzip2`, C backend | 14 | – | 28 | – | | `bzip2`, Rust backend | 14 | – | 28 | – |
>
> — [github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd…](https://github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd09827af0733dd2/README.md)

> Speed in MB/s of uncompressed data, compressing and decompressing 16.8 MB of JSON at level 9 (900 kB blocks) on two AWS machines.
>
> — [github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd…](https://github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd09827af0733dd2/README.md)

> | bzip2 (C) | `bzip2` crate 0.6.1 on its C backend (libbz2 1.0.8) | | bzip2 (Rust) | `bzip2` crate 0.6.1 on its pure-Rust backend (libbz2-rs-sys 0.2.6) |
>
> — [github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd…](https://github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd09827af0733dd2/docs/benchmarking.md)

> - **Timing.** One warmup, then four rounds with the engines in rotating order.   Each figure is the median wall time of a whole process, including startup   and writing the output to `/dev/null`.
>
> — [github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd…](https://github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd09827af0733dd2/docs/benchmarking.md)

> | Repeated text | 9 | 4.2 | 4.8 | 4.1 | 7.4 | 13 | 12 | 47 | 89 | 160 | 171 |
>
> — [github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd…](https://github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd09827af0733dd2/docs/benchmarking.md)

> | Linux binary | 9 | 14 | 14 | 11 | 20 | 36 | 37 | 15 | 27 | 43 | 43 |
>
> — [github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd…](https://github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd09827af0733dd2/docs/benchmarking.md)

> | turbo | 12 | 85 | 10 | 64 |
>
> — [github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd…](https://github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd09827af0733dd2/docs/benchmarking.md)

> All three Rust programs use the same profile: optimization level 3, fat LTO, one codegen unit, stripped, and no `target-cpu` override.
>
> — [github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd…](https://github.com/scryer-media/bzip2-turbo/blob/253abc21cb8ecf5bd393b68ffd09827af0733dd2/docs/benchmarking.md)

</details>

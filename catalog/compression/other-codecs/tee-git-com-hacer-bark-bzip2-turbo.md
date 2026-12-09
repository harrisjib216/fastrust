# bzip2-turbo-rs (safe-Rust bzip2 codec, against libbzip2)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `0BSD OR Apache-2.0` · 🟢 active

> bzip2 codec in forbid(unsafe) Rust that sorts with SA-IS: about 1.2-1.3x libbzip2's compression speed and 1.67x its decode speed on Silesia, with the same output size.

| | |
|---|---|
| **Beats** | libbzip2 (the C reference library, as the bzip2 crate wraps it), with libbz2-rs-sys and bzip2-rs as further references |
| **Claimed result** | MiB/s over dickens, ooffice, xml and x-ray on one c8a.large core: level 1 23.8 vs libbzip2 19.9, level 9 24.8 vs 19.6, decode 68.1 vs 40.9 (1.20x, 1.27x, 1.67x, derived from page data); libbz2-rs-sys 21.6 / 21.2 / 44.3; bzip2-turbo 0.2 29.3 / 30.4 / 69.3. Level 9 per file vs libbzip2: xml 2.78x, dickens 1.27x, ooffice 1.03x, x-ray 0.94x |
| **Workload** | Whole-buffer compression at levels 1 and 9 and decompression of libbzip2's level-9 stream, on four Silesia corpus files (30 MB) |
| **Metric** | throughput (MiB/s, criterion), compressed size as a share of input |
| **Hardware** | AWS c8a.large (AMD EPYC 9R45, Zen 5), one core pinned with taskset |
| **OS** | Linux |
| **Toolchain** | criterion; rustc version and flags not stated (MSRV 1.89) |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Any Rust target; no_std with alloc, no runtime dependencies; MSRV 1.89 |
| **Install** | cargo add bzip2-turbo-rs |
| **Links** | [repository](https://tee-git.com/hacer-bark/bzip2-turbo) · [documentation](https://docs.rs/bzip2-turbo-rs) · [benchmark](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/README.md) |

## Verdict

On four Silesia files on one Zen 5 core it compressed 1.20x (level 1) and 1.27x (level 9) faster than libbzip2 and decoded 1.67x faster (derived from page data), with the same compressed size; the README's '~25%' and '1.5x' are fair or conservative. The gain is input-dependent: 2.78x on xml, but 0.94x on x-ray, and the unrelated 7-Zip-derived bzip2-turbo crate is about 20% faster still.

**Why tier C:** First-party criterion harness in the repository with a reproduction recipe and a named AWS instance; rustc version and build flags are not stated, there is one machine, and the numbers are aggregate MiB/s over four files.

## Use it when

- You want a pure, unsafe-free bzip2 encoder and decoder that beats libbzip2, without a C toolchain
- Repetitive text such as XML, where SA-IS sorting was 2.78x faster than libbzip2

## Skip it when

- Raw speed matters more than unsafe-freedom and the license suits you: the 7-Zip-derived bzip2-turbo crate is about 20% faster still
- Binary data with few long repeats (x-ray), where it was 0.94x libbzip2

## How it is fast

It rotates each block to its least rotation so rotation order becomes suffix order, then sorts with SA-IS in linear time instead of libbzip2's quicksort-based BWT sort, which degrades on repetitive input. Decoding walks the inverse BWT along two chains at once to hide memory latency, and a branchless bit-buffer refill borrowed from libdeflate speeds Huffman decoding.

## What it costs

- About 13 bytes of memory per block byte to compress (12 MB at level 9)
- Young codebase compared with libbzip2

## Problems with the evidence

- The repository's default branch is at 0.1.1; the crates.io README for 0.2.0 shows slightly different numbers (level 9 25.0 vs 19.5 MiB/s, decode 70.2 vs 41.1)
- libbzip2 sets up a new stream per call while this crate reuses its compressor; with 30 MB inputs this should matter little
- One CPU, four files, aggregate throughput; single author, first released November 2026

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **A bzip2 codec in safe Rust that compresses ~25% faster than libbzip2 and decodes 1.5× faster.**
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/README.md)

> `cargo bench` ([criterion.rs](https://github.com/bheisler/criterion.rs)), one core of an AWS `c8a.large` (AMD EPYC 9R45, Zen 5), on `dickens`, `ooffice`, `xml` and `x-ray` from the [Silesia corpus](https://sun.aei.polsl.pl/~sdeor/index.php?page=silesia) (30 MB). MiB/s, with the compressed size as a share of the input in brackets. Every decoder reads libbzip2's level-9 stream.
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/README.md)

> | **bzip2-turbo-rs** | Rust | none | 23.8 (37.30%) | 24.8 (**33.66%**) | 68.1 | | [bzip2-turbo](https://crates.io/crates/bzip2-turbo) 0.2 | Rust | yes | **29.3** (**37.14%**) | **30.4** (**33.66%**) | **69.3** | | [libbzip2](https://sourceware.org/bzip2/) | C | — | 19.9 (**37.14%**) | 19.6 (33.67%) | 40.9 | | [libbz2-rs-sys](https://crates.io/crates/libbz2-rs-sys) | Rust | yes | 21.6 (**37.14%**) …
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/README.md)

> How much faster than libbzip2 it is depends on the input. Level 9 relative to libbzip2: `xml` 2.78×, `dickens` 1.27×, `ooffice` 1.03×, `x-ray` 0.94×. The 7-Zip port `bzip2-turbo` is ~20% faster still, but it uses `unsafe` and is LGPL-licensed.
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/README.md)

> libbzip2 can't reset a stream, so it sets one up per call, as do its users. This crate reuses its `Compressor` and `Decompressor`.
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/README.md)

> **Memory?** About 13 bytes per block byte to compress (12 MB at level 9), and 9 to decompress.
>
> — [tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b…](https://tee-git.com/hacer-bark/bzip2-turbo/raw/commit/62940aac34f24211a930b4e9fc30e9fe416dd3dd/README.md)

</details>

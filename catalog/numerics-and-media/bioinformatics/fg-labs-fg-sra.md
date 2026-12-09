# fg-sra (SRA to FASTQ/SAM/BAM conversion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A multithreaded Rust front end to NCBI's VDB library that dumps SRA archives to FASTQ 2-15x faster than fasterq-dump while also compressing the output.

| | |
|---|---|
| **Beats** | NCBI SRA Toolkit fasterq-dump (and sam-dump) |
| **Claimed result** | SRR13232999: ~2.8 s (8 threads, BGZF output) vs ~7 s for fasterq-dump uncompressed; SRR1574798 (aligned): ~11.4 s and 3.8 GB vs ~25 s and 4.3 GB; ERR17774045 at 16 threads: ~6.8 s vs ~99 s |
| **Workload** | Converting SRA archives (2.9-14.1 Gbases, unaligned and aligned) to paired FASTQ |
| **Metric** | Wall time and peak memory |
| **Hardware** | Apple-silicon laptop; M4 Max for the 16-thread runs |
| **OS** | macOS |
| **Last commit** | 2026-11-08 |
| **Platforms** | Linux, macOS (crates.io, Bioconda) |
| **Install** | conda install -c bioconda fg-sra (or cargo install fg-sra) |
| **Links** | [repository](https://github.com/fg-labs/fg-sra) · [documentation](https://docs.rs/fg-sra) · [benchmark](https://github.com/fg-labs/fg-sra/blob/4b16fc66f37648d5933fe433e44c6d64a91e8bf4/README.md) |

## Verdict

The README gives ~2.8 s vs ~7 s on a 9.5M-spot run, ~11.4 s vs ~25 s on an aligned 26M-spot run with identical output, and ~6.8 s vs ~99 s on 69.8M spots at 16 threads, while fg-sra also writes compressed BGZF where fasterq-dump writes plain text. Numbers are rounded single figures, the fasterq-dump thread count is not stated, and the archive decoding itself is NCBI's C library underneath.

**Why tier C:** First-party prose figures with accessions and laptop class named; no repeat counts, versions or fasterq-dump settings.

## Use it when

- You convert many or large SRA runs to FASTQ or BAM locally

## Skip it when

- You need fasterq-dump's exact file naming and option set without checking compatibility

## How it is fast

Reads the archive through libncbi-vdb bindings but splits spots across threads, rebuilds aligned reads in parallel, and writes BGZF with zlib-ng.

## What it costs

- Aligned archives load references into memory (about a byte per reference base)

## Problems with the evidence

- Rounded single runs; fasterq-dump thread settings not stated
- fasterq-dump wrote uncompressed output, so outputs differ in format

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> `fg-sra fastq` converts SRR13232999 (9.5M paired spots, 2.9 Gbases, unaligned) to BGZF R1 and R2 at level 1 in ~2.8 s wall-clock with 8 threads on an Apple-silicon laptop; `fasterq-dump` takes ~7 s to write the same reads uncompressed.
>
> — [github.com/fg-labs/fg-sra/blob/4b16fc66f37648d5933fe433e44c6d64a91e…](https://github.com/fg-labs/fg-sra/blob/4b16fc66f37648d5933fe433e44c6d64a91e8bf4/README.md)

> On the aligned SRR1574798 (26M spots, 5.3 Gbases, 39 embedded references) it takes ~11.4 s and 3.8 GB, against ~25 s and 4.3 GB for `fasterq-dump`, with identical output.
>
> — [github.com/fg-labs/fg-sra/blob/4b16fc66f37648d5933fe433e44c6d64a91e…](https://github.com/fg-labs/fg-sra/blob/4b16fc66f37648d5933fe433e44c6d64a91e8bf4/README.md)

> At 16 threads on an M4 Max, ERR17774045 (69.8M paired spots, 14.1 Gbases, unaligned) takes ~6.8 s, against ~99 s for `fasterq-dump` writing uncompressed
>
> — [github.com/fg-labs/fg-sra/blob/4b16fc66f37648d5933fe433e44c6d64a91e…](https://github.com/fg-labs/fg-sra/blob/4b16fc66f37648d5933fe433e44c6d64a91e8bf4/README.md)

</details>

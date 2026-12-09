# chromsize (chromosome sizes from FASTA)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust chrom.sizes generator that is about 4x faster than seqkit and 15-40x faster than samtools faidx or awk on FASTA assemblies.

| | |
|---|---|
| **Beats** | seqkit fx2tab, samtools faidx, pyfaidx, UCSC faSize and awk one-liners |
| **Claimed result** | GRCh38: 0.43 s vs seqkit 1.696 (X 3.9), samtools 14.074 (X 32.7); PAN1.0 (40.10 Gb): 4.606 vs seqkit 18.664 (X 4.1); CHM13-T2T.fa.gz: 7.631 s vs seqkit 18.993 s at 16 cores |
| **Workload** | Writing a chrom.sizes table for assemblies from S. cerevisiae to P. annectens (0.01-40 Gb), plain and gzipped |
| **Metric** | Wall time (seconds) |
| **Last commit** | 2026-03-17 |
| **Platforms** | Linux, macOS; Python package py-chromsize |
| **Install** | cargo install chromsize |
| **Links** | [repository](https://github.com/alejandrogzi/chromsize) · [documentation](https://docs.rs/chromsize) · [benchmark](https://github.com/alejandrogzi/chromsize/blob/e5c1c6dd021214ee10e76ce5e23448f3f9d6a5b4/README.md) |

## Verdict

Across nine assemblies from 0.01 to 40 Gb the table gives chromsize 3.4-5.5x ahead of seqkit and 15-40x ahead of samtools faidx and awk (0.43 s vs 1.696 s and 14.074 s on GRCh38), and on gzipped CHM13 7.631 s vs 18.993 s for seqkit with 16 threads. chromsize uses all cores by default while most baselines are single-threaded, and samtools also writes a full index.

**Why tier C:** First-party table with every command line and a benchmark binary in the repo; hardware and versions are not stated.

## Use it when

- You compute chromosome sizes for large or many assemblies in a pipeline

## Skip it when

- You need the .fai index anyway: samtools faidx produces it as a by-product

## How it is fast

Memory-maps the FASTA, counts bases with memchr/bytecount across rayon threads, and decompresses gzip with zlib-ng.

## Problems with the evidence

- Multithreaded by default against mostly single-threaded baselines
- No hardware or tool versions stated

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | seqkit    | `seqkit fx2tab --length --name --header-line {assembly} > chrom.sizes`
>
> — [github.com/alejandrogzi/chromsize/blob/e5c1c6dd021214ee10e76ce5e234…](https://github.com/alejandrogzi/chromsize/blob/e5c1c6dd021214ee10e76ce5e23448f3f9d6a5b4/README.md)

> | H. sapiens     | GRCh38      | 3.10      | 0.43      | 1.696 (X 3.9) | 12.393 (X 28.8)| 12.432 (X 28.9)| 13.681 (X 31.8)| 7.414 (X 17.2) | 7.284 (X 16.9) | 13.102 (X 30.5)| 6.37 (X 14.8)  | 14.074 (X 32.7)|
>
> — [github.com/alejandrogzi/chromsize/blob/e5c1c6dd021214ee10e76ce5e234…](https://github.com/alejandrogzi/chromsize/blob/e5c1c6dd021214ee10e76ce5e23448f3f9d6a5b4/README.md)

> | P. annectens   | PAN1.0      | 40.10     | 4.606     | 18.664 (X 4.1)|
>
> — [github.com/alejandrogzi/chromsize/blob/e5c1c6dd021214ee10e76ce5e234…](https://github.com/alejandrogzi/chromsize/blob/e5c1c6dd021214ee10e76ce5e23448f3f9d6a5b4/README.md)

> | seqkit    | 16                         | 18.993 s ± 0.132 s     | | chromsize | default (max_cpus: 16)     | 7.631 s ± 0.010 s      |
>
> — [github.com/alejandrogzi/chromsize/blob/e5c1c6dd021214ee10e76ce5e234…](https://github.com/alejandrogzi/chromsize/blob/e5c1c6dd021214ee10e76ce5e23448f3f9d6a5b4/README.md)

</details>

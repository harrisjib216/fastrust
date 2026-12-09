# sracha (SRA downloader and SRA-to-FASTQ converter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust SRA downloader and FASTQ converter; decoded three Illumina paired-end SRA files 5.6x to 13x faster than fasterq-dump in the authors' hyperfine runs.

| | |
|---|---|
| **Beats** | NCBI sra-tools 3.4.1: fasterq-dump (and the older fastq-dump), both with --split-3 |
| **Claimed result** | Local SRA to FASTQ: 0.17 s vs 2.17 s (13.0x) on SRR28588231 (23 MiB), 1.33 s vs 7.91 s (6.0x) on SRR2584863 (288 MiB), 6.41 s vs 36.06 s (5.6x) on ERR1018173 (1.94 GiB) against fasterq-dump; fastq-dump took 1.95 s and 13.36 s on the first two |
| **Workload** | Decoding three local Illumina paired-end .sra files (23 MiB, 288 MiB and 1.94 GiB) to uncompressed split FASTQ; hyperfine with 1 warmup and at least 5 runs, except one run on the largest file |
| **Metric** | wall-clock time (hyperfine mean) |
| **Hardware** | 8 CPUs, Intel Xeon E5-2699 v4, shared cluster node |
| **OS** | Linux |
| **Toolchain** | sracha v0.9.0 release build (rustc version not stated); sra-tools v3.4.1 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux (x86_64, aarch64), macOS (Intel, Apple silicon), Windows x86_64 |
| **Install** | pixi add bioconda::sracha (or cargo install --git https://github.com/rnabioco/sracha-rs sracha) |
| **Links** | [repository](https://github.com/rnabioco/sracha-rs) · [documentation](https://github.com/rnabioco/sracha-rs#readme) · [benchmark](https://github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2317d2d60/README.md) |

## Verdict

On three Illumina paired-end SRA files decoded locally to uncompressed FASTQ, hyperfine put sracha at 0.17 s, 1.33 s and 6.41 s against fasterq-dump's 2.17 s, 7.91 s and 36.06 s, i.e. 13.0x, 6.0x and 5.6x faster. The script and accessions are public. The gap shrinks as files grow, the largest file was a single run, and the script notes that a single-end file was dropped from the set because it was unflattering to sracha.

**Why tier C:** First-party; the hyperfine script, accessions, tool versions and CPU are public, but it ran on a shared cluster node with visible run-to-run noise, no rustc version is given, and the input set was chosen by the authors.

## Use it when

- You convert many Illumina paired-end SRA runs to FASTQ and fasterq-dump is the bottleneck
- You want download, conversion and gzip compression in one command

## Skip it when

- Your data are single-end, long-read or cSRA (aligned) archives: the published timings cover only plain Illumina paired-end runs
- You need exact byte-for-byte parity with sra-tools output for every archive type without validating it yourself

## How it is fast

A pure-Rust reader for the SRA/VDB container that decodes and writes FASTQ in parallel, with parallel block gzip or zstd compression of the output, instead of going through the NCBI VDB C libraries and fasterq-dump's temporary-file join step.

## What it costs

- A young reimplementation of the SRA format rather than NCBI's reference code
- Not available on crates.io; install from Bioconda, release binaries or git

## Problems with the evidence

- First-party benchmark on a shared cluster node; the small-file numbers have wide error bars (fasterq-dump 13.02 ± 5.40 relative)
- Measured with sracha v0.9.0; the current release is 0.11.0
- The largest file was timed in a single run
- The benchmark script notes a single-end 100 bp file was dropped as 'unflattering vs fasterq-dump', so the published set favours paired-end data
- Uncompressed output is compared; sracha's default gzip output roughly doubled its time on the small file

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | SRR28588231 | 23 MiB | 0.17 s | 2.17 s | 1.95 s | **13.0x** | | SRR2584863 | 288 MiB | 1.33 s | 7.91 s | 13.36 s | **6.0x** | | ERR1018173 | 1.94 GiB | 6.41 s | 36.06 s | -- | **5.6x** |
>
> — [github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2…](https://github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2317d2d60/README.md)

> | `fasterq-dump` | 2170.6 ± 262.4 | 1970.9 | 2536.9 | 13.02 ± 5.40 |
>
> — [github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2…](https://github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2317d2d60/README.md)

> Benchmarks run with `sracha` v0.9.0, `sra-tools` v3.4.1, on Linux (8 CPUs, Xeon E5-2699 v4, shared cluster node, so expect run-to-run noise on the small files
>
> — [github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2…](https://github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2317d2d60/README.md)

> **ERR1018173 (1.94 GiB, 15.6M spots, Illumina paired, single run)**
>
> — [github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2…](https://github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2317d2d60/README.md)

> # and SRR6691717 (SINGLE 100bp — unflattering vs fasterq-dump which # doesn't have to reassemble pairs).
>
> — [github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2…](https://github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2317d2d60/validation/benchmark.sh)

> "$FASTERQ_DUMP $SMALL_SRA --split-3 -O $SMALL_OUT/fasterq -f"
>
> — [github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2…](https://github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2317d2d60/validation/benchmark.sh)

> license = "MIT"
>
> — [github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2…](https://github.com/rnabioco/sracha-rs/blob/5bdc42bd08800c57ef0c883a88991ff2317d2d60/Cargo.toml)

</details>

# RastQC (FastQC-compatible sequencing read QC)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust FastQC replacement: 2.9x faster than the C++ Falco on one core and 1.8-3.2x faster than FastQC, with matching module calls.

| | |
|---|---|
| **Beats** | FastQC 0.12.1 (Java), the de facto read-QC tool; Falco 1.2.5 (C++ FastQC reimplementation, single-threaded) for the like-for-like rows |
| **Claimed result** | vs Falco 1.2.5, 18.7M reads: 30.55 s vs 10.43 s single-threaded (2.9x), 7.10 s with 4 threads (4.3x); vs FastQC (preprint, 4 threads, 0.1.0): 1.8-3.2x short reads, 4.7-6.5x long reads; 0.1.0 single-threaded was 2.1× slower than Falco |
| **Workload** | FastQC's 12 modules on gzipped Illumina NextSeq FASTQ (1.2M and 18.7M reads) and on ONT and PacBio long-read files. |
| **Metric** | time (fastest of 3 wall-clock runs) and peak RSS |
| **Hardware** | Intel Core i9-9900K @ 3.6 GHz (8C/16T), 32 GB RAM for the Falco rows; an ARM64 Mac for the FastQC rows |
| **OS** | macOS 15 (x86-64) for the Falco rows |
| **Toolchain** | RastQC 0.2.0 release build with lto = true; Falco 1.2.5 (Bioconda); FastQC 0.12.1 |
| **Measured** | 2026-09-24 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS (cargo, Bioconda); single static binary |
| **Install** | cargo install rastqc (or conda install -c bioconda rastqc) |
| **Links** | [repository](https://github.com/Huang-lab/RastQC) · [documentation](https://doi.org/10.64898/2026.03.31.715630) · [benchmark](https://github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263faffa7bb/benchmark/RESULTS.md) |

## Verdict

Against Falco, the C++ FastQC clone, on one core, RastQC 0.2.0 was 2.9x faster on an 18.7M-read NextSeq file (10.43 vs 30.55 s) and 4.3x with 4 threads, with the same QC values and the commands in the repository. Against FastQC itself the preprint reports 1.8-3.2x on short reads and 4.7-6.5x on long reads with 100% module-level concordance, but those rows used the older 0.1.0 with 4 threads on a different Mac. That release was 2.1x slower than Falco single-threaded until a profiling pass in 0.2.0, so the preprint's FastQC gains partly came from threads, not per-core speed.

**Why tier A:** First-party, but the Falco comparison states the machine, OS, build flags (LTO), versions, method and datasets, and ships fetch and run scripts; the FastQC comparison has less detail.

## Use it when

- Running FastQC-style QC on many large FASTQ/BAM files without a Java runtime
- Mixed short- and long-read projects that want one QC tool with a MultiQC-compatible summary

## Skip it when

- You pinned RastQC 0.1.0, which was slower than Falco on one core

## How it is fast

A reader thread decompresses and cuts the file into record-aligned blocks that a worker pool parses as borrowed slices without allocating; order-dependent modules run on one in-order consumer; adapter search is a single SIMD Aho-Corasick pass instead of a brute-force scan per adapter.

## What it costs

- Somewhat more memory than Falco on large files at 0.2.0 (118 vs 86 MB)

## Problems with the evidence

- First-party benchmarks on desktop Macs
- The FastQC comparison used 4 threads of the older 0.1.0 release on different hardware
- Fastest-of-3 rather than median timing

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> achieving 100% module-level concordance with FastQC across 55 out of 55 calls on five model organisms. RastQC’s streaming parallel pipeline with adaptive batch sizing delivers 1.8-3.2x speedup on short-read Illumina data and 4.7-6.5x speedup on long-read ONT/PacBio data, while using 8-9x less memory on small files and comparable memory on large files.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1216192…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1216192%20AND%20SRC:PPR&format=json&resultType=core)

> | Machine | Intel Core i9-9900K @ 3.6 GHz, 8 cores / 16 threads, 32 GB RAM |
>
> — [github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263fa…](https://github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263faffa7bb/benchmark/RESULTS.md)

> | RastQC | `main` at `faa547b` (unreleased) and 0.2.0 — release builds, `lto = true` |
>
> — [github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263fa…](https://github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263faffa7bb/benchmark/RESULTS.md)

> ### DRR045135_1 — 18.7M reads, 72 bp, 828 MB gzipped
>
> — [github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263fa…](https://github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263faffa7bb/benchmark/RESULTS.md)

> | Falco 1.2.5 | 30.55 s | 86 MB | — |
>
> — [github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263fa…](https://github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263faffa7bb/benchmark/RESULTS.md)

> | RastQC 0.2.0 `-t 1` | 10.43 s | 118 MB | 2.9× faster |
>
> — [github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263fa…](https://github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263faffa7bb/benchmark/RESULTS.md)

> | RastQC 0.2.0 `-t 4` | 7.10 s | 150 MB | 4.3× faster |
>
> — [github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263fa…](https://github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263faffa7bb/benchmark/RESULTS.md)

> at `-t 1` was 2.1× slower than Falco on DRR045135_1 and 1.9× slower on
>
> — [github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263fa…](https://github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263faffa7bb/benchmark/RESULTS.md)

> Measured on macOS ARM64 with 4 threads against RastQC 0.1.0 — different hardware and an older RastQC than the table above, so the two are not directly comparable.
>
> — [github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263fa…](https://github.com/Huang-lab/RastQC/blob/cef893bcf3063fd17d8d0e41ac0a8263faffa7bb/README.md)

</details>

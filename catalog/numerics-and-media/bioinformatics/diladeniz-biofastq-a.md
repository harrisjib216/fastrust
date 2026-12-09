# BioFastq-A (FASTQ quality-control reports)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Single-binary FASTQ QC tool that reports 2.4x faster than fastp and 6.8x faster than FastQC on one synthetic file, from single unpinned runs.

| | |
|---|---|
| **Beats** | fastp 0.23.4 (C++) and FastQC 0.12.1 (Java), each with 4 threads |
| **Claimed result** | Synthetic 1M x 150 bp FASTQ: 2.1s vs fastp 5.0s (2.4x) and FastQC 14.3s (6.8x); SRR38033288 (43.5M reads): 33s vs fastp 58s and FastQC 168s, about 1.8x and 5.1x (derived from page data) |
| **Workload** | QC report generation over a synthetic 1M-read x 150 bp FASTQ (302 MB) and the real Illumina run SRR38033288 (43.5M reads, ~14 GB), 4 threads, cold cache |
| **Metric** | wall-clock time (single run) |
| **Hardware** | Not stated (real-data run under WSL2) |
| **OS** | Windows WSL2 for the real-data run |
| **Last commit** | 2026-07-17 |
| **Platforms** | Linux and macOS (Bioconda), any Rust target from source, plus a WebAssembly browser build |
| **Install** | conda install -c bioconda biofastq-a |
| **Links** | [repository](https://github.com/DilaDeniz/BioFastq-a) · [documentation](https://github.com/DilaDeniz/BioFastq-a#readme) · [benchmark](https://github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb46697af81d/README.md) |

## Verdict

The README shows BioFastq-A finishing a synthetic 1M-read FASTQ in 2.1 s against fastp's 5.0 s and FastQC's 14.3 s, and a 43.5M-read Illumina run in 33 s against 58 s and 168 s. These are single wall-clock timings with no CPU named, the real-data run was under WSL2, and the repository's benchmark.sh times a different dataset (NA12878 ERR194147) than either published table. The tools also do different work: fastp parses and filters reads for trimming, FastQC is a JVM tool with heavy startup. A plausible directional result, but not a controlled comparison.

**Why tier D:** First-party, one run per tool, no hardware or rustc version, and the published inputs (a synthetic file and SRR38033288) do not match the inputs in the committed benchmark script.

## Use it when

- You want FastQC-style per-position quality reports from one native binary, faster than the JVM tool
- You run QC in the browser or in containers without Java

## Skip it when

- You also need trimming and filtering output in the same pass, which is what fastp is built for
- Your pipeline relies on FastQC's exact report format, for example for MultiQC aggregation

## How it is fast

Memory-mapped input with a rayon-parallel per-chunk statistics pipeline, compact fixed-size histograms that fit in L1 cache, memchr SIMD scanning, and zlib-rs for gzip decoding; no JVM startup as with FastQC.

## What it costs

- A young single-author tool compared with FastQC's long track record
- Reports are its own HTML format rather than FastQC's

## Problems with the evidence

- One run per tool, no hardware stated; the real-data run was under WSL2
- benchmark.sh in the repository benchmarks NA12878 ERR194147, not the files in the published tables
- Different tools doing different work; fastp was run with adapter trimming disabled but still filters reads
- Version 2.3.1's changelog records a long-read accuracy regression and a paired-end pairing bug introduced by the 2.3.0 performance work

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Synthetic benchmark — **1M reads × 150bp, 302 MB FASTQ, 4 threads, cold cache**
>
> — [github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb…](https://github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb46697af81d/README.md)

> | **BioFastq-A** | **2.1s** | **469K reads/s · 141 MB/s** | Rust | | fastp 0.23.4 | 5.0s | 200K reads/s · 60 MB/s | C++ | | FastQC 0.12.1 | 14.3s | 70K reads/s · 21 MB/s | Java |
>
> — [github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb…](https://github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb46697af81d/README.md)

> BioFastq-A is **2.4× faster than fastp** and **6.8× faster than FastQC**
>
> — [github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb…](https://github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb46697af81d/README.md)

> Real Illumina data — **SRR38033288** (43.5M reads · 6.08 Gbp · ~14 GB · 4 threads · cold cache · WSL2)
>
> — [github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb…](https://github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb46697af81d/README.md)

> | **BioFastq-A** | **33s** | | fastp | 58s | | FastQC | 168s |
>
> — [github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb…](https://github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb46697af81d/README.md)

> WORKDIR="$HOME/benchmark_na12878"
>
> — [github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb…](https://github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb46697af81d/benchmark.sh)

> --disable_adapter_trimming
>
> — [github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb…](https://github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb46697af81d/benchmark.sh)

> It fixes a long-read accuracy regression and a paired-end pairing bug introduced by v2.3.0's performance work
>
> — [github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb…](https://github.com/DilaDeniz/BioFastq-a/blob/a920b139b8dbeab4d7937c7cbccdcb46697af81d/CHANGELOG.md)

</details>

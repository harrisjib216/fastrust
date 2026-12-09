# SOAPnuke 3 (Rust rewrite of the SOAPnuke read preprocessor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core with native compression libraries (C/C++)` · `GPL-3.0` · 🟢 active

> Rust rewrite of BGI's SOAPnuke read preprocessor; 25.8% less wall time than fastp and 3.2x faster than SOAPnuke 2 on a full 30x-plus WGS run at 32 cores.

| | |
|---|---|
| **Beats** | fastp 1.4.0 and Cutadapt 5.2; SOAPnuke 2.1.10 (C++), its own predecessor |
| **Claimed result** | HG002 WGS, 430,952,721 pairs, 32 cores, medians of three: SOAPnuke 3.0.0 376.49 s vs fastp 1.4.0 507.37 s (25.8% less elapsed time), Cutadapt 5.2 751.98 s, SOAPnuke 2.1.10 1,201.45 s; peak RSS 0.225 GiB vs 0.533 GiB for fastp. 8 cores: 680.48 s vs 876.52 s for fastp. 16 cores: 376.90 s vs 614.65 s. |
| **Workload** | Paired-end FASTQ preprocessing (filtering, gzip level 4 output) of a complete NovaSeq X HG002 run (58.1 GB compressed), followed by BWA/GATK variant calling to check downstream accuracy. |
| **Metric** | time |
| **Hardware** | Shared Linux host, two Intel Xeon Gold 6442Y sockets (48 physical cores); inputs and outputs on Lustre |
| **OS** | Linux |
| **Toolchain** | Release profile opt-level 3, thin LTO, codegen-units 1; tested toolchain Rust/Cargo 1.99.1 |
| **Measured** | 2026-11-05 |
| **Last commit** | 2026-11-24 |
| **Platforms** | Linux x86_64 and ARM64 |
| **Install** | bioconda soapnuke3, or build from the release source archive |
| **Links** | [repository](https://github.com/BGI-flexlab/SOAPnuke3) · [benchmark](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/docs/benchmarks/hg002-wgs-20261105/RESULTS.md) |

## Verdict

Preprocessing a full 430.9 M-pair HG002 WGS run at 32 cores took 376.49 s against 507.37 s for fastp (25.8% less elapsed time), 751.98 s for Cutadapt and 1,201.45 s for SOAPnuke 2, with downstream variant-calling F1 matching fastp's to the third decimal. The margin over fastp is modest, the tools ran different profiles (filtering vs quality-end trimming), and SOAPnuke 3 stopped scaling beyond 16 cores on the shared Lustre filesystem.

**Why tier C:** First-party, three runs per cell with ranges, the CPU and exact parameters stated, and all 54 observations published. The host was shared and not reserved, inputs sat on Lustre, the updated tools were measured in a later supplement than the others, and no rustc version is given.

## Use it when

- You preprocess whole-genome FASTQ at scale and want lower wall time and memory than fastp with the same downstream calls
- You run SOAPnuke 2 today: version 3 is about 3x faster with 8.5 GB less memory

## Skip it when

- Your storage caps throughput: SOAPnuke 3 took the same time at 16 and 32 cores here
- You need Cutadapt-style quality-end trimming semantics rather than read filtering

## How it is fast

The project does not describe a speed mechanism. It is a Rust rewrite of the C++ SOAPnuke 2 core with vendored native compression code (zlib, optionally rapidgzip for parallel gzip decoding), and it reached about 154 MB/s of compressed input at 16 cores, after which the shared Lustre storage appears to be the limit.

## What it costs

- Uses more CPU time than fastp at 32 cores (1,223% vs 1,158%) while finishing sooner

## Problems with the evidence

- One sample on one shared host with Lustre storage; cores were pinned but not reserved
- SOAPnuke 3 and fastp were measured in a later supplement than the other four tools, not one randomized block
- One of the three 8-core SOAPnuke 3 runs took 996.13 s; the median is reported
- Tools used different profiles (filtering vs quality-end trimming), as the methods note

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-09</summary>

> SOAPnuke processes short-read FASTQ data with a Rust core and native compression libraries.
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/README.md)

> At 32 cores, SOAPnuke 3.0.0 completed in **6.27 minutes**, compared with **8.46 minutes for fastp 1.4.0**: **25.8% less elapsed time**. Median peak RSS was **0.225 GiB**, compared with **0.533 GiB** for fastp.
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/README.md)

> | SOAPnuke 3.0.0 | 376.49 | 1,223.0 | 0.225 | 154.44 | 430,883,998 |
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/README.md)

> | SOAPnuke 2.1.10 | 1,201.45 | 3,135.4 | 8.530 | 48.39 | 430,883,993 |
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/README.md)

> | fastp 1.4.0 | 507.37 | 1,157.6 | 0.533 | 114.60 | 430,889,028 |
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/README.md)

> | Cutadapt 5.2 | 751.98 | 806.4 | 0.081 | 77.32 | 429,492,691 |
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/README.md)

> We compared six tools on the complete **430,952,721-pair HG002 WGS dataset**
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/README.md)

> The tested toolchain uses Rust/Cargo 1.99.1
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/README.md)

> | SOAPnuke 3.0.0 | 8 | 3 | 680.48 | 637.58–996.13 |
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/docs/benchmarks/hg002-wgs-20261105/RESULTS.md)

> | SOAPnuke 3.0.0 | 16 | 3 | 376.90 | 373.99–393.37 |
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/docs/benchmarks/hg002-wgs-20261105/RESULTS.md)

> | fastp 1.4.0 | 8 | 3 | 876.52 | 866.23–905.19 |
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/docs/benchmarks/hg002-wgs-20261105/RESULTS.md)

> | fastp 1.4.0 | 16 | 3 | 614.65 | 612.52–639.30 |
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/docs/benchmarks/hg002-wgs-20261105/RESULTS.md)

> | SOAPnuke 3.0.0 | 99.6876 | 98.0504 | 98.8622 |
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/docs/benchmarks/hg002-wgs-20261105/RESULTS.md)

> | fastp 1.4.0 | 99.6880 | 98.0505 | 98.8625 |
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/docs/benchmarks/hg002-wgs-20261105/RESULTS.md)

> Shared Linux host, two Intel Xeon Gold 6442Y sockets, 48 physical cores / 96 logical CPUs. Inputs and outputs were on the same **Lustre** filesystem.
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/docs/benchmarks/hg002-wgs-20261105/METHODS.md)

> Affinity restricts placement but does not reserve cores.
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/docs/benchmarks/hg002-wgs-20261105/METHODS.md)

> These were not one contemporaneous randomized six-tool block.
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/docs/benchmarks/hg002-wgs-20261105/METHODS.md)

> it does not establish universal speed leadership, noninferiority, or biological equivalence.
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/docs/benchmarks/hg002-wgs-20261105/METHODS.md)

> lto = "thin"
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/soapnuke-rs/Cargo.toml)

> Opaque owned gzip uses zlib; explicit rapidgzip requires supported seekable input and worker budget.
>
> — [github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a…](https://github.com/BGI-flexlab/SOAPnuke3/blob/4b58e683bbdbbe5d45648ac9d9c3a6f4a949487c/docs/ARCHITECTURE.md)

</details>

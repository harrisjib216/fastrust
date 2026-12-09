# D4 format and d4tools

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (with C and Python bindings)` · `MIT` · 🟡 stale

> Read-depth file format and tools that the authors measured 3-440x faster than BigWig and compressed BED for queries and summaries.

| | |
|---|---|
| **Beats** | BigWig files and compressed BED files (the standard formats for per-base read depth) |
| **Claimed result** | 3 to 440 fold speed improvements over existing formats (BigWig, compressed BED) for random access, aggregation and summarization of read depth |
| **Workload** | Create, randomly query, aggregate and summarise per-base sequencing depth for RNA-seq and whole-genome sequencing datasets |
| **Metric** | Wall-clock time per task |
| **Hardware** | Intel Xeon Gold 6230 @ 2.10GHz, 376GB RAM |
| **OS** | CentOS 7.6 |
| **Toolchain** | Rust 1.47.0-nightly |
| **Measured** | 2020 |
| **Last commit** | 2025-04-25 |
| **Platforms** | Linux and macOS; C API and Python (pyd4) bindings |
| **Install** | cargo install d4tools, or conda install d4tools from bioconda |
| **Links** | [repository](https://github.com/38/d4-format) · [documentation](https://docs.rs/d4) · [benchmark](https://github.com/38/d4-format/blob/6f4031309958a7a1e471c9081369f2012d82705e/README.md) |

## Verdict

The authors report 3 to 440 fold speed improvements over existing formats for random access, aggregation and summarization of read depth, with smaller files, in a peer-reviewed Nature Computational Science paper whose scripts are in the repository. The README gives only the range, so the per-task figures cannot be checked without the paywalled article, and the run is from 2020-2021 on a large Xeon server.

**Why tier C:** First-party (peer-reviewed) with reproduction scripts, hardware, OS and rustc version published, but the README quotes only a 3-440x range; the per-task numbers are behind the journal paywall.

## Use it when

- You store and query per-base depth for many samples (coverage QC, CNV calling, RNA-seq depth)
- You repeatedly compute region means or histograms over whole genomes

## Skip it when

- Your downstream tools only read BigWig or bedGraph
- You need a widely supported interchange format

## How it is fast

D4 samples the input to choose a fixed bit width that covers most depth values, stores depths as a dense bit-packed array that can be indexed by position directly, and puts the rare larger values in a sparse secondary table. Random access becomes arithmetic instead of decompressing and scanning blocks, and summaries run over the packed array in parallel.

## What it costs

- New format with limited tool support outside d4tools and pyd4

## Problems with the evidence

- Only the 3-440x range appears in the README; details are in a paywalled paper
- Measured on a 376 GB Xeon server with a 2020 nightly compiler
- Authors' own comparison

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> provide an alternative to BigWig for fast analysis and compact storage of quantitative genomics datasets
>
> — [github.com/38/d4-format/blob/6f4031309958a7a1e471c9081369f2012d8270…](https://github.com/38/d4-format/blob/6f4031309958a7a1e471c9081369f2012d82705e/README.md)

> We sought to improve on existing formats such as BigWig and compressed BED files by creating the Dense Depth Data Dump (D4) format and tool suite.
>
> — [github.com/38/d4-format/blob/6f4031309958a7a1e471c9081369f2012d8270…](https://github.com/38/d4-format/blob/6f4031309958a7a1e471c9081369f2012d82705e/README.md)

> offers 3 to 440 fold speed improvements over existing formats for random access, aggregation and summarization
>
> — [github.com/38/d4-format/blob/6f4031309958a7a1e471c9081369f2012d8270…](https://github.com/38/d4-format/blob/6f4031309958a7a1e471c9081369f2012d82705e/README.md)

> - Processor: Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz - RAM: 376GB
>
> — [github.com/38/d4-format/blob/6f4031309958a7a1e471c9081369f2012d8270…](https://github.com/38/d4-format/blob/6f4031309958a7a1e471c9081369f2012d82705e/README.md)

> - Rust Version: 1.47.0-nightly
>
> — [github.com/38/d4-format/blob/6f4031309958a7a1e471c9081369f2012d8270…](https://github.com/38/d4-format/blob/6f4031309958a7a1e471c9081369f2012d82705e/README.md)

</details>

# RustQC (RNA-seq QC suite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> A Rust reimplementation of the nf-core/rnaseq QC tools that produced all outputs for a 186M-read BAM in 15 minutes versus ~15.5 hours of sequential tool time.

| | |
|---|---|
| **Beats** | The nf-core/rnaseq QC steps run as separate tools: RSeQC 5.0.4 (including tin.py), dupRadar 1.38.0, Qualimap 2.3, featureCounts 2.1.1, preseq 3.2.0, samtools 1.25 and bedtools 2.31.1 |
| **Claimed result** | GM12878 REP1 (~186M reads): traditional workflow sequential total ~15h 34m vs RustQC 14m 54s for all outputs in a single pass; largest single steps TIN (RSeQC tin.py) 9h 45m, dupRadar 2h 14m 24s, Qualimap rnaseq 49m 58s, read_duplication 33m 1s. RustQC peak memory 11.4 GB vs up to 10.2 GB for read_duplication alone; 174.2% average CPU utilisation. About 63x on the sequential total and about 39x against TIN alone (derived from page data) |
| **Workload** | QC of a paired-end RNA-seq BAM aligned to GRCh38 (63,677 genes): duplication, strandedness, read distribution, junctions, TIN, saturation, featureCounts, preseq, samtools stats and Qualimap metrics; traditional tools each in their own container with wall-clock from the Nextflow trace, RustQC run as rustqc rna with all tools enabled. |
| **Metric** | wall time |
| **Hardware** | AWS cloud (instance type not stated) |
| **OS** | Linux (containers via Nextflow) |
| **Measured** | 2026-03-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS static binaries; Docker image |
| **Install** | cargo install rustqc (or release binaries, or ghcr.io/seqeralabs/rustqc) |
| **Links** | [repository](https://github.com/seqeralabs/RustQC) · [documentation](https://seqeralabs.github.io/RustQC/) · [benchmark](https://github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce45c93fe/docs/src/content/docs/rna/benchmark-details.mdx) |

## Verdict

On one ~186M-read BAM, RustQC produced all QC outputs in a single pass in 14m 54s, against ~15h 34m for the traditional tools run one after another, about 63x (derived from page data). The headline sums the tools sequentially; in a real pipeline they run in parallel and TIN alone takes 9h 45m, which still leaves RustQC about 39x faster on wall-clock (derived from page data), but the 63x is not a wall-clock comparison.

**Why tier C:** First-party with a public Nextflow benchmark pipeline (RustQC-benchmarks), upstream versions and the dataset stated, but the AWS instance type, CPU count and rustc version are not given, and there is one run on one sample.

## Use it when

- Running RNA-seq QC at scale in nf-core/rnaseq-style pipelines, where TIN, dupRadar and Qualimap dominate runtime
- You want all QC metrics from one command and one read of the BAM

## Skip it when

- You need bit-exact outputs from the original tools: RustQC documents known differences per tool
- You only need one cheap metric such as samtools flagstat, where the single-pass advantage is small

## How it is fast

One pass over the BAM feeds every QC module instead of each tool re-reading the file, the analyses are compiled Rust instead of R, Python and Java, and work is split across chromosomes on multiple threads; the slowest legacy step, RSeQC's tin.py at 9h 45m, disappears into that shared pass.

## What it costs

- GPL-3.0 licence
- A reimplementation: correctness relies on its per-tool validation against the listed upstream versions

## Problems with the evidence

- The ~15h 34m baseline is the sum of the tools run sequentially; nf-core runs several in parallel, so wall-clock savings are smaller (bounded by TIN's 9h 45m)
- One sample, one run, on an unstated AWS instance
- RustQC is multi-threaded (174% average CPU) while several legacy tools are single-threaded
- Peak memory is slightly higher than any single legacy step (11.4 GB vs 10.2 GB)
- An independent benchmark by Fulcrum Genomics, makers of the competing riker (RustQC 0.2.1 from bioconda, two ENCODE RNA-seq BAMs on an AWS instance, RustQC limited to the modules riker also has), timed RustQC at 6:52 and 13:04 against 11:33 and 23:47 for single-threaded Picard CollectRnaSeqMetrics, about 1.7x and 1.8x faster, while riker took 0:22 and 0:37, 18.5x and 21.1x faster than RustQC on one thread and about 9-10x at four; RustQC peaked at 15 GB of memory (Picard ratios derived from page data).

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-10</summary>

> | **Sequential total**         |         **~15h 34m** | **14m 54s** |
>
> — [github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce…](https://github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce45c93fe/docs/src/content/docs/rna/benchmark-details.mdx)

> | **All outputs, single pass** |                   -- | **14m 54s** |
>
> — [github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce…](https://github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce45c93fe/docs/src/content/docs/rna/benchmark-details.mdx)

> | TIN (RSeQC tin.py)           |           **9h 45m** |          -- | | Qualimap rnaseq              |              49m 58s |          -- | | dupRadar                     |           2h 14m 24s |          -- |
>
> — [github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce…](https://github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce45c93fe/docs/src/content/docs/rna/benchmark-details.mdx)

> | read_duplication (RSeQC)     |               33m 1s |          -- |
>
> — [github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce…](https://github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce45c93fe/docs/src/content/docs/rna/benchmark-details.mdx)

> RustQC ran with 174.2% average CPU utilisation (multi-threaded). In a real pipeline some traditional tools run in parallel, but TIN alone (9h 45m) sets a hard lower bound on wall-clock time. Peak memory: 11.4 GB for RustQC vs. up to 10.2 GB for read_duplication alone.
>
> — [github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce…](https://github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce45c93fe/docs/src/content/docs/rna/benchmark-details.mdx)

> A paired-end RNA-seq BAM aligned to GRCh38 (63,677 genes), benchmarked on AWS (2026-03-09)
>
> — [github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce…](https://github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce45c93fe/docs/src/content/docs/rna/benchmark-details.mdx)

> - Traditional tools: each in its own container; timings are wall-clock from the Nextflow execution trace
>
> — [github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce…](https://github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce45c93fe/docs/src/content/docs/rna/benchmark-details.mdx)

> The speedup comes from three things: a single BAM pass instead of one per tool, compiled Rust instead of interpreted R/Python, and multi-threaded parallelism across chromosomes.
>
> — [github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce…](https://github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce45c93fe/docs/src/content/docs/rna/benchmark-details.mdx)

> Time per sample - RustQC on 10 GB BAM
>
> — [rewrites.bio/](https://rewrites.bio/)

> ## Large dataset: GM12878 REP1 (~186M reads)
>
> — [github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce…](https://github.com/seqeralabs/RustQC/blob/52c01d1881d84c169ded11b31748113ce45c93fe/docs/src/content/docs/rna/benchmark-details.mdx)

> | ENCFF028IUE | single-end | 2.7 GB | 31.4 M | 0:22 | 11:33 | 6:52 | **31×** | **18.5×** |
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> | ENCFF482AEE | paired-end | 4.2 GB | 54.7 M | 0:37 | 23:47 | 13:04 | **38×** | **21.1×** |
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> Picard 3.4.0 on OpenJDK 25.0.2, mosdepth 0.3.14, RustQC 0.2.1,
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> even at four threads RustQC trails riker by ~9–10×.
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> disables the ones riker has no analog for (dupRadar, preseq, read-duplication, junction saturation, the samtools passthroughs) so the two do comparable work.
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> Picard `CollectRnaSeqMetrics` peaks at 9.6 GB and RustQC at 15 GB
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

</details>

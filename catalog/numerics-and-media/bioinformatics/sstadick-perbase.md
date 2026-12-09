# perbase (per-base sequencing depth and metrics)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (rust-htslib)` · `MIT` · 🟢 active

> Rust per-base depth and base-count tool; 3.0x faster than sambamba depth base on a 30x human genome with 32 threads, 2.1x with mate-overlap correction.

| | |
|---|---|
| **Beats** | sambamba depth base (D, multithreaded), with the same 32 threads; samtools depth and bam-readcount are named but not timed |
| **Claimed result** | perbase base-depth vs sambamba depth base on a 30X WGS BAM, 32 threads: 3.0x faster in standard mode, 2.1x faster in mate-fix mode; mate-fix strategies all 47.7-48.2 minutes |
| **Workload** | Per-base depth and base counts across the whole genome of a 30x 1000 Genomes WGS BAM (HG00157), standard and mate-fix (overlapping read pairs counted once) modes, timed with hyperfine. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 3950X (16 cores, 32 threads), 64 GB RAM; 32 threads per tool |
| **Measured** | 2026-01 |
| **Last commit** | 2026-10-31 |
| **Platforms** | Linux and macOS (bioconda, cargo) |
| **Install** | cargo install perbase (or conda install -c bioconda perbase) |
| **Links** | [repository](https://github.com/sstadick/perbase) · [documentation](https://docs.rs/perbase) · [benchmark](https://github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d18492d025/paper/paper.md) |

## Verdict

The perbase JOSS paper times per-base depth over a full 30x human genome (HG00157) with 32 threads and reports perbase 3.0x faster than sambamba in standard mode and 2.1x faster with mate-overlap correction, where a full run takes about 48 minutes. It also counts deletions and excludes reference skips differently from sambamba, so the outputs are not identical. The minute-level runtimes are in a figure; only the ratios and the mate-fix times are in the text.

**Why tier C:** First-party (perbase's author); the exact commands, hyperfine and the CPU are stated, but tool versions are not and the per-tool runtimes are only plotted.

## Use it when

- Per-base depth or base-count tables over whole genomes on many-core machines
- You need deletions counted toward depth, reference skips excluded, or mate-overlap correction

## Skip it when

- Depth summaries over windows or regions: mosdepth-style tools (or perbase only-depth) are much cheaper than per-base output
- Single-threaded environments, where the parallel advantage disappears

## How it is fast

Splits the genome into regions and processes them in parallel with Rayon, each worker running its own htslib pileup (rust-htslib with libdeflate), and streams results back in order.

## What it costs

- Per-base output for a whole genome is very large on disk

## Problems with the evidence

- First-party benchmark with ratios only in text (runtimes in a figure)
- No comparison with samtools depth or mosdepth
- Depth definitions differ from sambamba, so the tools do slightly different work

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> The results show that `perbase` significantly outperforms `sambamba` in both standard and mate-fix modes, with speed improvements of 3.0x and 2.1x respectively.
>
> — [github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d184…](https://github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d18492d025/paper/paper.md)

> Performance across the nine mate-fix resolution strategies is remarkably consistent, with all methods completing within a 0.5-minute range (47.7-48.2 minutes)
>
> — [github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d184…](https://github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d18492d025/paper/paper.md)

> To demonstrate performance, we benchmark `base-depth` against `sambamba` [@Tarasov2015] on a 30X whole genome sequencing dataset (HG00157 from the 1000 Genomes Project [@1000GenomesConsortium2015], [@Byrska2022]).
>
> — [github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d184…](https://github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d18492d025/paper/paper.md)

> Benchmarks were performed on a system with an AMD Ryzen 9 3950X 16-Core Processor (32 threads) and 64 GB of RAM. Both tools used 32 threads for processing.
>
> — [github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d184…](https://github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d18492d025/paper/paper.md)

> perbase base-depth -t 32 -o output.tsv input.bam sambamba depth base -t 32 -F "" -o output.tsv input.bam
>
> — [github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d184…](https://github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d18492d025/paper/paper.md)

> For instance, tools differ in how they calculate depth: `perbase` counts deletions (D in CIGAR) toward depth while `bam-readcount` does not; `perbase` correctly excludes reference skips (N in CIGAR) from depth while `sambamba` includes them.
>
> — [github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d184…](https://github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d18492d025/paper/paper.md)

> `perbase` leverages Rust's concurrency system to automagically parallelize over your input regions.
>
> — [github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d184…](https://github.com/sstadick/perbase/blob/213e77439b2c216662528c5eebfff2d18492d025/README.md)

</details>

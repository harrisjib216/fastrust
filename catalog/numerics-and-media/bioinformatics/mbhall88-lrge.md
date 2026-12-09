# LRGE (genome size estimation from long-read overlaps)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with minimap2 through minimap2-sys)` · `MIT` · 🟢 active

> Rust genome-size estimator from long-read overlaps: more accurate than k-mer tools, the same CPU time as GenomeScope2, and the least memory.

| | |
|---|---|
| **Beats** | GenomeScope2 on a KMC k-mer spectrum, and Mash sketch's genome-size estimate (plus Raven assembly for reference) |
| **Claimed result** | CPU time: LRGE 2set mean 38.2 s (median 17.4 s) vs GenomeScope2 mean 31.9 s (median 31.6 s), no significant difference; memory: LRGE 2set mean 776 MB (median 749 MB), lowest of all methods; Raven mean 7.2 GB; Mash maximum 42 GB |
| **Workload** | Genome size estimation for thousands of public bacterial ONT and PacBio read sets, LRGE 2set strategy (10,000 target and 5,000 query reads overlapped with minimap2) |
| **Metric** | CPU time and maximum memory per sample |
| **Hardware** | Server with Intel Xeon Gold 6448H CPUs |
| **OS** | Red Hat Enterprise Linux 9.4 |
| **Measured** | 2025 |
| **Last commit** | 2026-09-08 |
| **Platforms** | Linux and macOS; precompiled binaries, Bioconda and a container image |
| **Install** | cargo install lrge, or conda install -c bioconda lrge |
| **Links** | [repository](https://github.com/mbhall88/lrge) · [documentation](https://doi.org/10.1093/bioinformatics/btaf593) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12608075/fullTextXML) |

## Verdict

The abstract says LRGE beats k-mer methods in accuracy and computational efficiency, but the paper's own runtime section finds no significant CPU-time difference between LRGE 2set (mean 38.2 s, median 17.4 s) and GenomeScope2 (mean 31.9 s, median 31.6 s); the efficiency win is memory (LRGE 2set mean 776 MB, lowest of all methods, against a Mash maximum of 42 GB). Its real advantage is accuracy, and on speed it is on par with the k-mer default rather than faster.

**Why tier C:** First-party but peer reviewed (Bioinformatics 2025) on public bacterial long-read runs with the server CPU and OS stated and the Snakemake workflow public; no Rust toolchain stated, and per-method numbers beyond the means and medians are in a figure and supplement.

## Use it when

- You need a genome-size estimate from long reads before subsampling or assembly, with low memory
- Bacterial ONT or PacBio read sets where k-mer spectra are noisy

## Skip it when

- You want a faster estimate than GenomeScope2: CPU time is about the same
- Highly repetitive inputs, where the paper reports CPU-time outliers up to hours for the all-vs-all strategy

## How it is fast

Instead of counting every k-mer in the read set, LRGE overlaps a small random subset of reads (a 10,000-read target set against 5,000 query reads) with minimap2 and infers genome size from how many overlaps each read gets, so memory stays under a gigabyte regardless of coverage.

## What it costs

- Overlap work is done by minimap2 (C) under the Rust driver

## Problems with the evidence

- Speed is on par with GenomeScope2, not faster; the efficiency gain is memory
- Runtime grows with the number of overlaps, giving large outliers
- Published results used LRGE 0.3.x; the README says v1.0.0 behaves differently and was timed on other hardware

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> On bacterial genomes, LRGE outperforms k-mer-based methods in both accuracy and computational efficiency
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12608075/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12608075/fullTextXML)

> In terms of CPU time, LRGE 2set (mean: 38.2 s, median: 17.4 s) and GenomeScope2 (mean: 31.9 s, median: 31.6 s) had the quickest runtime, with no significant difference between the two.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12608075/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12608075/fullTextXML)

> LRGE 2set memory usage (mean: 776 MB, median: 749 MB) was significantly lower than all other methods, while Raven had the highest memory usage (mean: 7.2 GB, median: 7.7 GB). The highest recorded memory usage was Mash, with a maximum of 42 GB.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12608075/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12608075/fullTextXML)

> All experiments for prokaryotic samples were conducted on a server running Red Hat Enterprise Linux (RHEL) 9.4 equipped with Intel ® Xeon ® Gold 6448H CPUs.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12608075/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12608075/fullTextXML)

> this indicates that the runtime is proportional to the number of overlaps
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12608075/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12608075/fullTextXML)

> **Pin the 0.3.x series to reproduce the published results.**
>
> — [github.com/mbhall88/lrge/blob/01669fe358e3c6aec7328d5e4c238bdeb0eb2…](https://github.com/mbhall88/lrge/blob/01669fe358e3c6aec7328d5e4c238bdeb0eb2397/README.md)

</details>

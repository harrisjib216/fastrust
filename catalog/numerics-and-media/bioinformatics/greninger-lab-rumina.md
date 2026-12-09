# RUMINA (UMI deduplication and error correction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Multithreaded Rust UMI deduplicator: about 10x faster than UMI-tools on a 1.3-billion-read iCLIP set, but with 8 threads against single-threaded UMI-tools and different deduplication rules.

| | |
|---|---|
| **Beats** | UMI-tools (Python, the standard UMI deduplicator, single-threaded) and UMICollapse (Java) |
| **Claimed result** | Up to 10-fold faster than existing tools; iCLIP 1.3 billion reads: 7.7 minutes (8 threads) vs UMICollapse 30.4 minutes and UMI-tools 78.5 minutes; 12 million reads in under 20 minutes on 8 CPU threads vs over 100 minutes for UMI-tools |
| **Workload** | UMI-aware deduplication of aligned reads: simulated HIV amplicon sets (1.5-24 million reads) and a 1.3-billion-read iCLIP dataset with 5 nt barcodes. |
| **Metric** | time (wall time) and peak memory |
| **Measured** | 2025 |
| **Last commit** | 2026-04-22 |
| **Platforms** | Linux and macOS (cargo, Rust 1.86+) |
| **Install** | cargo install rumina |
| **Links** | [repository](https://github.com/greninger-lab/rumina) · [documentation](https://doi.org/10.1093/bioinformatics/btag097) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML) |

## Verdict

The Bioinformatics paper reports RUMINA deduplicating 1.3 billion iCLIP reads in 7.7 minutes against 30.4 minutes for UMICollapse and 78.5 minutes for UMI-tools (about 10x, derived from page data), and 12 million reads in under 20 minutes against over 100 minutes for UMI-tools. RUMINA ran on 8 CPU threads while UMI-tools is single-threaded, and it does different work: it drops singleton UMI clusters and picks reads by majority rule rather than MAPQ, so coverage and SNV calls differ. The paper says RUMINA performed consistently at 1, 4 or 8 threads, but the single-thread timings are only in supplementary tables, so the 'up to 10-fold' headline is not shown at equal threads. RUMINA also used more memory than UMI-tools (2.39 GB vs 1.24 GB on iCLIP; up to 5.4 GB vs under 1 GB on the simulated sets).

**Why tier C:** First-party; public code and a paper repository, but no hardware, tool versions or commands in the text, and the thread counts differ between tools.

## Use it when

- Ultra-low-frequency variant detection from UMI amplicon data, where its singleton removal cut false positives
- Large UMI datasets on multi-core machines

## Skip it when

- You need output matching UMI-tools' MAPQ-based representative reads
- Memory-constrained runs: UMI-tools stayed under about 1 GB

## How it is fast

Clusters UMIs with BK-trees and processes positions in parallel across threads in Rust, instead of UMI-tools' single-threaded Python loop.

## What it costs

- Uses more memory than UMI-tools

## Problems with the evidence

- 8-thread RUMINA vs single-threaded UMI-tools
- Different deduplication semantics (singleton removal, majority-rule reads), so outputs differ
- No hardware or versions stated

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> enhances reproducibility, and processes sequencing data up to 10-fold faster than existing tools.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML)

> RUMINA completed deduplication in 7.7 minutes using 8 threads, outperforming UMICollapse (30.4 minutes) and UMI-tools (78.5 minutes) (Fig. 3, available as supplementary data at
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML)

> For instance, RUMINA processed 12 million reads in under 20 minutes using 8 CPU threads, compared to over 100 minutes for UMI-tools.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML)

> Memory usage remained under 1 GB for UMI-tools, while RUMINA required up to 5.4 GB, and UMICollapse up to 3.8 GB.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML)

> online). Memory usage was 2.39 GB for RUMINA, significantly lower than UMICollapse (32.88 GB) but slightly higher than UMI-tools (1.24 GB) (Table 3, available as supplementary data at
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML)

> online). RUMINA maintained consistent performance when run with 1, 4, or 8 threads, demonstrating robust scalability (Tables 3–5, available as supplementary data at
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML)

> Singleton filtering was not applied to UMI-tools or UMICollapse because these tools do not provide an explicit mechanism to remove singleton UMI clusters during deduplication; consequently, their default outputs retain singleton-derived reads.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML)

> We applied RUMINA to a large empirical iCLIP dataset encompassing 1.3 billion 1 × 75 bp Illumina reads from 35 FASTQ files across three-to-six biological replicates
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12975283/fullTextXML)

</details>

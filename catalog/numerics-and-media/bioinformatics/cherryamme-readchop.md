# ReadChop (barcode demultiplexing of long reads)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust long-read demultiplexer: more than 2x faster than Nanoplexer, 6x faster than Dorado and 30x faster than Cutadapt at equal thread counts, with chimera filtering.

| | |
|---|---|
| **Beats** | Cutadapt (the general-purpose adapter/barcode tool), ONT Dorado's demultiplexer, and Nanoplexer, at the same thread counts |
| **Claimed result** | 10^6 simulated nanopore reads, >12 threads: >2 times faster than Nanoplexer, >6 times faster than Dorado, >30 times faster than Cutadapt |
| **Workload** | Demultiplexing 10^6 Badread-simulated reads (~5 kb templates) from the ONT SQK-RBK004 kit with 48 barcodes, timed with hyperfine at varying thread counts. |
| **Metric** | time (wall time, hyperfine) |
| **Measured** | 2026 |
| **Last commit** | 2026-09-06 |
| **Platforms** | Linux, macOS, Windows (build from source; Rust 1.70+) |
| **Install** | git clone https://github.com/cherryamme/ReadChop && cargo build --release |
| **Links** | [repository](https://github.com/cherryamme/ReadChop) · [documentation](https://doi.org/10.1093/bioinformatics/btag339) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13310090/fullTextXML) |

## Verdict

The Bioinformatics application note benchmarks ReadChop with hyperfine against Cutadapt, Dorado and Nanoplexer on 10^6 simulated 5 kb nanopore reads (48 barcodes) across thread counts under identical resources: at more than 12 threads it is more than 2 times faster than Nanoplexer, more than 6 times faster than Dorado and more than 30 times faster than Cutadapt, nearing disk I/O saturation. Its assignment rate (98.41%) is slightly lower than Cutadapt's and Nanoplexer's because it filters chimeras and anomalous structures, with 100.00% accuracy. Absolute runtimes are only plotted, and the speedups are given as lower bounds.

**Why tier C:** First-party; hyperfine and equal thread counts, public code and a manuscript repository, but no hardware or tool versions in the text and runtimes only in a figure.

## Use it when

- Custom, multi-segment or very high-plex barcode designs on nanopore or PacBio reads
- Chimeric reads need to be filtered during demultiplexing

## Skip it when

- Standard ONT kits inside a Dorado basecalling workflow, where demultiplexing comes for free
- Maximum read retention matters more than precision (Cutadapt and Nanoplexer assigned slightly more reads)

## How it is fast

Matches barcodes with Myers' bit-parallel edit-distance algorithm in a local scan window and streams reads through a multithreaded pipeline.

## What it costs

- Slightly lower assignment rate in exchange for stricter filtering

## Problems with the evidence

- First-party benchmark with lower-bound ratios read from a figure; no hardware stated
- Simulated data for the speed test

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Performance benchmarking was conducted using hyperfine across varying thread counts. ReadChop demonstrated significantly superior processing speeds compared to competing tools. Notably, at thread counts exceeding 12, execution speed approached the disk I/O saturation point. While ReadChop consistently outperformed competing tools across all threading configurations, its advantage was most pronounc…
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13310090/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13310090/fullTextXML)

> To evaluate performance against current community standards, we benchmarked ReadChop against Cutadapt, Nanoplexer and Dorado using a simulated library based on the ONT SQK-RBK004 kit (48 barcode sets, 10^6 reads, ∼ 5 kb template length) under identical computational resources.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13310090/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13310090/fullTextXML)

> In terms of assignment rate, ReadChop (98.41%) was marginally lower than Cutadapt (99.60%) and Nanoplexer (99.83%), but outperformed Dorado (98.07%) (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13310090/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13310090/fullTextXML)

> The core of ReadChop is a barcode recognition module based on Myers’ bit-parallel algorithm.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13310090/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13310090/fullTextXML)

</details>

# TaxaGO (phylogenetically informed Gene Ontology enrichment)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Rust GO enrichment tool: 11x faster than GOATools on one species and 22-70x across 100 species, but multithreaded against single-threaded Python and R tools.

| | |
|---|---|
| **Beats** | GOATools (Python), the usual local GO enrichment tool; clusterProfiler and topGO (R) also timed, all with default parameters |
| **Claimed result** | Single species: 0.47 sec vs 5.38 (GOATools), 6.24 (clusterProfiler) and 11.01 sec (topGO), 11.45×, 13.28× and 23.42×; 100 species: 27.77 s vs 10.27, 5.39 and 32.55 min, 22.19x, 11.64× and 70.33×; up to 3.79× less memory |
| **Workload** | GO enrichment for randomly chosen eukaryotic species sets of 1 to 100 species with the same background data, three iterations per tool with classic count propagation. |
| **Metric** | time (wall clock) and peak memory |
| **Hardware** | Intel Xeon Gold 6248R @ 3.00GHz, 16 cores, 100 GB RAM; TaxaGO multithreaded, others single-threaded |
| **Toolchain** | Rust 1.83.0; CMDBench 0.1.22 |
| **Measured** | 2025 |
| **Last commit** | 2025-10-17 |
| **Platforms** | Linux, macOS, Windows (from source; Electron GUI) |
| **Install** | cargo install --path . (from a clone) |
| **Links** | [repository](https://github.com/Georgakopoulos-Soares-lab/TaxaGO) · [documentation](https://doi.org/10.1093/bib/bbaf572) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML) |

## Verdict

In Briefings in Bioinformatics, on a 16-core Xeon Gold 6248R, TaxaGO finished a single-species enrichment in 0.47 s against 5.38 s for GOATools (11.45x) and 100 species in 27.77 s against 10.27 min (22.19x), with up to 70.33x over topGO. But TaxaGO used every core while the Python and R tools ran single-threaded, as the authors note, so part of the gap is 16 cores against one. The tools also do not compute the same result: on the validation set TaxaGO reported 143 enriched proteins against 148 for GOATools, 391 for clusterProfiler and 1,846 for topGO. The multi-species gap is also helped by TaxaGO doing all species in one run, which the others cannot.

**Why tier C:** First-party; hardware, Rust version, the CMDBench harness and a benchmark repository are given, but thread counts differ between tools and outputs differ.

## Use it when

- Running GO enrichment over many species at once, or combining them phylogenetically
- Batch enrichment where GOATools or clusterProfiler runtime adds up

## Skip it when

- You need results identical to topGO or clusterProfiler, whose term counts differ widely

## How it is fast

Compiled Rust with the GO DAG in a daggy graph, Fisher and hypergeometric tests from statrs, rayon to run species in parallel, mimalloc, and shared Arc'd compact strings instead of per-thread copies.

## What it costs

- Downloads about 2 GB of assets on first install

## Problems with the evidence

- First-party benchmark
- TaxaGO used all 16 cores; GOATools, clusterProfiler and topGO ran single-threaded
- The compared tools report different numbers of enriched terms

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> On single-species analysis TaxaGO completed the analysis in 0.47 sec, while GOATools, clusterProfiler, and topGO required 5.38, 6.24, and 11.01 sec, indicating that TaxaGO achieved a 11.45×, 13.28×, and 23.42× speedup, respectively. When analyzing 100 species TaxaGO finished in 27.77 s while GOATools, clusterProfiler, and topGO required 10.27, 5.39, and 32.55 min, indicating that TaxaGO achieved a…
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML)

> Implemented in Rust for exceptional speed and scalability, TaxaGO significantly outperforms established tools by up to 70.33× faster and 3.79× reduced memory usage.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML)

> Also, TaxaGO efficiently utilizes all-available CPU cores, running analyses in parallel, whereas the other tools do not support parallel processing out of the box and require careful user implementation.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML)

> All benchmarks were performed using an Intel®(R) Xeon®(R) Gold 6248R CPU @ 3.00GHz with 16 cores and 100GB of memory.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML)

> TaxaGO identified 143 enriched proteins, while topGO, clusterProfiler, and GOATools generated 1 846, 391, and 148 respectively.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML)

> The tool is built using Rust (version 1.83.0) to utilize the efficiency of a compiled programming language alongside Cargo (version 1.83.0), to internally handle most dependencies at compile time.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12581831/fullTextXML)

</details>

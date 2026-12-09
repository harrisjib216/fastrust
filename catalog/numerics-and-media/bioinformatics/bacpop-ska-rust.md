# SKA2 / ska.rust (split k-mer analysis for bacterial outbreak genotyping)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust rewrite of the SKA split k-mer genotyper: 2-4x faster than the C++ SKA1 and 14-20x faster than Snippy-style read mapping on bacterial outbreak data.

| | |
|---|---|
| **Beats** | SKA1 (the authors' earlier C++ split k-mer tool), plus the read-alignment pipelines Snippy 4.6.0 and BWA-MEM + BCFtools, and BactSNP |
| **Claimed result** | Simulated outbreaks: two- to fourfold faster than SKA1, 14- to 20-fold faster than Snippy and BWA + BCFtools, 60-fold faster than BactSNP; 240 assemblies: 56 sec vs snippy 178 min (∼190×) |
| **Workload** | Reference-free SNP genotyping and alignment of simulated S. pneumoniae and M. tuberculosis outbreak clusters from reads, and reference-mapped alignment of 240 S. pneumoniae PMEN1 assemblies for recombination analysis. |
| **Metric** | time (wall time) and peak memory |
| **Hardware** | Intel Xeon Platinum 8360Y |
| **Toolchain** | SKA2 0.3.5, Snippy 4.6.0, BWA-MEM 0.7.17, BCFtools 1.10.2 |
| **Measured** | 2024 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux and macOS (static binaries, cargo, bioconda) |
| **Install** | conda install -c bioconda ska2 (or cargo install ska) |
| **Links** | [repository](https://github.com/bacpop/ska.rust) · [documentation](https://docs.rs/ska) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML) |

## Verdict

In the Genome Research paper, the Rust rewrite SKA2 (version 0.3.5) was two- to fourfold faster than SKA1 on simulated S. pneumoniae and M. tuberculosis outbreaks, with similar memory and smaller output files, measured on one Xeon Platinum 8360Y. Against read-alignment pipelines it was 14- to 20-fold faster than Snippy and BWA + BCFtools and 60-fold faster than BactSNP, and building an alignment from 240 assemblies took 56 sec against 178 min for snippy (about 190x). Those larger ratios compare a k-mer method with full read mapping, which does different work (and SKA misses SNPs closer together than the k-mer length); the like-for-like gain over SKA1 is 2-4x.

**Why tier C:** First-party; CPU, SKA2 version and baseline pipeline versions are stated and commands are in the supplement, but per-tool timings are in a table not quoted here and thread counts are not stated in the text.

## Use it when

- Rapid SNP typing and transmission clustering of closely related bacterial isolates
- Adding new genomes to an existing call set without reanalysing everything

## Skip it when

- Divergent samples or variants closer together than the k-mer length, which split k-mers miss
- You need indels or full variant-caller output

## How it is fast

Encodes split k-mers (k-mers with a variable middle base) as packed integers in merged, sorted per-sample dictionaries built with parallel merge-sort-style append and merge, so cohorts are genotyped without aligning reads.

## What it costs

- All split k-mers are held in memory

## Problems with the evidence

- The 14-60x and 190x ratios compare against full read-mapping pipelines that do more work
- First-party benchmark on simulated outbreaks

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> SKA2 was found to be by far the fastest method: two- to fourfold faster than SKA1, 14- to 20-fold faster than the read-alignment pipelines Snippy and BWA + BCFtools, and 60-fold faster than the hybrid pipeline BactSNP (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML)

> Using 240 genome assemblies as input, SKA2 can rapidly create an input alignment against a reference chromosome (56 sec, 3.6 GB RAM), ∼190× faster than using snippy on all samples (178 min).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML)

> Runtime and memory consumption were measured on an Intel Xeon platinum 8360Y CPU with 10 GB RAM.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML)

> All tests in this paper used version 0.3.5.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML)

> We used the variant-calling pipelines Snippy v4.6.0 (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML)

> We have therefore re-engineered and improved our implementation to develop SKA2, which we designed to be faster, more flexible, and easier to maintain.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11529842/fullTextXML)

</details>

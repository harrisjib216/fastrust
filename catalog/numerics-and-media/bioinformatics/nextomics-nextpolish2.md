# NextPolish2 (repeat-aware polishing of HiFi genome assemblies)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · No open-source license · `Rust` · `GrandOmics Biotechnology Co., Ltd. Public License (non-commercial use only)` · 🟢 active

> Rust HiFi assembly polisher: 1-5x faster than Racon + Merfin on real genomes with far fewer overcorrections and switch errors; non-commercial license.

| | |
|---|---|
| **Beats** | Racon + Merfin (RM), the polishing pipeline used for the CHM13 T2T assembly, on the same Winnowmap2 alignments and 5 CPUs |
| **Claimed result** | Correction step only, 5 CPUs: ∼ 1–5 times faster than Racon + Merfin on real datasets and ∼ 10 times faster on simulated data |
| **Workload** | Polishing hifiasm assemblies of simulated and real A. thaliana (Col-XJTU) and human HG002 and CHM13 genomes with HiFi alignments and short-read k-mer sets. |
| **Metric** | time (wall clock of the correction step) and peak memory |
| **Hardware** | 5 CPUs with 128 GB RAM (A. thaliana) or 256 GB RAM (human) |
| **Toolchain** | Winnowmap2 2.03 for the shared alignments |
| **Measured** | 2024 |
| **Last commit** | 2026-11-06 |
| **Platforms** | Linux (Bioconda) |
| **Install** | conda install bioconda::nextpolish2 |
| **Links** | [repository](https://github.com/Nextomics/NextPolish2) · [documentation](https://doi.org/10.1093/gpbjnl/qzad009) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML) |

## Verdict

In Genomics, Proteomics & Bioinformatics, NextPolish2 corrected assemblies about 1-5 times faster than Racon + Merfin on real A. thaliana and human data and about 10 times faster on simulated data, on machines with 5 CPUs, and used fewer resources. It does not produce the same polish: RM reached marginally higher QV on primary human assemblies, but NextPolish2 introduced far fewer overcorrections and haplotype switch errors. The times count only the correction step, not read mapping, and the predecessor NextPolish was faster than both on the simulated set, so the gain is over RM specifically.

**Why tier C:** First-party; CPU counts, RAM and per-dataset wall times are in a table and results are in the repository, but the CPU model and Rust toolchain are not stated.

## Use it when

- Polishing HiFi or T2T-grade diploid assemblies where haplotype switches must not be introduced

## Skip it when

- Commercial use: the license allows non-business use only
- Maximizing raw QV on a primary assembly, where RM scored marginally higher

## How it is fast

It runs a k-mer score chain over the HiFi alignments for an initial correction and then re-examines only low-quality positions with phased reads and multi-size k-mer sets, rather than re-calling a full consensus with Racon and then filtering every edit with Merfin.

## What it costs

- Needs short-read k-mer datasets (yak) as well as HiFi alignments

## Problems with the evidence

- First-party benchmark
- Times exclude read mapping
- The two pipelines produce different polished assemblies

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> On running time, NextPolish2 achieved error corrections significantly faster than RM ∼ 1–5 times and ∼ 10 times faster for the real and simulated datasets, respectively (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML)

> NextPolish2 requires less computational resource than RM
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML)

> datasets were run on the computer with 5 CPUs and 128 GB RAM of memory, and the
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML)

> NextPolish2 is implemented in Rust.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML)

> when working on the primary assembly, RM produced marginally higher QV scores (63.52 for HG002 and 68.18 for CHM13) than NextPolish2 (62.87 for HG002 and 67.45 for CHM13).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML)

> Only the time for genome correction was counted, and the time for read mapping was not included.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12016036/fullTextXML)

</details>

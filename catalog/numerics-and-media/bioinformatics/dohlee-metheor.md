# Metheor (DNA methylation heterogeneity measures from bisulfite alignments)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Rust DNA methylation heterogeneity calculator: up to 300x faster than the R WSHPackage, and 13.7-175.8x faster single-threaded than WSHPackage on 32 threads.

| | |
|---|---|
| **Beats** | WSHPackage (the R reference implementation of PDR, FDRP, qFDRP, epipolymorphism and entropy, single- and multithreaded) and the original Perl script for MHL |
| **Claimed result** | Up to 300-fold depending on measure and data size; single-threaded Metheor 13.7∼175.8-fold faster than 32-thread WSHPackage (20M simulated RRBS reads); 3∼4-fold when 5% of CpGs are queried; CCLE RRBS, PDR 99.75 seconds per cell line vs an estimated about 5 days for 4-thread WSHPackage |
| **Workload** | Computing PDR, FDRP, qFDRP, epipolymorphism, methylation entropy, MHL and LPMD from RRBS alignments: simulated 1M-20M read sets, an Ewing sarcoma dataset, and 928 CCLE cell lines. |
| **Metric** | time (wall time) |
| **Hardware** | Intel Xeon E7-4850 2.10 GHz, 512 GB RAM |
| **Measured** | 2022 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Linux (conda) |
| **Install** | conda install -c dohlee metheor |
| **Links** | [repository](https://github.com/dohlee/metheor) · [documentation](https://doi.org/10.1371/journal.pcbi.1010946) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML) |

## Verdict

In the PLOS Computational Biology paper, Metheor computes the same heterogeneity measures as the reference implementations (identical PDR, MHL, PM and ME values; highly correlated FDRP/qFDRP, which depend on random read sampling) with speedups of up to 300-fold. Single-threaded Metheor was 13.7- to 175.8-fold faster than WSHPackage running on 32 threads over 20M simulated RRBS reads. Much of the gain is algorithmic (one pass over reads instead of per-CpG index lookups, and reservoir sampling for FDRP/qFDRP), and when only 5% of CpGs are queried, where WSHPackage's per-CpG approach should do best, the gap shrinks to 3-4-fold.

**Why tier C:** First-party, with the CPU, replicate counts and a public simulation repository stated; software versions and exact commands are not in the text and the per-measure timings are in a figure and table.

## Use it when

- Genome-wide heterogeneity measures over many RRBS or WGBS samples
- You need PDR/PM/ME/MHL values identical to the reference implementations

## Skip it when

- You only need a small subset of CpGs, where the advantage drops to 3-4x

## How it is fast

Streams over aligned reads once (read-centric) instead of looking up reads per CpG through the alignment index, and uses reservoir sampling for the pairwise FDRP/qFDRP measures.

## What it costs

- Reads the whole BAM even when only a few CpGs are of interest

## Problems with the evidence

- First-party benchmark; tool versions not stated
- FDRP and qFDRP values are not identical to WSHPackage because both sample reads randomly
- Most of the speedup comes from a different algorithm, not only from the language

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> We observed significant speedups (up to 300-fold depending on measure and data size) for the computation of all DNA methylation heterogeneity measures (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML)

> The running time for the computation of the three measures was measured using 20M simulated RRBS reads, with three replicates using each of 4, 8, 16 and 32 threads for WSHPackage. Surprisingly, we found that Metheor, only with a single thread, showed remarkable performance improvement (13.7∼175.8-fold faster) even compared to WSHPackage using 32 threads (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML)

> However, we observed that Metheor still ran faster than WSHPackage for PDR, FDRP and qFDRP calculation even when only a subset of CpGs are considered (3∼4-fold speedups when 5% of CpGs are considered;
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML)

> All the benchmark experiments were done on a server with Intel(R) Xeon(R) E7–4850 2.10 GHz CPU and 512GB of RAM.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML)

> Specifically, we observed exactly identical results for PDR, MHL, PM and ME levels. For FDRP and qFDRP, values from Metheor and WSHPackage were not exactly the same because these measures depend on random sampling of sequencing reads and it is not possible to reproduce the random sampling process of the reference implementation.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML)

> The computation of PDR, ME, PM and MHL for each cell line took 99.75, 144.52, 97.54 and 182.15 seconds on average, respectively, and the whole pipeline for 928 cell lines did not take more than one and an half hour. Since the running time estimation of four-threaded WSHPackage run for PDR yields about 5 days according to
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML)

> Especially, we could achieve extreme speedup for FDRP and qFDRP calculation using reservoir sampling-based approach (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML)

> This is why the read-centric algorithm used in Metheor empirically runs faster than CpG-centric ones.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10062925/fullTextXML)

</details>

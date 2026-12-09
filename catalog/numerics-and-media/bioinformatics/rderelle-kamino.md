# kamino (alignment-free amino acid phylogenomic alignments from proteomes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust tool that builds phylogenomic amino acid alignments straight from proteomes, orders of magnitude faster than a BUSCO marker pipeline but a different, alignment-free method.

| | |
|---|---|
| **Beats** | A BUSCO marker-gene pipeline (BUSCO to find single-copy markers, then BUSCO_phylogenomics to concatenate alignments), the classical route from proteomes to a phylogenomic supermatrix, with four CPUs; SKA and Mashtree for the genome-based comparison |
| **Claimed result** | Four CPUs each, 120-proteome datasets: one to two orders of magnitude faster than a BUSCO marker pipeline for prokaryotes, two to three orders of magnitude for eukaryotes; comparable to SKA and Mashtree on 730 MTBC isolates |
| **Workload** | Building concatenated amino acid alignments from 120 proteomes per dataset (two prokaryotic, two eukaryotic), plus 730 Mycobacterium tuberculosis complex isolates and 190 mammal proteomes. |
| **Metric** | time (wall-clock) and peak memory |
| **Hardware** | Intel Xeon Platinum 8358 @ 2.60 GHz; four CPUs per tool |
| **Toolchain** | kamino 2.1.1 |
| **Measured** | 2026 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux, macOS (Bioconda or cargo build) |
| **Install** | conda install bioconda::kamino |
| **Links** | [repository](https://github.com/rderelle/kamino) · [documentation](https://github.com/rderelle/kamino) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML) |

## Verdict

The kamino paper (Molecular Biology and Evolution) reports that, on four 120-proteome datasets, kamino was one to two orders of magnitude faster than the BUSCO pipeline for prokaryotes and two to three for eukaryotes, with both on four CPUs. The two produce different alignments: kamino builds k-mer-anchored variable regions without orthology inference and is not claimed to be more accurate, though the trees are broadly similar. The magnitudes appear only in a figure, not as figures in the text. The authors warn that BUSCO's all-vs-one searches parallelize more easily and would gain more from extra CPUs, while kamino gains little beyond four. Against the fast genome-based tools SKA and Mashtree, kamino was only comparable. The headline is a method change measured at four threads.

**Why tier D:** First-party, the CPU is named, and the BUSCO comparison is given only as orders of magnitude, with exact runtimes in a figure table.

## Use it when

- Quick species trees from many proteomes, from within-species to within-phylum scale
- Datasets too large for a BUSCO plus alignment workflow

## Skip it when

- You need explicit orthologs or gene-level alignments, which kamino does not produce
- Deep divergences beyond the family (prokaryote) or phylum (eukaryote) level the authors tested

## How it is fast

It skips orthology inference and sequence alignment: it finds conserved k-mer anchors that flank short variable regions across all proteomes and emits those regions directly as alignment columns.

## What it costs

- Speed and simplicity in exchange for an alignment that is not a classical marker supermatrix

## Problems with the evidence

- First-party benchmark; BUSCO runtimes are given only in a figure
- Both run at four CPUs; BUSCO would gain more from more cores

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> In the MTBC analyses, kamino showed efficiency comparable to that of the fast genome-based programs SKA and Mashtree. Compared with the BUSCO marker-based pipeline across the four 120-proteome datasets, kamino was one to two orders of magnitude faster for the prokaryotic datasets and two to three orders of magnitude faster for the eukaryotic datasets, depending on the size of the BUSCO marker set …
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML)

> Analysis of a dataset of 730 MTBC isolates, containing 129 lineages with at least 2 isolates.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML)

> ), with gene-tree building disabled and a minimum single-copy gene threshold of 85%. Both tools were run using four CPUs, and reported runtimes for BUSCO analyses correspond to their combined wall-clock times.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML)

> ). Runtime and memory measurements were conducted on an Intel Xeon Platinum 8358 CPU @ 2.60 GHz.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML)

> Analyses were performed with kamino v2.1.1 using default parameters unless specified
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML)

> ). This suggests that using many additional CPUs provides limited further speed-up for kamino, and that comparisons with BUSCO-based pipelines should be interpreted with some caution, as all-vs-one approaches can be more easily parallelized and may therefore benefit more from additional CPUs.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML)

> Runtimes are comparable to genome-based alignment-free methods and several orders of magnitude faster than classical marker-based pipelines, with moderate memory requirements.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13650691/fullTextXML)

> Builds an amino acid alignment in a reference-free, alignment-free manner from a set of proteomes. Not ‘better’ than traditional marker-based pipelines, but simpler and much faster to run.
>
> — [github.com/rderelle/kamino/blob/2b62d663b9cbba0f52562ed9e51bb44e8f3…](https://github.com/rderelle/kamino/blob/2b62d663b9cbba0f52562ed9e51bb44e8f32b34a/README.md)

</details>

# Mora (abundance-aware metagenomic read re-assignment for similar strains)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust metagenomic read re-assigner: 19x faster than Pathoscope2 on short reads and over 200x on a mock community at 8 threads, with better strain-level calls.

| | |
|---|---|
| **Beats** | Pathoscope2 (Python) read re-assignment, patched by the authors to run on large inputs (AugPatho2), on the same alignments and 8 threads; Kraken2 and Clark compared on accuracy |
| **Claimed result** | 8 threads, same alignments: over 19 times faster than AugPatho2 on short reads (3 times more RAM); at least four times faster and up to 10 fold less RAM on long reads; more than 200 times faster on the ATCC mock community |
| **Workload** | Re-assigning simulated short and long reads and the ATCC MSA-1003 mock community, aligned by Pufferfish, Bowtie2 or minimap2 to 478-genome and 6,487-genome RefSeq references. |
| **Metric** | time (wall clock) and peak memory |
| **Hardware** | Google Cloud c2-standard-60 VM; 8 threads per tool |
| **Toolchain** | Rust > 1.60.0 |
| **Measured** | 2024 |
| **Last commit** | 2026-06-19 |
| **Platforms** | Linux (build from source) |
| **Install** | cargo build --release (from a clone; install.sh also builds the Snakemake pipeline) |
| **Links** | [repository](https://github.com/AfZheng126/MORA) · [documentation](https://doi.org/10.1186/s12859-024-05768-9) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML) |

## Verdict

In BMC Bioinformatics, with all tools on 8 threads of a c2-standard-60 VM and the same initial alignments, Mora was over 19 times faster than AugPatho2 on short reads (at about 3 times its RAM), at least four times faster with up to 10-fold less RAM on long reads, and more than 200 times faster on the ATCC mock community. Accuracy was close: AugPatho2 had a slight edge on short-read species and genus scores, Mora on strain-level calls. The baseline is a re-assigner the authors had to modify to run at all, and Mora's re-assignment algorithm differs from Pathoscope2's EM; Kraken2 and Clark remain faster end to end because Mora needs an aligner first.

**Why tier C:** First-party; VM type, thread count and data repository are stated, but per-run times are in tables and the Rust toolchain is not given.

## Use it when

- Separating very similar strains after aligning reads to a strain-level reference
- You already have SAM/BAM alignments and want a fast re-assignment step

## Skip it when

- Species- or genus-level profiling, where Kraken2 was faster end to end and more accurate

## How it is fast

Abundances are estimated once (Agamemnon-style) and reads are then placed greedily by priority class, a variant of the weapon-target assignment problem, instead of Pathoscope2's iterative EM over all alignments in Python.

## What it costs

- About 3 times AugPatho2's RAM on short reads

## Problems with the evidence

- First-party benchmark
- The baseline is Pathoscope2 patched by the authors to run on large data
- Times exclude the initial alignment that Mora requires

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> , Mora was over 19 times faster than AugPatho2, while only having a 3 times increase in RAM usage.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML)

> shows that Mora performs at least four times faster and uses up to 10 fold less RAM compared to AugPatho2 on long reads.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML)

> , Mora is more than 200 times faster than AugPatho2 while using around 10 times less RAM.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML)

> All algorithms were run with 8 threads on a Google cloud virtual machine instance of type c2-standard-60
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML)

> Both Mora and AugPatho2 were able to improve the scores of the initial aligner, though AugPatho2 appears to have a slight systematic edge
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML)

> Though the speed of the full pipeline is slower than Kraken2 and Clark and has lower scores at the species and genus level, it makes up for it this with higher F1 scores at the strain level on all types of reads, especially on reads from similar strains.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML)

> The software requires Rust >1.60.0 and has been tested on Linux environments.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11035124/fullTextXML)

</details>

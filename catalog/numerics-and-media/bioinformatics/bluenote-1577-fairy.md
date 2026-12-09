# fairy (alignment-free multi-sample contig coverage for metagenomic binning)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> k-mer-sketch replacement for read alignment when computing contig coverage for binning; more than 250x faster than BWA in multi-sample mode with comparable bins.

| | |
|---|---|
| **Beats** | Read alignment with BWA-MEM (short reads) or minimap2 (long reads), then CoverM / jgi_summarize_bam_contig_depths for MetaBAT2-style depth tables |
| **Claimed result** | More than 250x faster than BWA for multi-sample coverage; 2–3 orders of magnitude faster than alignment; README: 100x-1000x faster than read alignment (e.g. BWA) |
| **Workload** | Computing per-contig coverage of 1 to 9 human gut short-read samples against each sample's assembly in all-to-all (multi-sample) mode, 40 threads, followed by MetaBAT2 and other binners |
| **Metric** | wall time; bin completeness and contamination vs BWA |
| **Hardware** | 40 threads (CPU not stated) |
| **Measured** | 2024 |
| **Last commit** | 2026-05-08 |
| **Platforms** | Linux and macOS (Bioconda or source; needs a C compiler, make and cmake to build) |
| **Install** | mamba install -c bioconda fairy |
| **Links** | [repository](https://github.com/bluenote-1577/fairy) · [documentation](https://doi.org/10.1186/s40168-024-01861-6) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML) |

## Verdict

In the peer-reviewed Microbiome paper, fairy computed multi-sample coverage more than 250x faster than BWA alignment (40 threads, up to 9 gut samples all-to-all), and multi-sample binning with its coverages recovered comparable bins to BWA on short-read and nanopore metagenomes. The speedup is algorithmic (k-mer sketching replaces alignment), the coverages are approximate, and the authors state it is noticeably worse than alignment for single-sample binning and markedly worse with PacBio HiFi reads.

**Why tier C:** First-party but peer-reviewed (Microbiome 2024) with public code and accession lists; timings are in figures, thread count is stated but the CPU and rustc version are not.

## Use it when

- You bin metagenomes with many samples and computing the all-to-all coverage matrix with BWA or minimap2 dominates run time
- Your reads are short-read or nanopore

## Skip it when

- Single-sample binning, where its bins are noticeably worse than with BWA coverage
- PacBio HiFi reads or strain-resolved assemblies, per the README and paper

## How it is fast

Built on the sylph profiler: reads and contigs are FracMinHash-sketched (about 1 in 50 k-mers kept) and coverage is estimated from k-mer containment, so no read is ever aligned; read redundancy means sparse sampling still gives usable coverage.

## What it costs

- Gives coverage estimates only, not alignments usable for anything else

## Problems with the evidence

- Coverage is approximate; compared to alignment, not identical
- Speed numbers are read off figures in a first-party paper; CPU not stated
- Results are from 2024 (paper); the tool has had releases since

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> This is due to the redundancy of k-mers within the reads, allowing fairy to be 2–3 orders of magnitude faster than alignment.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML)

> 250 × faster than BWA for multi-sample coverage
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML)

> Wall time with 40 threads for fairy vs BWA on 1, 3, 5, 7, and 9 gut samples in all-to-all mode (multi-sample) and single-sample mode
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML)

> Caveat 1: fairy is not as good as alignment for single-sample binning
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML)

> However, fairy’s results are markedly worse than minimap2 when using PacBio HiFi reads.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML)

> using the FracMinHash [ 25 ] method to sample approximately 1/50 k-mers
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11323348/fullTextXML)

> * Calculate coverage 100x-1000x faster than read alignment (e.g. BWA)
>
> — [github.com/bluenote-1577/fairy/blob/f80a9aa509ee772316871e8c6153d77…](https://github.com/bluenote-1577/fairy/blob/f80a9aa509ee772316871e8c6153d77e41543444/README.md)

</details>

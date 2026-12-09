# salmon 2 (Rust rewrite of the salmon quantifier) as a read-assignment backend for metagenomic functional profiling

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (1.x was C++)` · `BSD-3-Clause` · 🟢 active

> salmon 2 (Rust) assigned metagenomic reads to marker genes 2.1-3.4x faster than Bowtie2 and 35x faster than Diamond at similar accuracy, a gain from pseudo-alignment rather than the Rust rewrite.

| | |
|---|---|
| **Beats** | Bowtie2 alignment as configured by HUMAnN (--very-sensitive) and Meteor2 (--sensitive), and HUMAnN's Diamond 2.2.2 blastx translated search, all mapping reads to the same CDS catalog with four threads |
| **Claimed result** | Median read-assignment time across CAMI samples: Salmon 2.45 min, Bowtie2 (Meteor2 config) 5.16 min, Bowtie2 (HUMAnN config) 9 min, Diamond blastx 91.92 min; median within-sample fold improvement 2.14×, 3.42× and 34.58×; peak memory 1.06 GB vs 1.07-1.13 GB (Bowtie2) and 12.8 GB (Diamond) |
| **Workload** | Assigning reads from the CAMI I low, medium and high complexity and CAMI II marine synthetic metagenomes to a CDS catalog built from each data set's reference genomes; pseudo-alignment (Salmon) versus alignment (Bowtie2) versus translated search (Diamond). |
| **Metric** | time (median runtime per sample) and peak memory |
| **Hardware** | osx-arm64 (Apple Silicon Mac, model not stated); four threads per job, three jobs at a time |
| **OS** | macOS |
| **Toolchain** | Salmon 2.3.1, Diamond 2.2.2, Sylph 0.9.0, Leviathan 2026.7.16 |
| **Measured** | 2026 |
| **Last commit** | 2026-11-19 |
| **Platforms** | Linux, macOS (single portable binary; Bioconda, Homebrew, Docker) |
| **Install** | conda install -c bioconda salmon (or brew install salmon) |
| **Links** | [repository](https://github.com/COMBINE-lab/salmon) · [documentation](https://doi.org/10.1128/msystems.00970-26) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13776715/fullTextXML) |

## Verdict

The Leviathan paper (mSystems) isolates read assignment, the bottleneck of functional profiling, and maps CAMI I and II reads to a shared CDS catalog. Salmon 2.3.1 had a median runtime of 2.45 min against 5.16 min for Bowtie2 in Meteor2's settings and 9 min in HUMAnN's, at similar memory (about 1.1 GB) and similar DNA-space accuracy. Diamond blastx took 91.92 min and 12.8 GB. The within-sample median gains were 2.14x, 3.42x and 34.58x. The authors are independent of salmon but chose it as Leviathan's backend. The gain comes from pseudo-alignment versus full alignment and protein-space search, not from salmon's 2.0 rewrite in Rust: no runtime comparison with C++ salmon 1.x is published (the 2.0 release notes give only accuracy parity). The runs were also on a Mac with three jobs sharing it. Real for the workflow, but not evidence that the Rust rewrite is faster.

**Why tier B:** Measured by the Leviathan developers rather than the salmon authors, with versions and thread counts stated, but on an unspecified Apple Silicon Mac running three jobs at once.

## Use it when

- Profiling metagenomes or metatranscriptomes against a gene or CDS catalog, where DNA-space accuracy is enough
- RNA-seq transcript quantification, its primary use

## Skip it when

- You need translated (protein-space) search to catch divergent homologs, which Diamond provides
- You need base-level alignments (BAM with CIGARs) for variant calling

## How it is fast

Pseudo-alignment (or selective alignment) on an sshash k-mer index resolves reads to compatible targets without full positional alignment, then an EM over equivalence classes resolves multi-mapping reads, so it avoids Bowtie2's per-read dynamic-programming alignment and Diamond's six-frame translated search.

## What it costs

- salmon 2 changed the index format and removed alevin; indexes must be rebuilt

## Problems with the evidence

- No published speed comparison between salmon 2 (Rust) and salmon 1.x (C++)
- Benchmark run on a Mac with three jobs sharing the machine

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> The three DNA-space backends Salmon, Bowtie2-HUMAnN, and Bowtie2-Meteor2 completed read assignment with a median runtime of 2.45, 9, and 5.16 min using peak memory usage of 1.06, 1.07, and 1.13 GB, respectively, while Diamond blastx (HUMAnN config) required a median of 91.92 min and 12.8 GB (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13776715/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13776715/fullTextXML)

> ). Salmon was faster than both Bowtie2-HUMAnN configuration (--very-sensitive) and Bowtie2-Meteor2 configuration (--sensitive), as well as the Diamond blastx HUMAnN configuration by a median fold improvement of 3.42×, 2.14×, and 34.58×, respectively.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13776715/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13776715/fullTextXML)

> However, with comparable accuracy and equivalent peak memory usage, pseudo-alignment methods had a 2.1- to 3.4-fold lower runtime.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13776715/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13776715/fullTextXML)

> Benchmarking and analysis were performed on osx-arm64 architecture using four threads running three jobs simultaneously for Leviathan, Salmon, Bowtie2, and Diamond. The following versions were used for all benchmarking: Sylph v0.9.0, Salmon v2.3.1, Diamond v2.2.2
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13776715/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13776715/fullTextXML)

> Both taxonomic and functional profiling backends (i.e., Sylph and Salmon) are implemented in Rust for ultra-fast performance.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13776715/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13776715/fullTextXML)

> **This is salmon 2.0 — a from-scratch Rust rewrite of salmon.**
>
> — [github.com/COMBINE-lab/salmon/blob/d71d1331371d29073006220369cbc48f…](https://github.com/COMBINE-lab/salmon/blob/d71d1331371d29073006220369cbc48ff1802040/README.md)

> selective-alignment quantification reproduces C++ salmon to per-transcript Pearson ≈ 0.999, index construction is faster, and peak memory is lower.
>
> — [github.com/COMBINE-lab/salmon/blob/d71d1331371d29073006220369cbc48f…](https://github.com/COMBINE-lab/salmon/blob/d71d1331371d29073006220369cbc48ff1802040/docs/release-notes-2.0.0.md)

</details>

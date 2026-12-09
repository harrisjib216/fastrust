# fastVEP (Rust reimplementation of the Ensembl Variant Effect Predictor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust reimplementation of Ensembl VEP: 22-24x faster single-threaded on a whole genome per its preprint; the README's 154x uses VEP's slower --gff mode.

| | |
|---|---|
| **Beats** | Ensembl VEP (Perl), the community-standard variant annotator: release 115.1 in the preprint, 116.3 in --gff mode in the README, both single-threaded |
| **Claimed result** | Preprint, single thread, HG002 WGS: 22-24x faster than Ensembl VEP v115.1 (about 77 minutes); README (Apple M4, VEP 116.3 --gff): 42.2s vs 6,516s consequence-only (154×); at 1,000 variants VEP is faster (fastVEP 0.88s vs VEP 0.64s, 0.7×) |
| **Workload** | Consequence (and HGVS) annotation of the GIAB HG002 whole genome (4.05 million variants) against the Ensembl GRCh38 gene model, single-threaded; chr22 subsets for scaling. |
| **Metric** | time (wall clock) and peak memory |
| **Hardware** | Apple M4 (10 cores) laptop for the README numbers; preprint machine not given in the abstract |
| **OS** | macOS 26.5.1 (README) |
| **Toolchain** | fastVEP 0.5.0 release build with LTO (README); Ensembl VEP 116.3 in Docker |
| **Measured** | 2026-11-07 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS (single static binary; hosted web server) |
| **Install** | cargo install --path crates/fastvep-cli (from a clone) |
| **Links** | [repository](https://github.com/Huang-lab/fastVEP) · [documentation](https://doi.org/10.64898/2026.04.14.718452) · [benchmark](https://github.com/Huang-lab/fastVEP/blob/62146b0b92b91c57d65d5b6a5c566154c3a817f9/README.md) |

## Verdict

The bioRxiv preprint reports fastVEP 22-24x faster than single-threaded Ensembl VEP 115.1 on the GIAB HG002 genome (VEP about 77 minutes), with all 23 compared annotation fields matching on 2,340 transcript-allele pairs. The pinned README now claims 154x (42.2 s vs 6,516 s), but that run drives VEP in --gff mode against a tabix-indexed GFF3, which is slower than VEP's usual offline cache (109 vs 77 minutes for the same genome), so the bigger number is partly a slower baseline. VEP is also faster below a few thousand variants (0.64 vs 0.88 s at 1,000 variants), because fastVEP loads its whole transcript cache on every run, and fastVEP needs about 2.6 GiB against VEP's 0.94 GiB. For whole genomes the 22x preprint figure is the fairer one.

**Why tier C:** First-party; the README pins machine, build, commands and raw results in the repository, but the preprint is not peer reviewed and the README's VEP configuration (--gff in Docker) is not VEP's fastest mode.

## Use it when

- Annotating whole genomes or large cohorts where VEP takes hours
- You want a single static binary with VEP-compatible CSQ fields

## Skip it when

- Small VCFs (about 1,000 variants or fewer), where VEP was faster
- You rely on VEP plugins or exact VEP release behaviour not yet ported

## How it is fast

The gene model is compiled once into a binary transcript cache that is loaded whole into memory, consequences are computed in compiled Rust with rayon over variants, and supplementary sources use a compressed binary format with an LRU block cache instead of VEP's Perl objects and tabix lookups.

## What it costs

- About 2.6 GiB peak memory for the human gene model against VEP's 0.94 GiB

## Problems with the evidence

- First-party; the preprint was not peer reviewed
- README comparison runs VEP in --gff mode, not with its usual offline cache
- README numbers are from a laptop the authors call noisy

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> fastVEP annotates the complete GIAB HG002 clinical whole-genome sequencing benchmark (4.05 million high-confidence variants) against the full Ensembl GRCh38 gene model (508,530 transcripts) in 86 seconds.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1214668…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1214668%20AND%20SRC:PPR&format=json&resultType=core)

> In single-threaded head-to-head runs on the same whole genome, fastVEP is 22-24x faster than Ensembl VEP v115.1, which needs approximately 77 minutes for the equivalent consequence-only run.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1214668…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1214668%20AND%20SRC:PPR&format=json&resultType=core)

> Accuracy was checked field by field against Ensembl VEP release 115.1: all 23 compared annotation fields matched on 2,340 shared transcript-allele pairs.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1214668…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1214668%20AND%20SRC:PPR&format=json&resultType=core)

> fastVEP's numbers below were measured on 2026-11-07 on an Apple M4 (10 cores, 4 performance and 6 efficiency, ARM64, macOS 26.5.1), with the release build (LTO) of 0.5.0.
>
> — [github.com/Huang-lab/fastVEP/blob/62146b0b92b91c57d65d5b6a5c566154c…](https://github.com/Huang-lab/fastVEP/blob/62146b0b92b91c57d65d5b6a5c566154c3a817f9/README.md)

> fastVEP uses its binary transcript cache; Ensembl VEP runs via Docker (`ensemblorg/ensembl-vep:release_116.3`, pinned by its digest) in `--gff` mode against a bgzip+tabix-indexed GFF3.
>
> — [github.com/Huang-lab/fastVEP/blob/62146b0b92b91c57d65d5b6a5c566154c…](https://github.com/Huang-lab/fastVEP/blob/62146b0b92b91c57d65d5b6a5c566154c3a817f9/README.md)

> | Consequence only | 42.2s | 6,516s (~109 min) | **154×** |
>
> — [github.com/Huang-lab/fastVEP/blob/62146b0b92b91c57d65d5b6a5c566154c…](https://github.com/Huang-lab/fastVEP/blob/62146b0b92b91c57d65d5b6a5c566154c3a817f9/README.md)

> | 1,000 | 0.88s | 0.64s | 0.7× (VEP faster) |
>
> — [github.com/Huang-lab/fastVEP/blob/62146b0b92b91c57d65d5b6a5c566154c…](https://github.com/Huang-lab/fastVEP/blob/62146b0b92b91c57d65d5b6a5c566154c3a817f9/README.md)

> | Peak memory (100K variants) | 0.94 GiB (the peak of the VEP process) | 2.6 GiB (the whole gene model, with its sequences, is in memory) |
>
> — [github.com/Huang-lab/fastVEP/blob/62146b0b92b91c57d65d5b6a5c566154c…](https://github.com/Huang-lab/fastVEP/blob/62146b0b92b91c57d65d5b6a5c566154c3a817f9/README.md)

</details>

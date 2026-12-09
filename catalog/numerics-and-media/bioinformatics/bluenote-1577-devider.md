# devider (long-read haplotype reconstruction of diverse strains)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust long-read strain haplotyper: 23 s per sample vs 370-820 s for RVHaplo, HaploDMF and CliqueSNV at 10 threads, though the C++ iGDA was faster.

| | |
|---|---|
| **Beats** | HaploDMF and RVHaplo (Python), the long-read viral haplotypers it is most often compared with; iGDA (C++) and CliqueSNV (Java) also timed, all with 10 threads |
| **Claimed result** | 10 threads, simulated HIV-1 mixtures: devider 23 sec on average vs RVHaplo 370, HaploDMF 790 and CliqueSNV 820 sec; more than 13 times faster than HaploDMF with less than a tenth of its memory on the 9000 bp set; iGDA faster at 5 sec |
| **Workload** | Phasing simulated nanopore reads from 2 to 30 HIV-1 strains (95% and 98% read accuracy, 3,000 and 9,000 bp mean length) plus real AMR-gene and 16S samples. |
| **Metric** | time (wall clock) and peak memory |
| **Toolchain** | iGDA 1.0.1, CliqueSNV 2.0.3, RVHaplo 2, HaploDMF (May 2022) |
| **Measured** | 2025 |
| **Last commit** | 2026-09-18 |
| **Platforms** | Linux and macOS (Bioconda, cargo) |
| **Install** | mamba install -c bioconda devider |
| **Links** | [repository](https://github.com/bluenote-1577/devider) · [documentation](https://doi.org/10.1101/gr.280510.125) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12642997/fullTextXML) |

## Verdict

In Genome Research, with every method on 10 threads, devider averaged 23 s per sample (including lofreq variant calling) against 370 s for RVHaplo, 790 s for HaploDMF and 820 s for CliqueSNV, and was 'more than 13 times faster' than HaploDMF with under a tenth of its memory on the 9 kb 95%-accuracy set, at similar or better accuracy. But the C++ tool iGDA was faster still (5 s on average), so devider is fast for its class rather than the fastest; its advantage over the Python and Java haplotypers comes largely from a different algorithm (SNP-encoded positional de Bruijn graphs).

**Why tier C:** First-party; versions of the compared tools, thread counts and a test repository are public, but the machine and Rust toolchain are not stated.

## Use it when

- Recovering many similar haplotypes (viral quasispecies, AMR genes, 16S) from long reads at high depth
- You need abundances, which iGDA does not report

## Skip it when

- Raw speed is all that matters: iGDA was faster on the same benchmark

## How it is fast

Reads are encoded as strings of SNP alleles and assembled with a positional de Bruijn graph, so the work scales with the number of SNPs and reads rather than with all-pairs read comparisons or matrix factorization; it uses rust-htslib and rust-bio for I/O.

## What it costs

- Slightly lower fraction recovered than HaploDMF on some datasets

## Problems with the evidence

- First-party benchmark; hardware not stated
- devider's times include lofreq variant calling
- The speedup over Python tools comes mostly from the algorithm

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> model. We ran all the methods with 10 threads.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12642997/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12642997/fullTextXML)

> On the 95% accuracy, 9000 bp data set (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12642997/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12642997/fullTextXML)

> However, devider was more than 13 times faster and took less than 10 times less memory than HaploDMF on average.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12642997/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12642997/fullTextXML)

> devider and iGDA stood out in terms of efficiency compared with the other methods. iGDA and devider took 5 and 23 sec on average, respectively, and <0.5 GB of RAM. Note that we included lofreq's runtime and memory usage in devider's results. RVHaplo took 370 sec, HaploDMF took 790, and CliqueSNV 820 sec on average.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12642997/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12642997/fullTextXML)

> devider is implemented in Rust and uses rust-htslib (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12642997/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12642997/fullTextXML)

</details>

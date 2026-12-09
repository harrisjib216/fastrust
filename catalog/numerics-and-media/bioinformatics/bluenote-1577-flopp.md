# flopp (polyploid haplotype phasing from long reads)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `No license file in the repository` · 🟡 stale

> Rust polyploid long-read phaser: 3-30x faster than H-PoPG single-threaded and about 11x faster than WhatsHap polyphase on a real potato chromosome at 10 threads.

| | |
|---|---|
| **Beats** | H-PoPG (Java, the genotype-constrained H-PoP phaser) and WhatsHap polyphase |
| **Claimed result** | Simulated data, single thread: at least 3 times and up to 30 times faster than H-PoPG (6x ploidy); real nanopore potato chr2: flopp 1050 seconds (10 threads) vs WhatsHap polyphase 11,492 seconds (10 threads) and H-PoPG 8321 seconds (about 11x and 8x, derived from page data) |
| **Workload** | Phasing simulated 3x-6x ploidy PacBio and nanopore reads on a potato contig, and real nanopore reads from an autotetraploid potato on a 46 Mb chromosome, from a VCF and a BAM. |
| **Metric** | time (wall time) |
| **Measured** | 2021 |
| **Last commit** | 2023-11-03 |
| **Platforms** | Linux and macOS (bioconda, cargo build) |
| **Install** | conda install -c bioconda flopp |
| **Links** | [repository](https://github.com/bluenote-1577/flopp) · [documentation](https://doi.org/10.1089/cmb.2021.0436) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML) |

## Verdict

In the Journal of Computational Biology paper, single-threaded flopp is at least 3 times and up to 30 times faster than H-PoPG on simulated long-read data (30x at 6x ploidy), with 1.5-2x lower switch error on simulated PacBio reads, though H-PoPG gives better global phasing at low coverage. On a real nanopore potato chromosome (46 Mb) flopp took 1050 seconds on 10 threads against 11,492 seconds for WhatsHap polyphase on the same 10 threads (about 11x, derived from page data) and 8321 seconds for H-PoPG. The simulated runtimes are only plotted.

**Why tier C:** First-party (flopp's author); simulation and test scripts are public, but hardware and tool versions are not stated and the simulated runtimes are only in a figure.

## Use it when

- Phasing autopolyploid genomes (3x-6x) from PacBio or nanopore reads
- Accurate local haplotype blocks matter more than one global phasing

## Skip it when

- Low-coverage data where a global phasing matters: H-PoPG's global optimization did better there
- Diploid samples, where WhatsHap or HiPhase are the standard

## How it is fast

Splits the genome into chunks, clusters reads within each chunk independently (parallel across threads, with a linear speedup in the clustering step), then links the local haplotypes, instead of optimizing one global objective.

## What it costs

- No license file, which restricts reuse of the code

## Problems with the evidence

- First-party benchmark with no hardware or version details
- The real-data H-PoPG comparison runs flopp on 10 threads

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> . We show that flopp compares favorably with state-of-the-art algorithms—up to 30 times faster with 2 times fewer switch errors on 6 × ploidy simulated data.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML)

> shows that flopp is at least 3 times faster than H-PoPG and up to 30 times faster than H-PoPG for 6 × ploidy on a
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML)

> flopp only took 1050 seconds to complete on 10 threads. The WHP took 11,492 seconds on the same dataset, and H-PoPG took 8321 seconds.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML)

> the runtime of WHP was much more reasonable at 11,492 seconds with 10 threads despite a much larger dataset
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML)

> flopp's SWER is consistently 1.5–2 times lower than H-PoPG for the simulated PacBio reads. On the low coverage datasets, H-PoPG's global optimization strategy leads to a better global phasing than flopp's local methodology.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML)

> . The local clustering step sees a linear speedup from multi-threading. For most datasets, we get a 3–4 times speedup with 10 threads.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8892958/fullTextXML)

> flopp is extremely fast, multithreaded, and written entirely in the rust programming language. flopp offers an order of magnitude speedup and better accuracies compared to other polyploid haplotype phasing algorithms.
>
> — [github.com/bluenote-1577/flopp/blob/e3f281875173515a17b85611fc74a1a…](https://github.com/bluenote-1577/flopp/blob/e3f281875173515a17b85611fc74a1ae598c120d/README.md)

</details>

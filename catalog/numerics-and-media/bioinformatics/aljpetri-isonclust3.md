# isONclust3 (de novo clustering of long transcriptome reads into gene families)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Rust successor to the Python isONclust: single-threaded, 10-100x faster than isONclust and other long-read clusterers, and the only one to finish a 37M-read Revio set.

| | |
|---|---|
| **Beats** | isONclust (Python), the original tool it replaces; also isONclust2 (C++ prototype), RATTLE and GeLuster |
| **Claimed result** | 10–100 times faster than isONclust, RATTLE and GeLuster on large datasets (all on one core); 5–20 times faster than those tools on eight cores while isONclust3 uses one |
| **Workload** | Clustering eight PacBio and ONT cDNA datasets (0.5 to 37 million reads, including HG002 Revio) into gene families, with a 120 h and 256 GB limit. |
| **Metric** | time (wall clock) and peak memory |
| **Hardware** | Two 10-core Intel Xeon V4 CPUs per node, 128 or 256 GB RAM |
| **OS** | CentOS 7 |
| **Measured** | 2025 |
| **Last commit** | 2025-12-15 |
| **Platforms** | Linux and macOS (cargo) |
| **Install** | cargo install isONclust3 |
| **Links** | [repository](https://github.com/aljpetri/isONclust3) · [documentation](https://doi.org/10.1093/bioinformatics/btaf207) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML) |

## Verdict

In Bioinformatics, single-threaded isONclust3 had the lowest runtime on every dataset and was 10-100x faster than isONclust, RATTLE and GeLuster run on one core each. With the other tools given eight cores against isONclust3's one, it was still 5-20x faster on large datasets such as ALZ, and it was the only tool that could cluster the 37-million-read HG002 Revio set within 256 GB. Clustering quality was equal or slightly better. The speedup comes mostly from a new algorithm (dynamic minimizer cluster representations, no pairwise alignment) rather than the language. The C++ isONclust2 is about as fast on ONT data but uses far more memory.

**Why tier C:** First-party; the CPU type, OS, core counts and time limits are stated and the code is public, but per-dataset runtimes are only in figures and the Rust toolchain is not given.

## Use it when

- Clustering large Iso-Seq or ONT cDNA runs into gene families before isONcorrect/isONform or de novo transcript analysis
- isONclust or RATTLE run out of time or memory

## Skip it when

- You need multithreading: isONclust3 is single-threaded

## How it is fast

Each cluster is represented by a growing set of high-confidence minimizers (weighted by base qualities) instead of one representative read, so reads are assigned by seed lookup with no pairwise alignment; an iterative merge step fixes over-splitting.

## What it costs

- All reads are held in RAM
- Similar or slightly more memory than GeLuster on most datasets

## Problems with the evidence

- First-party benchmark; per-dataset times are in figures only
- Speed comes mainly from a new algorithm, not from reimplementing isONclust
- The isONclust2 C++ prototype is comparable in runtime on ONT data

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> We show that isONclust3 yields results with higher or comparable quality to state-of-the-art algorithms but is 10–100 times faster on large datasets.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML)

> We ran isONclust3 with one core and all other algorithms with one and eight cores.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML)

> IsONclust3 consistently has the lowest runtime and is 10 to 100 times faster than isONclust, RATTLE, and GeLuster on individual datasets.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML)

> When the other algorithms are run with eight cores, isONclust3 is still 5–20 times faster for larger, challenging datasets such as ALZ.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML)

> IsONclust2 is comparable to the runtime of isONclust3 on the ONT datasets, but its memory usage exceeded the memory usage of any other tool we benchmarked.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML)

> We used a CentOS 7, with two 10-core Intel Xeon V4 CPUs each.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML)

> The isONclust3 algorithm is written in the Rust programming language and is available via
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12057813/fullTextXML)

</details>

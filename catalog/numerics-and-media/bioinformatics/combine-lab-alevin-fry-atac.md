# alevin-fry-atac (single-cell ATAC-seq mapping and fragment processing with piscem + alevin-fry)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust and C++ (piscem mapper)` · `BSD-3-Clause` · 🟢 active

> piscem pseudoalignment plus alevin-fry's Rust ATAC processing: 2.8x faster than Chromap at 32 threads with a third of the memory, but slower at 4-8 threads.

| | |
|---|---|
| **Beats** | Chromap (C++), the fastest established scATAC-seq mapper, with --preset atac at the same thread counts; Cell Ranger ATAC also timed |
| **Claimed result** | 32 threads: 2.8 times faster than Chromap (9.80 vs 27.45 min, Human 10K PBMC; 7.91 vs 21.85 min, Mouse 8K Cortex) using only 33% of its memory; Chromap faster at 4 or 8 threads |
| **Workload** | Mapping and processing 10x single-cell ATAC-seq reads (Human 10K PBMC, Mouse 8K Cortex) to deduplicated fragment files, 4 to 32 threads. |
| **Metric** | time (wall clock) and peak memory |
| **Measured** | 2025 |
| **Last commit** | 2026-10-25 |
| **Platforms** | Linux and macOS (Bioconda, cargo) |
| **Install** | conda install -c bioconda simpleaf (runs piscem and alevin-fry atac) |
| **Links** | [repository](https://github.com/COMBINE-lab/alevin-fry) · [documentation](https://doi.org/10.1093/bioinformatics/btaf234) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML) |

## Verdict

In Bioinformatics, alevin-fry-atac was 2.8 times faster than Chromap at 32 threads (9.80 vs 27.45 min on Human 10K PBMC, 7.91 vs 21.85 min on Mouse 8K Cortex) and used about a third of the memory. But the authors also report that Chromap was faster at 4 or 8 threads, with alevin-fry-atac pulling ahead only from 12 threads. Its pseudoalignment was also slightly less accurate than Chromap and Bowtie2 on simulated reads, although downstream peaks and clusters agreed closely. The headline holds only on a many-core node. The mapping step lives in piscem, which is largely C++, so the gain is not all Rust's.

**Why tier C:** First-party; versions, parameters and paper scripts are public, but the machine is not described in the text and the per-thread scaling is only in a figure.

## Use it when

- Large scATAC-seq runs on a many-core node, where it beats Chromap on time and memory
- Memory is limited: it needs about a third of Chromap's RAM

## Skip it when

- Laptops or small allocations (4-8 threads), where Chromap was faster
- Read-level mapping accuracy matters more than throughput

## How it is fast

Reads are pseudoaligned against a compacted de Bruijn graph index with 'virtual colors' that localize k-mers on the genome, a shared unitig cache skips most index lookups, and alevin-fry does barcode correction, deduplication and sorting with a parallel external-memory sort over a compact binary RAD file.

## What it costs

- Pseudoalignment is slightly less accurate than Chromap's alignment on simulated reads

## Problems with the evidence

- First-party benchmark; machine not stated
- The win reverses below about 12 threads
- Mapping is done by piscem (largely C++), so the speed is not all from Rust

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> is highly scalable and, when using 32 threads, is 2.8 times faster than
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML)

> (the second fastest approach) while using only 33% of the memory required by
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML)

> when using 4 or 8 threads. However, starting at 12 threads,
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML)

> , becoming substantially faster at 32 threads, taking only 9.80 and 7.91 minutes for the
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML)

> takes 27.45 and 21.85 minutes.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML)

> shows slightly lower accuracy across all the evaluated read lengths.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML)

> Alevin-fry-atac is written in Rust and C++17, and is freely-available under a BSD 3-clause license.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML)

> The code is written in [Rust](https://www.rust-lang.org) and C++.
>
> — [github.com/COMBINE-lab/alevin-fry-atac/blob/52fe142f453b62a27842db3…](https://github.com/COMBINE-lab/alevin-fry-atac/blob/52fe142f453b62a27842db3dd1aea6ee8a4e2067/README.md)

> Comparing the time taken and maximum resident memory consumed by alevin-fry-atac (solid) and Chromap (dotted) for the Human 10K PBMC dataset across the different threads.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261413/fullTextXML)

</details>

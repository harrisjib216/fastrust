# mgikit (demultiplexing MGI FASTQ files)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Academic Free License 3.0 for non-commercial use; commercial use by agreement` · 🟢 active

> Rust demultiplexer for MGI FASTQ: 1.2-2.6x faster than MGI's splitBarcode single-threaded, with identical sample assignment and less memory.

| | |
|---|---|
| **Beats** | splitBarcode 2.0.0, MGI's official demultiplexer and the only other tool that reads MGI FASTQ barcodes as they come off the sequencer |
| **Claimed result** | Single thread: between 1.2 and 2.6 times faster than splitBarcode across all datasets; peak memory 14 GB vs 17.8 GB |
| **Workload** | Demultiplexing gzip-compressed MGI paired-end and single-end FASTQ runs (several datasets of different sizes) by sample index with a Hamming-distance threshold, writing per-sample FASTQ files and reports. |
| **Metric** | time (minutes) and peak memory |
| **Hardware** | Intel 2.80 GHz machine, 32 GB RAM |
| **OS** | Linux |
| **Toolchain** | mgikit 0.1.3, splitBarcode 2.0.0 |
| **Measured** | 2024 |
| **Last commit** | 2026-11-04 |
| **Platforms** | Linux (precompiled static binaries, or build with cargo) |
| **Install** | Download a static binary from the repository's bins directory, or cargo build --release |
| **Links** | [repository](https://github.com/sagc-bioinformatics/mgikit) · [documentation](https://sagc-bioinformatics.github.io/mgikit/) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML) |

## Verdict

The Bioinformatics application note times mgikit 0.1.3 against splitBarcode 2.0.0, both on a single thread: mgikit was 1.2 to 2.6 times faster on every dataset tested, with peak memory of 14 GB against 17.8 GB, and assigned reads to samples exactly as splitBarcode did (it also keeps input read order and UMIs, which splitBarcode does not). The gain is modest, and the benchmarked version predates mgikit's multithreading (added after 0.1.6).

**Why tier C:** First-party, single-threaded comparison with both tool versions and a loosely described machine (an Intel 2.80 GHz Linux box); per-dataset timings are in a table.

## Use it when

- Demultiplexing MGI/DNBSEQ runs, especially with UMIs or mixed libraries
- You want Illumina-style read headers and file names from MGI data

## Skip it when

- Commercial use without a licence agreement
- Illumina BCL data, where bcl-convert or bcl2fastq are the standard

## How it is fast

Precomputes every index variant within the allowed Hamming distance into a lookup table, so each read's barcode is assigned with a hash lookup instead of comparing it against every sample.

## What it costs

- Non-commercial licence

## Problems with the evidence

- Modest, first-party, single-threaded numbers from version 0.1.3; later versions are multithreaded but not re-benchmarked in the paper

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> (V0.1.3) against splitBarcode (V2.0.0) as they are the only tools that can be used for the same datasets in real scenarios and without reformatting datasets.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML)

> was between 1.2 and 2.6 times faster than splitBarcode for all tested datasets as shown in
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML)

> . Tests were done using a single thread on an Intel 2.80 GHz machine with 32 GB RAM and a Linux system. During this evaluation, the peak of memory utilization by
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML)

> was 14 GB compared to 17.8 GB by splitBarcode.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML)

> assigns sample reads exactly the same as splitBarcode output (Tested on DS03 and DS04 in
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML)

> Multi-threading is implemented in mgikit in all versions after v0.1.6.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11427695/fullTextXML)

</details>

# GFFx (indexed GFF3 annotation extraction and region queries)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust GFF3 toolkit with an on-disk index: 10-80x faster ID extraction than gffread and 19-62x faster region queries than bedtools once the index is built.

| | |
|---|---|
| **Beats** | gffread 0.12.8 for ID-based extraction (the fastest existing tool), bedtools for region retrieval and coverage; gffutils 0.13, bcbio-gff and AGAT 1.4.1 also timed |
| **Claimed result** | 100,000 ID extractions: 0.37 to 1.62 seconds, 10.54- to 80.27-fold faster than gffread; 100,000 region queries: 0.10 to 0.46 seconds vs bedtools 3.52 to 11.04 seconds (19.42- to 61.82-fold), other GFF tools at least 201-fold slower; coverage on sorted BAMs vs bedtools by 11.58 times (Arabidopsis breadth) and 10.83 times and 6.93 times (depth), but depth only 2.41 times and 1.11 times on unsorted BAMs; indexing 5.81- to 8.45-fold faster than gffutils |
| **Workload** | Eight GFF3 annotations (human hg38 and other plant and animal genomes): extract the models of 100,000 random feature IDs, retrieve features in 100,000 random 20 kbp regions, and compute coverage breadth and depth from Arabidopsis and human BAMs; 100 replicates per file. |
| **Metric** | time (median wall time) |
| **Hardware** | 2x Intel Xeon Gold 6448H (32 cores/64 threads each), 1 TB DDR4, Micron 7450 NVMe SSDs |
| **Toolchain** | gffread 0.12.8, gffutils 0.13, bcbio-gff 0.7.1, AGAT 1.4.1 |
| **Measured** | 2025 |
| **Last commit** | 2025-12-18 |
| **Platforms** | Linux and macOS (cargo; Rust 1.70+) |
| **Install** | cargo install gffx |
| **Links** | [repository](https://github.com/Baohua-Chen/GFFx) · [documentation](https://docs.rs/gffx) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML) |

## Verdict

The GigaScience paper reports median runtimes of 0.37-1.62 s for extracting 100,000 feature IDs, 10.54- to 80.27-fold faster than gffread, and 0.10-0.46 s for 100,000 region queries against 3.52-11.04 s for bedtools (19.42- to 61.82-fold), over 100 replicates on 8 annotations. These timings query an index built in advance, while gffread and bedtools read the raw file every time. Index construction is compared only with gffutils' database build (5.81- to 8.45-fold faster), so the headline ratios apply to repeated queries, not to one-off jobs. Coverage against bedtools is 7-14x on sorted BAMs but falls to 1.11x for depth on an unsorted human BAM.

**Why tier C:** First-party (GFFx's authors); tool versions, replicate counts and the machine are stated and a benchmark repository is public, but the per-file timings are in supplementary tables and the comparison leaves out index build time.

## Use it when

- Many repeated ID or region lookups against the same large annotation (human, pangenome)
- Pipelines that already keep a gffutils database and want something lighter

## Skip it when

- A single extraction from a file you will not query again: the index has to be built first, and that cost is not in the headline ratios
- Depth on unsorted BAMs, where the advantage over bedtools was 1.11x

## How it is fast

Builds compact indices that map each gene or transcript model and each feature ID to byte offsets in the original file, plus per-chromosome interval trees, then serves queries from a memory-mapped GFF by copying byte ranges instead of parsing lines.

## What it costs

- Index files on disk next to the annotation; more memory than gffutils (2.77 GB to index hg38)

## Problems with the evidence

- Query timings exclude index construction, which the gffread and bedtools runs do not need
- First-party benchmark; per-file numbers are in supplementary tables

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks across multiple genomes show 10–80 times faster ID-based extraction, 20–60 times faster region retrieval, and 7–14 times faster coverage profiling than existing tools, while maintaining low memory use and small index size.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML)

> achieved median runtimes ranging from 0.37 to 1.62 seconds
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML)

> corresponding to 10.54- to 80.27-fold speedups over the second fastest tool,
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML)

> delivered the fastest region-based retrieval, with median runtimes ranging from 0.10 to 0.46 seconds
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML)

> was the next fastest, requiring 3.52 to 11.04 seconds (19.42- to 61.82-fold slower), while dedicated GFF processors were at least 201-fold slower.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML)

> These benchmarks used the same 8 annotation GFF files as above, with 100 replicates per file. In each replicate, we randomly sampled 100,000 feature identifiers once and applied the same subset consistently across all tools to extracted the corresponding entries.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML)

> All benchmarks were performed on a dedicated compute node equipped with 2× Intel Xeon Gold 6448H CPUs (32 cores/64 threads each), 1 TB DDR4 RAM, and dual Micron 7450 MTFDKCB960TFR NVMe SSDs (total capacity 1.92 TB).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML)

> , achieving speedups of 5.81- to 8.45-fold (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML)

> by 11.58 times in
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML)

> for breadth and by 10.83 times and 6.93 times for depth (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML)

> , whereas the depth speedup was more modest at 2.41 times and 1.11 times (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML)

> . All index files are generated in advance from a GFF3 file (cream box) via the index module.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12548526/fullTextXML)

</details>

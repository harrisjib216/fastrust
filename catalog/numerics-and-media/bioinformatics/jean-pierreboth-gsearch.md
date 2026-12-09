# GSearch (genome search and classification with MinHash-like sketches and HNSW graphs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust genome search over an HNSW graph of MinHash sketches: 2-4x faster than Dashing/BinDash and 13x faster than GTDB-Tk 2 per query batch, once an hours-long index is built.

| | |
|---|---|
| **Beats** | Brute-force sketch search with Mash, Dashing v1/v2, BinDash and skani, and GTDB-Tk (1.3, and 2.0 with its Mash option) for genome classification; all with 24 threads on the same node |
| **Claimed result** | 8466 queries vs RefSeq (nucleotide): GSearch 9.33 min vs Dashing v1 21, Dashing v2 42 and BinDash 41 min; 3–4 times faster than Dashing at 315 686 genomes, 20–30 times with 3 million viral genomes; proteome level 6.2 min vs Mash dist 207.2 min. Classifying 1000 genomes: 5.85 min vs GTDB-Tk 5.91 h (GTDB-Tk 2.0 with Mash: 76.2 min); index build excluded (1.3 h GTDB, 4.1 h RefSeq) |
| **Workload** | Finding the nearest database genomes for thousands of query genomes against GTDB v207 (65,703 genomes), NCBI RefSeq prokaryotes (about 318K) and IMG/VR4 viruses (about 3 million), at nucleotide, proteome and universal-gene levels, and classifying 1000 query genomes. |
| **Metric** | time (search wall time; index build reported separately) |
| **Hardware** | Intel Xeon Gold 6226 @ 2.70 GHz, 24 threads, RHEL 7.9 (laptop runs also reported) |
| **OS** | RHEL 7.9 |
| **Toolchain** | GSearch 0.1.3, GTDB-Tk 1.3.0 and 2.0 |
| **Measured** | 2024 |
| **Last commit** | 2026-09-18 |
| **Platforms** | Linux, macOS (Bioconda, cargo) |
| **Install** | conda install -c conda-forge -c bioconda gsearch |
| **Links** | [repository](https://github.com/jean-pierreBoth/gsearch) · [documentation](https://doi.org/10.1093/nar/gkae609) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML) |

## Verdict

In Nucleic Acids Research, searching 8466 query genomes against about 318K RefSeq prokaryotes took GSearch 9.33 min, against 21 min (Dashing v1), 42 min (Dashing v2) and 41 min (BinDash), roughly 2.3-4.5x (derived from page data). At the proteome level it took 6.2 min against 207.2 min for Mash dist. Classifying 1000 genomes took 5.85 min against 5.91 h for GTDB-Tk 1.3, but GTDB-Tk 2.0 with its Mash option took 76.2 min, so the gap to the current GTDB-Tk is about 13x (derived from page data). These timings exclude building the HNSW graph, which took 1.3 h for GTDB and 4.1 h for RefSeq on 24 threads; prebuilt databases are downloadable. The search is approximate, with about 95-96% top-10 recall against brute-force ANI. The sub-linear scaling is real, but the 'orders of magnitude' wording depends on a prebuilt index and on older baselines.

**Why tier A:** First-party, but the CPU, thread counts, GSearch version and run averaging are stated, and the analysis scripts are in a public repository.

## Use it when

- Repeatedly searching or classifying many genomes against a fixed large database (GTDB, RefSeq, IMG/VR)
- Using the authors' prebuilt databases

## Skip it when

- One-off searches where building the graph (hours) dominates
- You need exact nearest neighbors; HNSW recall was about 95-96% for top-10

## How it is fast

It sketches genomes with ProbMinHash (or SetSketch or densified MinHash) and inserts them into a Hierarchical Navigable Small World graph, so each query visits O(log N) database genomes instead of being compared against all of them.

## What it costs

- Approximate search in exchange for logarithmic query time

## Problems with the evidence

- First-party benchmark
- Search times exclude the HNSW build
- The 5.91 h GTDB-Tk figure is for version 1.3; GTDB-Tk 2.0 with Mash took 76.2 min

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> ). Searching of 8466 query genomes against this RefSeq database took 9.33 min (Table
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML)

> , ProbMinHash) and ∼16 GB of memory, which was significantly better than alternative state-of-the-art tools for the same purposes such as skani, Dashing v1 and v2 and BinDash. For example, Dashing v1 or v2 and BinDash (brute force HyperLogLog or MinHash) took 21, 42 min and 41 min for the same task, respectively (Table
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML)

> ). For example, GSearch was 3–4 times faster than Dashing when the number of database genomes increased from 65 703 to 315 686 (Figure
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML)

> ), and 20–30 times faster with the 3 million reference virus genomes (Figure
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML)

> ) for the GTDB database. Requesting 50 neighbors for 8466 query genomes against the NCBI/RefSeq proteome graph, took about 6.2 min (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML)

> ). In comparison, Mash dist took 207.2 min against NCBI/RefSeq for the same task with 24 threads (no amino acid option is available for Dashing, skani and BinDash).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML)

> . On a 24-thread Linux node with Intel Xeon Gold 6226 CPU, GSearch took a total of 5.85 min while it took 19.49 min on an intel Core i7 laptop (2017 release) CPU personal laptop (6.02 min on the most recent ARM64 CPU laptop). Classifying 1000 genomes using GTDB-Tk took 5.91 h on the same Linux node with 24 threads (memory requirement was ∼328GB). We also evaluated the most recent GTDB-Tk v2.0 with…
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML)

> To build the database graph for the entire GTDB v207 prokaryotic species database at the nucleotide level (65703 unique, non-redundant prokaryotic genomes at the 95% ANI level), the tohnsw module (database build subcommand of GSearch) took 1.3 h on a 24-thread computing node
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML)

> We also built a database of all NCBI/RefSeq prokaryotic genomes (∼318K genomes, 2 TB in size, in total), which took 4.1 h using 24 threads with maximum memory usage of ∼21 GB
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML)

> we observed an average top 10 recall of 96.2% and 95.1%, respectively
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML)

> All tests performed in this study were based on GSearch version 0.1.3.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11381346/fullTextXML)

> # GSearch: Ultra-fast and Scalable Genome Search based on Various MinHash-like Metrics and HNSW
>
> — [github.com/jean-pierreBoth/gsearch/blob/db072335ddec7d97eba61c737e0…](https://github.com/jean-pierreBoth/gsearch/blob/db072335ddec7d97eba61c737e0dca08508a519c/README.md)

</details>

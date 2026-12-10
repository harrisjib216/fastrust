# sylph (metagenome profiling)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Species-level metagenome profiler built on k-mer sketches and a Poisson containment-ANI model; over 50x faster than Kraken2, MetaPhlAn4 and mOTUs3 in its paper, with less memory.

| | |
|---|---|
| **Beats** | Kraken2 with Bracken (C++), MetaPhlAn4 and mOTUs3 (marker-gene profilers), ganon and KMCP; Mash Screen and sourmash for containment ANI |
| **Claimed result** | Profiling a 200-genome dataset at 50 threads: >50 times faster wall time than ganon (the next fastest), >100 times less CPU time than every method except Bracken (with Kraken2); vs Kraken2 >10-fold less CPU time and 30-fold less memory (<4 GB vs 134 GB). 50 real gut metagenomes: >50× faster than MetaPhlAn4 and mOTUs3 in CPU and wall time. Containment ANI: >6× faster than Mash Screen and sourmash. After indexing, >1,000× faster than BWA mapping. |
| **Workload** | Species-level profiling of simulated and real shotgun metagenomes (a 200-genome undercharacterized synthetic set against GTDB-R89, CAMI2 Marine, 50 GMrepo human gut samples) and containment ANI against reference genomes; wall and CPU time with 50 threads. |
| **Metric** | time |
| **Hardware** | Intel Xeon at 3.10 GHz, 64 cores, 240 GB RAM (Google Cloud instance with SSD); 50 threads |
| **Toolchain** | Software versions in the paper's Supplementary Table 4; rustc and flags not stated |
| **Measured** | 2024-10-08 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux and macOS through bioconda; builds from source with Cargo |
| **Install** | conda install -c bioconda sylph (the crates.io name sylph belongs to an unrelated crate) |
| **Links** | [repository](https://github.com/bluenote-1577/sylph) · [documentation](https://sylph-docs.github.io/) · [benchmark](https://www.nature.com/articles/s41587-024-02412-y) |

## Verdict

The peer-reviewed paper reports sylph over 50x faster in wall time than the next fastest profiler (ganon) and over 100x less CPU time than all but Kraken2/Bracken, which it still beats by over 10-fold in CPU time with 30-fold less memory; on 50 real gut metagenomes it was over 50x faster than MetaPhlAn4 and mOTUs3 with similar profiles. The gains come from a different algorithm with its own accuracy profile, not from Rust alone.

**Why tier C:** First-party, peer-reviewed (Nature Biotechnology 2024). Hardware and threads are stated and analysis scripts are public (sylph-test), but the text gives only lower bounds, exact times are in figures, and no rustc version or build flags are given.

## Use it when

- You profile many metagenomes against large genome databases such as GTDB and want species-level abundances quickly
- Memory is limited: profiling against all of GTDB takes about 5 GB
- You want containment ANI to a reference, even at coverage well under 1x

## Skip it when

- You need per-read classification: sylph profiles samples, it does not label reads like Kraken2
- Your organisms have no close database representative: like other profilers it loses sensitivity when only higher-rank relatives are present

## How it is fast

Databases and samples are reduced once to FracMinHash sketches (about one in 200 k-mers by default), so profiling compares small sketches instead of classifying every read against a 100+ GB index or aligning reads to marker genes. A zero-inflated Poisson model corrects containment ANI for low coverage. It sketches and profiles many samples in one multithreaded run, where Kraken2 reloaded its database for each run.

## What it costs

- Species-level profiles only; no per-read taxonomic labels
- Statistical k-mer model rather than alignment, so abundances are estimates that can diverge from read mapping on unusual samples

## Problems with the evidence

- First-party benchmarks; the text states lower bounds and exact times are in Fig. 2d and Fig. 4e
- Kraken2 spent most of its time loading a 134 GB database for each run, which multi-sample runs of Kraken2 could amortize
- MetaPhlAn4 and mOTUs3 used their default marker databases while other tools used GTDB-R89, so database size differs between methods
- A speedup from a different algorithm with different outputs (sequence abundance from k-mer containment) rather than a faster implementation of the same method
- An independent evaluation by the authors of the competing Kun-peng classifier (Briefings in Bioinformatics, 2026), running sylph 0.6.1 with default settings against an 81 GB index built from a 4.3 TB pan-domain genome collection, reports Kun-peng up to 46x faster than sylph with 21x less memory, and says sylph's sensitivity drops on complex environmental samples; that is a much larger database than in sylph's own benchmarks.

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-10</summary>

> Sylph was >50 times faster than the next fastest method, ganon, for wall time while taking <4 GB of memory for >25,000 genomes.
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> This was 30 times less than Bracken (134 GB).
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> Sylph was >100 times faster in terms of central processing unit (CPU) time compared to other methods except Bracken (with Kraken2).
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> Kraken2 did not use all cores efficiently; it spent most of the time loading a 134-GB database into memory for each run.
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> For multisample profiling, sylph took >10-fold less central processing unit time compared to Kraken2 and used 30-fold less memory.
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> On this dataset, sylph was >50× faster than the other two methods in both CPU and wall time
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> we randomly selected 50 real short-read human gut metagenomes from GMrepo
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> Sylph’s ANIs were closer to the true 100% value than Mash Screen and sourmash when querying against a database of true reference genomes
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> sylph was >6× faster than both
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> after indexing, sylph’s profiling was >1,000× faster than BWA’s mapping.
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> we benchmarked all methods on the 200-genome undercharacterized dataset using 50 threads
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> MetaPhlAn4 and mOTUs3 were run on default databases, whereas other methods used GTDB-R89.
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> Benchmarking was performed on an Intel(R) Xeon(R) CPU at 3.10 GHz with 64 cores and 240 GB of RAM as a Google Cloud instance with a solid-state drive.
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> Software versions are shown in Supplementary Table 4 .
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> Published : 08 October 2024
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> sylph can be > 50x faster than other methods. Sylph only takes ~5 GB of RAM for profiling against the entire GTDB-R232 database (200k genomes).
>
> — [github.com/bluenote-1577/sylph/blob/b9895487ac54d9a134d4a0323e6bc01…](https://github.com/bluenote-1577/sylph/blob/b9895487ac54d9a134d4a0323e6bc01a33553ff3/README.md)

> sampling approximately one of c k -mers ( c = 200 by default)
>
> — [nature.com/articles/s41587-024-02412-y](https://www.nature.com/articles/s41587-024-02412-y)

> Compared with Sylph, Kun-peng achieved up to a 46-fold speedup while requiring 21-fold less memory.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML)

> The resulting 4.3 TB sequence collection produced a 1.85 TB hash-index database for Kun-peng and an 81 GB index for Sylph.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML)

> Sylph (v0.6.1)
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML)

> it shows dramatically reduced sensitivity when profiling complex environmental samples
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML)

</details>

# Modtector (mutation and RT-stop signal counting for RNA modification and structure probing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (rust-htslib)` · `MIT` · 🟢 active

> Rust mutation/RT-stop counter for RNA probing data: about 2x faster than samtools + bedtools pipelines; its 50x lead over bam-readcount on single-cell data comes without a stated thread count.

| | |
|---|---|
| **Beats** | bam-readcount (C++, the per-position base counter used for single-cell structure data) and samtools + bedtools pipelines; RNA-structure tools such as RNA Framework, ShapeMapper2 and icSHAPE-pipe also timed |
| **Claimed result** | Single-cell (n = 143): 2.96 minutes vs bam-readcount 150.53 minutes (50.84-fold); over 100-fold vs bam-readcount on other data; twofold speedup over samtools and bedtools pipelines; 22G human dataset in 5 minutes on 8 threads vs 64 threads for other multi-threaded tools |
| **Workload** | Counting mismatches and reverse-transcription stops per position from aligned RNA structure-probing and modification-mapping BAMs (E. coli, human HEK293, rRNA, and 143 single-cell BAMs). |
| **Metric** | time (wall time) |
| **Measured** | 2026 |
| **Last commit** | 2026-02-08 |
| **Platforms** | Linux and macOS (cargo) |
| **Install** | cargo install modtector |
| **Links** | [repository](https://github.com/TongZhou2017/modtector) · [documentation](https://crates.io/crates/modtector) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML) |

## Verdict

The Bioinformatics application note's headline is a speedup exceeding 50-fold on single-cell data: across 143 cells Modtector averaged 2.96 minutes against 150.53 minutes for bam-readcount (50.84-fold), and 'over 100-fold' on other data. The text does not say how many threads Modtector used in that comparison (bam-readcount is single-threaded), and bam-readcount extracts only mutation signals. Against the samtools + bedtools pipeline across 1 to 64 threads the gain is a twofold speedup, and in the single-thread structure-probing benchmark Modtector was fastest in five of six datasets, with icSHAPE-pipe slightly faster in the sixth.

**Why tier C:** First-party; scripts, commands and versions are deposited on Zenodo, but the text gives no hardware and the large ratios lack stated thread counts.

## Use it when

- Joint mutation and RT-stop analysis (SHAPE-MaP, icSHAPE, m1A/m6A mapping) on large or single-cell datasets
- Replacing samtools/bedtools plus custom scripts for per-position signals

## Skip it when

- You only need generic per-base counts, where general pileup tools may suffice

## How it is fast

Counts mutation and stop events per strand and position in one multithreaded pass over the BAM through htslib, and applies corrections afterwards ('count-then-correct'), so counting parallelizes instead of interleaving with per-read correction.

## What it costs

- Specialised to RNA modification and structure-probing signals

## Problems with the evidence

- Thread counts for the bam-readcount comparison are not stated in the text
- bam-readcount extracts only mutation signals, so the tools do different work
- First-party benchmark without hardware details

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> It achieves multi-fold speedups on large-genome and high-coverage datasets, including completing HEK293 22G data analysis in 5 minutes, and show strong scalability on single-cell datasets with speedups exceeding 50-fold.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML)

> ). Notably, it demonstrated a speedup of over 100-fold compared to bam-readcount, which is often used for single-cell data analysis (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML)

> In a real single-cell dataset test (n = 143), Modtector processed data in an average of 2.96 minutes, achieving a speedup of 50.84-fold over bam-readcount, which took an average of 150.53 minutes (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML)

> When compared with classic tools in RNA modification task, Modtector achieved a twofold speedup over conventional samtools (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML)

> For example, using only 8 threads, Modtector can process a 22G human dataset in just 5 minutes, whereas other multi-threaded tools require 64 threads to achieve comparable efficiency (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML)

> . Across the six representative resource benchmarks, Modtector achieved the fastest count-step runtime in five datasets and ranked second in the remaining dataset, where icSHAPE-pipe was slightly faster but extracted only four signal dimensions, whereas Modtector simultaneously extracted dual-signal and multi-feature information (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML)

> presents challenges for tools like bam-readcount, which is slow and can only process mutation signals
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13533567/fullTextXML)

</details>

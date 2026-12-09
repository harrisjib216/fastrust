# Panacus (pangenome growth and core curves from GFA graphs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust pangenome-graph counter: exact growth curves in a third of odgi heaps' memory, but slower than odgi's growth step unless odgi's index build or many permutations are counted.

| | |
|---|---|
| **Beats** | odgi heaps (C++, from the ODGI toolkit), which samples random path permutations and needs an odgi index built from the GFA first |
| **Claimed result** | HPRC-PGGB: odgi heaps growth step approximately 24 min vs Panacus nearly 55 min, but with odgi's ~5 h indexing odgi is about five times slower, and with 100 permutations nearly 47 h; memory 148-182 GB vs 51 GB. ECOLI-PGGB: odgi (100 permutations, indexing included) 11:55 min vs Panacus 13 s |
| **Workload** | Computing base-pair pangenome growth curves for the HPRC-PGGB human pangenome graph (44 samples plus GRCh38 and CHM13, 8.41 Gbp over 111 million nodes) and the 50-genome E. coli ECOLI-PGGB graph. |
| **Metric** | time (CPU time) and maximum resident set size |
| **Measured** | 2024 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS (Bioconda, or build from source) |
| **Install** | mamba install -c conda-forge -c bioconda panacus |
| **Links** | [repository](https://github.com/codialab/panacus) · [documentation](https://doi.org/10.1093/bioinformatics/btae720) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML) |

## Verdict

The Bioinformatics paper times Panacus against odgi heaps on the human HPRC-PGGB graph (110 million nodes) and a 50-genome E. coli graph. On the human graph odgi heaps' growth step took about 24 min with one permutation, less than half of Panacus's 55 min. Panacus comes out about five times faster only once odgi's roughly 5 h index build is counted, and much faster against the 100 permutations needed for a stable estimate (47 h). On E. coli the totals were 11:55 min against 13 s. The outputs differ, since Panacus computes the growth curve exactly and odgi estimates it by sampling; the authors say a fair comparison is hard. Memory is the clearer win: 51 GB against 148-182 GB. If you already have an odgi index and one permutation is enough, odgi was faster, so the speed claim needs that context.

**Why tier C:** First-party; versions, hardware and thread counts are not given, though the tools and graphs are public.

## Use it when

- You need exact pangenome growth or core curves straight from a GFA file
- Memory is limited, or you would otherwise build an odgi index just for this

## Skip it when

- You already have an odgi index and a one-permutation estimate is enough; odgi heaps' growth step was faster

## How it is fast

It reads the GFA directly, with no separate index, builds a coverage histogram of nodes, edges or base pairs across paths, and computes exact expected growth and core curves from that histogram with a combinatorial formula instead of sampling permutations.

## What it costs

- Exact results without permutation sampling

## Problems with the evidence

- First-party benchmark with no hardware details
- Exact versus sampled outputs, so the two tools do different amounts of work

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> is approximately 24 min, notably less than half the time required by Panacus, which takes nearly 55 min. However, when including the time for
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML)

> s graph indexing (around 5 h), the total computation time for
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML)

> increases significantly, making it about five times slower than Panacus. In addition, when
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML)

> processes 100 permutations, its completion time extends dramatically to nearly 47 h, becoming a major time-consuming step. In terms of memory usage,
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML)

> requires between 148 and 182 GB, whereas Panacus is much more memory-efficient, needing only 51 GB, which is approximately a third of
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML)

> with 100 permutations, indexing included, accumulate to 11:55 min and for Panacus to 13 s.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML)

> This tool’s method is based on sampling permutations and as such produces only an estimate of the growth curve.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML)

> For these reasons, it is difficult to devise a fair comparison between the two methods.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML)

> Panacus is implemented in Rust and is published as Open Source software under the MIT license.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11665632/fullTextXML)

> `panacus` is a tool for calculating statistics for pangenome files.
>
> — [github.com/codialab/panacus/blob/4308b109c9d2a8f172b8bdff6269de4537…](https://github.com/codialab/panacus/blob/4308b109c9d2a8f172b8bdff6269de4537972c6a/README.md)

</details>

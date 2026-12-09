# GGCAT (compacted and colored de Bruijn graph construction and querying)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (with a C++ API)` · `MIT` · 🟢 active

> Rust de Bruijn graph builder: 5-39x faster than BiFrost for colored graphs and over 480x for queries; versus Cuttlefish 2, par at small k and up to 20.8x at large k.

| | |
|---|---|
| **Beats** | Cuttlefish 2 (C++, the fastest compacted de Bruijn graph builder) for uncolored graphs and BiFrost (C++) for colored graphs and queries; BCALM2 also discussed |
| **Claimed result** | Colored construction vs BiFrost (16 threads): 5.1× (first dataset), 33.3× (k = 27) and 39.3× (k = 63); queries: more than 480× (k = 27) and 83.6× (k = 63); uncolored vs Cuttlefish 2: similar performance (human, k = 27), up to 4.3× (k ≤ 63), up to 20.8× (k = 119, 255); abstract: 3× to 21× and 5× to 39× |
| **Workload** | Building compacted (and colored) de Bruijn graphs from human short reads, gut metagenome reads, 309K Salmonella and 649K bacterial genomes and 100 human genomes, at k from 27 to 255; batch colored k-mer queries against the 100-human-genome graph. |
| **Metric** | time (wall clock), memory and disk |
| **Hardware** | AMD Ryzen 5 3600 (64 GB, HDD RAID 0), AMD Threadripper PRO 3975WX (512 GB, HDD RAID 5) and 2x AMD EPYC 7H12 (2 TB, SATA SSD) servers; 16 threads for colored runs |
| **Measured** | 2023 |
| **Last commit** | 2026-10-20 |
| **Platforms** | Linux and macOS (bioconda, release binaries, cargo) |
| **Install** | conda install -c conda-forge -c bioconda ggcat |
| **Links** | [repository](https://github.com/algbio/ggcat) · [documentation](https://doi.org/10.1101/gr.277615.122) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML) |

## Verdict

In Genome Research, at equal thread counts on stated AMD servers, GGCAT builds colored graphs 5.1x to 39.3x faster than BiFrost (33.3x at k = 27 and 39.3x at k = 63 for 100 human genomes) and answers batch queries more than 480x faster than BiFrost at k = 27. Against Cuttlefish 2 the gain depends on k: similar performance on human reads at k = 27, up to 4.3x for k up to 63 on larger datasets, and up to 20.8x at k = 119 and 255, so the abstract's '3x to 21x' overstates the low end. Memory stays in the same range as Cuttlefish 2.

**Why tier C:** First-party, with the three servers, thread counts and public benchmark scripts (ggcat-test-benchmarks) stated; per-run times are in tables and tool versions are not given in the text.

## Use it when

- Compacted or colored de Bruijn graphs over large genome collections or read sets, especially at large k
- Batch k-mer membership/color queries against a colored graph

## Skip it when

- Very small k (below 15), which GGCAT is not optimized for
- Human-read graphs at k = 27, where Cuttlefish 2 performs about the same

## How it is fast

Merges k-mer counting and unitig construction into one minimizer-bucketed pass, joins partial unitigs across buckets, pipelines work to keep cores busy, and lz4-compresses temporary data to cut disk I/O.

## What it costs

- Needs 2-7x the input size in temporary disk space

## Problems with the evidence

- First-party benchmark; the abstract's lower bound vs Cuttlefish 2 (3x) is higher than the 'similar performance' reported for human reads at k = 27
- Performance depends heavily on disk speed

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> For compacted de Bruijn graph construction, GGCAT achieves speed-ups of 3× to 21× compared with the state-of-the-art tool Cuttlefish 2. When constructing the colored variant, GGCAT achieves speed-ups of 5× to 39× compared with the state-of-the-art tool BiFrost. Additionally, GGCAT is up to 480× faster than BiFrost for batch sequence queries on colored graphs.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML)

> = 27, GGCAT has a similar performance as Cuttlefish 2. However, for larger
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML)

> values and on the other three larger data sets, GGCAT outperforms Cuttlefish 2 in terms of speed by up to 4.3× for
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML)

> values (119 and 255), GGCAT is faster than Cuttlefish 2 by up to 20.8×.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML)

> . Compared with BiFrost, in the first data set GGCAT is 5.1× faster for
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML)

> = 27, GGCAT is 33.3× faster than BiFrost, and for
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML)

> = 63, GGCAT is 39.3× faster than BiFrost. For
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML)

> = 27, GGCAT was more than 480× faster than BiFrost.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML)

> ) show that GGCAT outperformed BiFrost by 83.6× for
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML)

> Colored construction, wall clock time, memory usage (in parentheses), and the total maximum disk space including the size of the output files (in square brackets), using 16 threads
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML)

> server with two AMD EPYC 7H12 64-core CPUs, 2 TB RAM, and a SATA SSD.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML)

> server with an AMD Ryzen Threadripper PRO 3975WX 32-core CPU, 512 GB RAM, and a RAID 5 7200 RPM HDD; and a
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10538363/fullTextXML)

</details>

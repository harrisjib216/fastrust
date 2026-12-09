# FCLQC (concurrent lossless FASTQ quality-score compressor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> 2021 Rust research compressor for FASTQ quality scores: 31-46x faster than LCQS at 16 threads, at up to 13.58% worse compression.

| | |
|---|---|
| **Beats** | LCQS (C++, the paper's baseline quality-score compressor); 7-zip and pigz as general-purpose compressors |
| **Claimed result** | Compression at 16 threads: 31x to 46x faster than LCQS, 47x faster than 7-zip and 3x faster than pigz; compression ratio up to 13.58% worse than LCQS |
| **Workload** | Compressing and decompressing the quality-score streams of the LCQS paper's FASTQ datasets (SRR554369, SRR870667, synthetic reads and others). |
| **Metric** | compression speed (MB/s of quality scores) |
| **Hardware** | AMD Ryzen Threadripper 3990X (64 cores/128 threads), 128 GB RAM |
| **OS** | Ubuntu 20.04.2 LTS |
| **Measured** | 2021 |
| **Last commit** | 2022-01-24 |
| **Platforms** | Linux (build from source) |
| **Install** | cargo build --release (from a clone) |
| **Links** | [repository](https://github.com/Minhyeok01/FCLQC) · [documentation](https://doi.org/10.1186/s12859-021-04516-7) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8686598/fullTextXML) |

## Verdict

At 16 threads for FCLQC and LCQS's own automatic thread count (6 or 16), FCLQC compressed quality scores 31x to 46x faster than LCQS, 47x faster than 7-zip and 3x faster than pigz on a 64-core Threadripper. The speed costs compression: up to 13.58% worse ratio than LCQS (8.26% on average). The decompression times leave out merging the sub-files, and the authors note it took 10 s for one 20 GB file. The abstract's '3x faster' general-purpose figure is the pigz number, not 7-zip's. A 2021 research prototype last touched in January 2022, configured through a JSON parameter file.

**Why tier C:** First-party; the machine, OS, thread counts and tool settings are stated, but not the Rust toolchain, and the code is an unmaintained prototype.

## Use it when

- Studying parallel arithmetic coding of quality scores

## Skip it when

- Production FASTQ compression: it is an unmaintained prototype
- Compression ratio matters more than speed

## How it is fast

Splits the quality lines into sub-files, merges per-thread statistics into one model, then arithmetic-codes the sub-files concurrently, which also gives random access by sub-file.

## What it costs

- Up to 13.58% worse compression ratio than LCQS

## Problems with the evidence

- Decompression timing excludes merging sub-files
- Unmaintained since 2022

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Compared to LCQS (baseline quality score compression algorithm), FCLQC shows at least 31x compression speed improvement in all settings, where a performance degradation in compression ratio is up to 13.58% (8.26% on average).
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:34930110%2…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:34930110%20AND%20SRC:MED&format=json&resultType=core)

> Compared to LCQS, the performance gain is 31x to 46x. It provides more than 23x performance improvement over AQUa, 47x performance improvement over 7-zip, and 3x over pigz when using 16 threads.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC8686598/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8686598/fullTextXML)

> For a fair comparison, we limit the number of threads by 16 while testing FCLQC.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC8686598/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8686598/fullTextXML)

> To focus on the role of the number of threads, we ignore the post-processing (merging sub-files) while measuring decompression time.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC8686598/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8686598/fullTextXML)

> AMD Ryzen Threadripper 3990X 64-Core Processor 128-thread and 128 GB of memory.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC8686598/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8686598/fullTextXML)

</details>

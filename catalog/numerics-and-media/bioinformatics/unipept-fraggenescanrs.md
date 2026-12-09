# FragGeneScanRs (gene prediction in short reads)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟡 stale

> Drop-in Rust rewrite of FragGeneScan with equivalent output: about 22x faster single-threaded on short reads, 2-4x on long reads and genomes, and it keeps scaling past 8 threads.

| | |
|---|---|
| **Beats** | FragGeneScan 1.31 (C, the original implementation and default for short-read gene prediction); also FragGeneScan-Plus (C fork) |
| **Claimed result** | Single thread, Xeon E5-2650 v2: short reads 16119 r/s vs FragGeneScan 731 r/s (about 22 times faster; up to 22 times in the paper), long reads 4.3 times faster, complete genome 3.049 s vs 6.668 s (2.2 times); vs FGS+ 1.2 times (short reads); 16 threads: 99885 vs 3371 r/s (about 30x, derived from page data) |
| **Workload** | Gene prediction on FragGeneScan's example inputs: simulated 80 bp and 1328 bp reads and the complete E. coli K-12 MG1655 genome, mean of 5 runs, 1 to 16 threads. |
| **Metric** | time (reads per second, seconds per genome) |
| **Hardware** | 16-core Intel Xeon E5-2650 v2 @ 2.60GHz, 195 GB RAM |
| **Toolchain** | FragGeneScanRs 1.0.0, FragGeneScan 1.31, FGS+ git 91b0ab6 |
| **Measured** | 2021 |
| **Last commit** | 2025-09-22 |
| **Platforms** | Linux and macOS (cargo, bioconda) |
| **Install** | cargo install frag_gene_scan_rs |
| **Links** | [repository](https://github.com/unipept/FragGeneScanRs) · [documentation](https://doi.org/10.1186/s12859-022-04736-5) · [benchmark](https://github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb65c41f75006a5/README.md) |

## Verdict

The BMC Bioinformatics paper and README time FragGeneScanRs 1.0.0 against FragGeneScan 1.31 and FGS+ on the bundled example data with the same commands: single-threaded it handles about 22 times as many 80 bp reads per second as FragGeneScan (16119 vs 731 r/s), 4.3x for 1328 bp reads and 2.2x on a complete E. coli genome (3.049 s vs 6.668 s), and its output is equivalent to FragGeneScan's. Against the buggy FGS+ fork the short-read gap is only 1.2x. FragGeneScan stops scaling at 8 threads, so at 16 threads the short-read gap widens to about 30x (99885 vs 3371 r/s, derived from page data).

**Why tier A:** First-party, but the benchmark script, the exact commands, the versions of all three tools and the CPU are published and the data are the example files shipped with FragGeneScan; the Rust toolchain is not stated.

## Use it when

- Gene prediction on large short-read metagenomes where FragGeneScan is the bottleneck
- You need FragGeneScan-equivalent calls (FGS+ is fast but gives wrong output)

## Skip it when

- Assembled genomes, where Prodigal-style predictors are the usual choice and the gain over FragGeneScan is only about 2x

## How it is fast

Column-major dynamic-programming matrices for the Viterbi pass (fewer cache misses), unrolled state loops, HMM parameters shared between threads instead of copied, dynamically sized buffers, and mutex-guarded shared I/O instead of per-thread temporary files that are merged afterwards.

## What it costs

- In-order output costs a little speed and memory; -u turns it off

## Problems with the evidence

- First-party benchmark on a 2013-era Xeon with the small example datasets
- The single-thread short-read gap is mostly FragGeneScan's slowness; FGS+ is within 1.2x

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks were done using the `meta/benchmark.sh` script on a 16-core Intel(R) Xeon(R) CPU E5-2650 v2 @ 2.60GHz with 195GB RAM. The datasets used are the example datasets provided by FragGeneScan. The table below shows the average execution time of 5 runs.
>
> — [github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb6…](https://github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb65c41f75006a5/README.md)

> FragGeneScanRs is about 22 times faster than FragGeneScan and 1.2 times as fast as FragGeneScanPlus. For the long reads (1328bp) and the complete genome (Escherichia coli str. K-12 substr. MG1655, 4639675bp), FragGeneScanRs is 4.3 and 2.2 times faster than FragGeneScan and 1.6 and 233.6 times faster than FGS+.
>
> — [github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb6…](https://github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb65c41f75006a5/README.md)

> | FragGeneScan     | 731 r/s | 1257 r/s | 2158 r/s | 3408 r/s | 3371 r/s |
>
> — [github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb6…](https://github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb65c41f75006a5/README.md)

> | FragGeneScanRs   | 16119 r/s | 29326 r/s | 48593 r/s | 73965 r/s | 99885 r/s |
>
> — [github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb6…](https://github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb65c41f75006a5/README.md)

> | FragGeneScan     | 6.668 s |
>
> — [github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb6…](https://github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb65c41f75006a5/README.md)

> | FragGeneScanRs   | 3.049 s |
>
> — [github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb6…](https://github.com/unipept/FragGeneScanRs/blob/cccb999beafb6e42e19934a3ecb65c41f75006a5/README.md)

> Compared to the current C implementation, shotgun metagenomic reads are processed up to 22 times faster using a single thread, with better scaling for multithreaded execution.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC9148508/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC9148508/fullTextXML)

> CPU E5-2650 v2 at 2.60 GHz, to evaluate the performance improvements of FGSrs (release 1.0.0) over FGS (release 1.31) and FGS+ (git version 91b0ab6).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC9148508/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC9148508/fullTextXML)

> Its output is equivalent to the original FragGeneScan implementation.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC9148508/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC9148508/fullTextXML)

> In conclusion, FGS generates more accurate results but is slower, whereas FGS+ is considerably faster but generates wrong output.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC9148508/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC9148508/fullTextXML)

> Where FGS uses row-major order to store dynamic programming matrices, we switched to column-major order for improved locality when accessing matrix elements in the Viterbi algorithm.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC9148508/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC9148508/fullTextXML)

</details>

# SSUplex (small-subunit rRNA extraction and origin sorting, against Metaxa2)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust reimplementation of Metaxa2's SSU extraction step: 3.2x faster with about half the memory on large Nanopore runs, using the same HMMER search.

| | |
|---|---|
| **Beats** | Metaxa2 2.2.3 (Perl wrapper around HMMER and BLAST), the standard SSU rRNA extractor/classifier, in extraction-only mode (-x T) with the same HMMER 3.4 and 12 threads; its full BLAST pipeline also timed |
| **Claimed result** | 12 threads, same HMMER 3.4: 3.2x faster than Metaxa2's extraction step from 200,000 reads up (550 vs 1,773 s at 1,000,000 reads; 1.1x at 5,000 reads) with 7.7 vs 14.3 GB peak memory; 65 and 134 times faster than Metaxa2's full BLAST pipeline at 5,000 and 25,000 reads |
| **Workload** | Detecting, origin-sorting and extracting SSU rRNA from the first 5,000 to 1,000,000 reads of a ZymoBIOMICS Nanopore 16S run (SRR10391201), three replicates per size. |
| **Metric** | time (wall clock) and peak memory of the whole process tree |
| **Hardware** | AMD Ryzen 9 9950X, 64 GB RAM; 12 threads per tool |
| **Toolchain** | SSUplex 0.2.0 (source identical to the timed 0.1.0 revision), Metaxa2 2.2.3, HMMER 3.4 for both |
| **Measured** | 2026 |
| **Last commit** | 2026-10-26 |
| **Platforms** | Linux and macOS (cargo, Bioconda); needs HMMER's nhmmer on PATH |
| **Install** | conda install -c bioconda ssuplex (or cargo build --release) |
| **Links** | [repository](https://github.com/ayobi/ssuplex) · [documentation](https://doi.org/10.5281/zenodo.23246210) · [benchmark](https://github.com/ayobi/ssuplex/blob/21cb0bdb264ebd33eb042aefd88554b4fca35306/dev/BENCHMARK.md) |

## Verdict

The Bioinformatics Advances paper and the repository's benchmark protocol time SSUplex 0.2.0 against Metaxa2 2.2.3 on the same machine, the same HMMER 3.4 build and 12 threads: SSUplex is 1.1x faster at 5,000 reads and settles at 3.2x from 200,000 reads upward (550 vs 1,773 s at 1,000,000 reads) with about 45% less peak memory. Both tools spend their time in nhmmer, so the gain comes from SSUplex's leaner orchestration rather than a faster search. The outputs are not identical: SSUplex ranks origins by summed rather than mean score, which raised accuracy on noisy Nanopore reads but loses some organellar reads. The 65-134x figure is against Metaxa2's full BLAST pipeline, which does more work and is more accurate.

**Why tier A:** First-party, but the repository's dev/BENCHMARK.md gives the conda environment, every command, the datasets, three replicates and the CPU; the Rust toolchain is not stated.

## Use it when

- Sorting environmental long reads by SSU origin before a marker-specific classifier such as Emu or QIIME 2
- Large Nanopore 16S/18S runs where Metaxa2's extraction step is the bottleneck

## Skip it when

- You need Metaxa2's BLAST-assisted origin calls, which were the most accurate on every labelled dataset
- Organellar fractions matter: the summed score loses some mitochondrial and chloroplast reads to bacteria

## How it is fast

It drives nhmmer once over both strands against Metaxa2's conserved-region profiles and does the hit summarizing, origin assignment and clipping in a single Rust process, instead of Metaxa2's Perl pipeline of helper processes and intermediate files.

## What it costs

- Different default ranking rule from Metaxa2, so calls differ
- Reads are held in memory, so peak memory grows linearly with input

## Problems with the evidence

- First-party benchmark on one machine
- At small inputs (5,000 reads) the gap is only 1.1x
- The 65-134x figure compares against Metaxa2's full pipeline including BLAST classification, which SSUplex does not do

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> SSUplex ran 3.2× faster than Metaxa2’s extraction step from 200 000 reads upward, with about 45% less peak memory, and 65 to 134× faster than Metaxa2’s full pipeline.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13734377/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13734377/fullTextXML)

> From 200 000 reads upward SSUplex was 3.2× faster (550 against 1773 s at 1 000 000 reads) and used about 45% less peak memory (7.7 against 14.3 GB). Metaxa2’s full pipeline took 539 and 2865 s on 5000 and 25 000 reads, 65 and 134 times longer than SSUplex.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13734377/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13734377/fullTextXML)

> We compared SSUplex with Metaxa2 v2.2.3, both using HMMER 3.4.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13734377/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13734377/fullTextXML)

> It reimplements Metaxa2’s extraction step but ranks origins by summed rather than mean per-region score.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13734377/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13734377/fullTextXML)

> First N reads of the ZymoBIOMICS run (SRR10391201), 12 threads, three replicates per point (medians; replicates agree within 2%), AMD Ryzen 9 9950X with 64 GB of memory, HMMER 3.4 for both tools, Metaxa2 2.2.3 with `-x T`:
>
> — [github.com/ayobi/ssuplex/blob/21cb0bdb264ebd33eb042aefd88554b4fca35…](https://github.com/ayobi/ssuplex/blob/21cb0bdb264ebd33eb042aefd88554b4fca35306/dev/BENCHMARK.md)

> | 5,000 | 8.3 s | 9.0 s | 1.1x | 0.11 GB | 0.24 GB | 54% |
>
> — [github.com/ayobi/ssuplex/blob/21cb0bdb264ebd33eb042aefd88554b4fca35…](https://github.com/ayobi/ssuplex/blob/21cb0bdb264ebd33eb042aefd88554b4fca35306/dev/BENCHMARK.md)

> | 200,000 | 118 s | 372 s | 3.2x | 1.7 GB | 3.2 GB | 46% |
>
> — [github.com/ayobi/ssuplex/blob/21cb0bdb264ebd33eb042aefd88554b4fca35…](https://github.com/ayobi/ssuplex/blob/21cb0bdb264ebd33eb042aefd88554b4fca35306/dev/BENCHMARK.md)

> | 1,000,000 | 550 s | 1,773 s | 3.2x | 7.7 GB | 14.3 GB | 46% |
>
> — [github.com/ayobi/ssuplex/blob/21cb0bdb264ebd33eb042aefd88554b4fca35…](https://github.com/ayobi/ssuplex/blob/21cb0bdb264ebd33eb042aefd88554b4fca35306/dev/BENCHMARK.md)

> Metaxa2's default pipeline, with BLAST classification, was timed at 5,000 and   25,000 reads: 539 s and 2,865 s, 65 and 134 times SSUplex's run time.
>
> — [github.com/ayobi/ssuplex/blob/21cb0bdb264ebd33eb042aefd88554b4fca35…](https://github.com/ayobi/ssuplex/blob/21cb0bdb264ebd33eb042aefd88554b4fca35306/dev/BENCHMARK.md)

</details>

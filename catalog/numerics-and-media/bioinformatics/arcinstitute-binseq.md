# BINSEQ (BQ/VBQ/CBQ binary sequencing-read formats and Rust library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (C and C++ bindings)` · `MIT` · 🟢 active

> Binary read formats with a Rust library: 40-47x faster than FASTQ.gz to read at 32 threads (lossless VBQ), but only 1.8x on one thread.

| | |
|---|---|
| **Beats** | gzip-compressed FASTQ read with a Rust zero-copy FASTQ parser (the usual way reads are stored and streamed), plus FASTA, BAM/CRAM, NAF and zstd/lz4-compressed FASTQ in the synthetic comparison |
| **Claimed result** | Real data vs gzip FASTQ: VBQ (lossless) 40–47x at 32 threads but 1.8–1.9x single-threaded; BQ (two-bit, no qualities) 168–221x at 32 threads, 16–17x single-threaded. Synthetic: BQ more than 94x (single-end), 121.71x (paired); alignment with VBQ comparable to FASTQ up to 32 threads; STAR with BQ greater than 2x at 128 threads |
| **Workload** | Reading and decoding every record of synthetic (10 million reads) and three public real sequencing datasets, plus k-mer counting, minimap2-based alignment (mmr) and STAR spliced alignment from BINSEQ versus FASTQ.gz input at 1-128 threads. |
| **Metric** | time (record access throughput and end-to-end runtime) |
| **Hardware** | Dual Intel Xeon Platinum 8468 with NVMe SSDs (k-mer counting, alignment, real data); MacBook Pro M3 (synthetic sequence access) |
| **Measured** | 2026 |
| **Last commit** | 2026-08-12 |
| **Platforms** | Any Rust target; bqtools CLI for conversion |
| **Install** | cargo add binseq (CLI: bqtools) |
| **Links** | [repository](https://github.com/arcinstitute/binseq) · [documentation](https://docs.rs/binseq/latest/binseq/) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML) |

## Verdict

The PLOS Computational Biology paper is careful but its headline is a parallelism comparison. On real data at 32 threads, lossless VBQ read 40–47x faster than gzip FASTQ and two-bit BQ 168–221x faster. On one thread, which isolates the format itself, the gains were 1.8–1.9x for VBQ and 16–17x for BQ. BQ's two-bit encoding drops quality scores, headers and ambiguous bases, so only VBQ (now CBQ) is a lossless FASTQ replacement. A gzip stream cannot be split across threads, which makes the 90x+ numbers largely a measure of how badly FASTQ.gz parallelizes; the reviewers pointed to parallel gzip decompressors such as pugz. In real alignment, VBQ only pulled ahead of FASTQ beyond 32 threads for short-read WGS. STAR on BQ gained just over 2x, and only at 128 threads. Read 1.8x lossless single-threaded, with large gains only when many threads read one file.

**Why tier A:** First-party, but the hardware is named, runs are repeated with warm-ups, and the benchmark code and tools (kmer-count, mmr, the benchmark repository) are public.

## Use it when

- Many-threaded tools (k-mer counting, alignment on 32+ cores) bottlenecked on reading one FASTQ.gz
- Fixed-length short reads where dropping qualities is acceptable (BQ)

## Skip it when

- Your pipeline is single-threaded or compute-bound at modest thread counts; the lossless gain is under 2x
- Tools in your pipeline only read FASTQ or BAM; conversion and ecosystem support are extra steps

## How it is fast

Two- or four-bit packed nucleotides and either fixed-size records (BQ, random access by offset) or independently compressed blocks (VBQ/CBQ) let many threads decode one file at once, whereas a gzip stream must be decompressed and parsed sequentially.

## What it costs

- Lossless VBQ files were 85–88% of the FASTQ.gz size; BQ two-bit 54–55% but lossy

## Problems with the evidence

- First-party benchmark
- BQ two-bit numbers discard quality scores, headers and N bases
- The baseline is single-stream gzip; parallel gzip decompressors were not benchmarked

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> We demonstrate that BINSEQ files are up to 90x faster than compressed FASTQ for parallel processing and can reduce analysis time from hours to minutes for large-scale genome and transcriptome analyses
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML)

> ). VBQ achieved consistent 40–47x speedups over gzip-compressed FASTQ at 32 threads across all three data types, while BQ achieved 168–221x speedups on the two fixed-length datasets. Single-threaded performance improvements were more modest (1.8–1.9x for VBQ, 16–17x for BQ), isolating the format-level efficiency gains from the parallelization advantages. Storage requirements for VBQ were 85–88% of…
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML)

> Real data file size and access speed comparison. VBQ files were encoded in lossless mode (four-bit encoding with quality scores and sequence headers). BQ files use two-bit encoding. Size ratio is relative to FASTQ.GZ. Speedup is the ratio of FASTQ.GZ access time to BINSEQ access time. Parallel benchmarks used 32 threads. All benchmarks were performed on a Dual Intel(R) Xeon(R) Platinum 8468 CPU wi…
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML)

> When compared to the de facto standard gzip-compressed FASTQ, multi-threaded BQ achieves more than 94x higher throughput for both unpaired records (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML)

> ). Multi-threaded BQ achieves 121.71x speedup over FASTQ.GZ and multi-threaded VBQ achieves 43.50x, both substantially higher than their single-end counterparts.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML)

> Our analysis reveals that the performance divergence point between VBQ and FASTQ depends on both the specific alignment task and the average read length. For short-read whole-genome sequencing, FASTQ and VBQ show comparable performance up to 32 threads across all tested read lengths (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML)

> We also observe a significant divergence in performance between BQ and FASTQ formats for short-read spliced alignments using STAR, where BQ achieves greater than 2x speedup over FASTQ at 128 threads (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML)

> Second, reviewer 1 previously mentioned pigz and zstd supporting multithreading. While the authors are correct that these tools support only multi-threaded compression and not multi-threaded decompression, it is worth mentioning that there exist a couple of tools that support the latter; namely, pugz (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML)

> -mer counting and alignment benchmarks were performed on a high-performance computing cluster using a Dual Intel(R) Xeon(R) Platinum 8468 CPU with NVMe solid-state drives for I/O.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13232939/fullTextXML)

> BINSEQ is a binary file format family designed for efficient storage and processing of DNA sequences.
>
> — [github.com/arcinstitute/binseq/blob/415d1ded0f0796cd7a9168134e8e007…](https://github.com/arcinstitute/binseq/blob/415d1ded0f0796cd7a9168134e8e007adf6e0afe/README.md)

> 1. **BQ**: (`*.bq`) files are for _fixed-length_ records **without** quality scores.
>
> — [github.com/arcinstitute/binseq/blob/415d1ded0f0796cd7a9168134e8e007…](https://github.com/arcinstitute/binseq/blob/415d1ded0f0796cd7a9168134e8e007adf6e0afe/README.md)

</details>

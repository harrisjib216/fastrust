# mmft

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> FASTA/FASTQ toolkit and parser library; 0.04 s vs 4.1 s for seqkit stats and 0.05 s vs 1.5 s for samtools faidx on a 600 Mb genome.

| | |
|---|---|
| **Beats** | seqkit 2.10, samtools 1.21 faidx and seqtk 1.4 (also FasterFASTA, sdust/dustmasker, bedtools) |
| **Claimed result** | 600 Mb genome: lengths 0.03 s vs 0.72 s (seqkit fx2tab -nl); assembly stats 0.04 s vs 4.1 s (seqkit stats -a); build .fai 0.05 s vs 1.5 s (samtools faidx); reverse complement 0.18 s vs 2.45 s (seqkit seq -rp); DUST 5.5 s vs 95 s (sdust). Summary: 24-100x vs seqkit, 15-30x vs samtools; vs FasterFASTA 1.5-17x on one thread. |
| **Workload** | Reports and transforms on the 600 Mb fMasArm1 fish genome (123 sequences), page-cached; FasterFASTA tasks on E. coli and short-read sets |
| **Metric** | Wall-clock time |
| **Hardware** | 8-thread share of a shared farm node |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux and macOS (Rust 1.80+) |
| **Install** | cargo install mmft (or cargo add mmft for the library) |
| **Links** | [repository](https://github.com/ARU-life-sciences/mmft) · [documentation](https://docs.rs/mmft) · [benchmark](https://github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c52de8767d376e/README.md) |

## Verdict

On a page-cached 600 Mb fish genome, mmft computes lengths in 0.03 s against 0.72 s for seqkit fx2tab, assembly stats in 0.04 s against 4.1 s for seqkit stats, and builds a .fai in 0.05 s against 1.5 s for samtools faidx. mmft uses up to 8 threads while several of the baselines run single-threaded, but the README also reports it faster on all 22 FasterFASTA tasks on one thread (1.5-17x), so the advantage is not only parallelism.

**Why tier C:** First-party, with tool versions, dataset and timings published; the machine is only "an 8-thread share of a shared farm node" and no rustc version or full harness is given.

## Use it when

- Reports, indexing and extraction on large assemblies, especially BGZF-compressed ones
- Rust code that needs a fast multithreaded FASTA/FASTQ reader

## Skip it when

- You depend on seqkit or samtools specifics not mirrored (the README lists where conventions differ)
- Tiny files, where tool start-up dominates either way

## How it is fast

Memory-mapped input scanned with byte-search over whole buffers, multithreaded libdeflate decompression of BGZF and gzip, reuse of fresh .fai/.gzi indexes, and per-thread chunked record processing.

## What it costs

- Output conventions follow samtools/seqkit only where documented; GC% definition differs from seqkit

## Problems with the evidence

- mmft ran on up to 8 threads; several baselines are single-threaded
- Shared farm node, unnamed CPU, page-cached input
- Some commands read only the index when one exists, which is not the same work as scanning the file

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | seqkit 2.10 | reports on a 600 Mb genome (lengths, stats) | 24-100x faster |
>
> — [github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c5…](https://github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c52de8767d376e/README.md)

> | samtools 1.21 | building `.fai` / `.gzi` | 15-30x faster |
>
> — [github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c5…](https://github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c52de8767d376e/README.md)

> With one thread each mmft was faster on all 22 tasks too (1.5-17x)
>
> — [github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c5…](https://github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c52de8767d376e/README.md)

> 600 Mb fish genome (`fMasArm1`, 123 sequences, 80-column lines), page-cached, on an 8-thread share of a shared farm node
>
> — [github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c5…](https://github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c52de8767d376e/README.md)

> | lengths, plain FASTA | 0.03 s | 0.96 s | 0.72 s (`seqkit fx2tab -nl`) |
>
> — [github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c5…](https://github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c52de8767d376e/README.md)

> | assembly stats, plain FASTA | 0.04 s | 4.2 s | 4.1 s (`seqkit stats -a`) |
>
> — [github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c5…](https://github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c52de8767d376e/README.md)

> | build `.fai`, plain FASTA | 0.05 s | | 1.5 s (`samtools faidx`) |
>
> — [github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c5…](https://github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c52de8767d376e/README.md)

> | reverse complement | 0.18 s | 1.56 s | 2.45 s (`seqkit seq -rp`) |
>
> — [github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c5…](https://github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c52de8767d376e/README.md)

> | low-complexity regions (DUST) | 5.5 s | | 95 s (`sdust`), 126 s (`dustmasker`) |
>
> — [github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c5…](https://github.com/ARU-life-sciences/mmft/blob/0e9e856365dfacfb22ae5fb1c8c52de8767d376e/README.md)

</details>

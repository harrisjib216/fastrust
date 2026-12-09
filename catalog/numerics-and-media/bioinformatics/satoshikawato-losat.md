# LOSAT (pure-Rust BLAST reimplementation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust BLAST with byte-identical output to BLAST+ 2.17.0 on its tests; 1.6-3x faster for blastn and blastp on small databases, about even for blastx.

| | |
|---|---|
| **Beats** | NCBI BLAST+ 2.17.0 (blastn megablast/blastn, blastp, blastx, makeblastdb) searching a makeblastdb v5 database |
| **Claimed result** | Median wall time, LOSAT / NCBI BLAST+ 2.17.0, 1 thread: megablast 100 full-length 16S x RefSeq 16S 65.9 / 111.2 s; blastn 100 slices x 16S 54.7 / 128.9 s; blastp 100 proteins x Swiss-Prot 153.5 / 249.7 s; yeast proteome all-against-all 279.1 / 885.7 s; blastx 10 transcripts x Swiss-Prot 28.3 / 30.2 s. 16 threads: megablast 6.6 / 10.6 s, blastp 100 proteins 11.0 / 20.2 s. makeblastdb on Swiss-Prot: 2.02 s vs 8.47 s. |
| **Workload** | Database searches of nucleotide and protein queries against RefSeq 16S, UniProtKB/Swiss-Prot 2026_03 and the yeast proteome, -outfmt 6 to a file with default options; output compared byte for byte with BLAST+ -num_threads 1. |
| **Metric** | time |
| **Hardware** | Workstation with two Intel Xeon Gold 6338 CPUs; 16 physical cores of one NUMA node pinned with numactl, governor powersave |
| **OS** | Linux |
| **Toolchain** | Rust 1.92.0; release profile lto = true, codegen-units = 1, opt-level = 3 |
| **Measured** | 2026-10-17 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS and WebAssembly (WASI and browser) |
| **Install** | conda install -c bioconda losat |
| **Links** | [repository](https://github.com/satoshikawato/LOSAT) · [benchmark](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md) |

## Verdict

Searching small public databases with output byte-identical to BLAST+ at 1, 8 and 16 threads, LOSAT took 0.32-0.99 of BLAST+'s wall time: the yeast all-against-all blastp took 279.1 s against 885.7 s on one thread, while blastx and single-query blastp were about even. Two of the 16-thread wins come from later builds compared against earlier BLAST+ runs (cross-run ratios), and the databases are small.

**Why tier A:** The benchmark directory has scripts, row files, build hashes, data checksums and a stated protocol (warmup, three alternating rounds, numactl core pinning); the CPU, Rust 1.92.0 and the release profile (LTO, one codegen unit, opt-level 3) are stated. First-party.

## Use it when

- You run many blastn or blastp searches against small or medium databases and want identical tabular output in less time
- You want a single static binary or a WebAssembly build with no NCBI libraries

## Skip it when

- Your workload is mostly blastx or one-query blastp: the measured gap is within a few percent
- You search large databases such as nr or nt: only small databases were benchmarked
- You need BLAST features outside the release test set's parity contracts

## How it is fast

The README does not explain it. The output is byte-identical to BLAST+, so the search heuristics and statistics are the same and the gain comes from the implementation itself, a standalone Rust executable that does not link NCBI's C++ toolkit; database construction is also about 4x faster.

## What it costs

- Parity is checked on the project's release fixtures; unusual options may not match NCBI exactly

## Problems with the evidence

- Two 16-thread rows (yeast all-against-all and blastx) use later LOSAT builds divided by earlier NCBI medians, a cross-run ratio, after fixes for losses in the original run
- Databases are small (RefSeq 16S, Swiss-Prot, yeast proteome)
- Other work ran on other CPUs of the machine during the runs; the CPU governor was powersave
- First-party; no independent benchmark found

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> **LOSAT** is a lightweight, pure-Rust reimplementation of the NCBI BLAST sequence alignment algorithm.
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md)

> Each tool and thread count had one untimed warmup and three timed rounds, with the tool order alternating by round; the table gives median wall time in seconds (LOSAT / NCBI = ratio).
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md)

> every LOSAT output equals NCBI BLAST+ 2.17.0 `-db -num_threads 1` byte for byte at 1, 8 and 16 threads.
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md)

> | megablast, 100 full-length 16S x RefSeq 16S | 65.9 / 111.2 = 0.59 | 13.1 / 17.2 = 0.76 | 6.6 / 10.6 = 0.62 |
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md)

> | blastn task, the same 100 slices x 16S | 54.7 / 128.9 = 0.42 | 10.8 / 18.7 = 0.57 | 5.5 / 10.8 = 0.51 |
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md)

> | blastp, 100 proteins x Swiss-Prot | 153.5 / 249.7 = 0.61 | 20.5 / 36.4 = 0.56 | 11.0 / 20.2 = 0.54 |
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md)

> | blastp, yeast proteome all against all (a) | 279.1 / 885.7 = 0.32 | 38.6 / 114.3 = 0.34 | 22.9 / 61.4 = 0.37 |
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md)

> | blastx, 10 transcripts x Swiss-Prot (b) | 28.3 / 30.2 = 0.94 | 3.90 / 4.12 = 0.95 | 2.24 / 2.27 = 0.99 |
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md)

> | blastp, 1 protein x Swiss-Prot | 3.67 / 3.70 = 0.99 |
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md)

> the ratios use NCBI's small-tier medians (a cross-run ratio).
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md)

> `makeblastdb` 0.69 s for RefSeq 16S, 8.47 s for Swiss-Prot and 0.16 s for the yeast proteome; `losat makeblastdb` 0.17 s, 2.02 s and 0.03 s.
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md)

> - Workstation with two Intel Xeon Gold 6338 CPUs, governor `powersave`.
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/benchmarks/db6-small/README.md)

> Other work ran on other CPUs of the machine during the runs.
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/benchmarks/db6-small/README.md)

> Rust 1.92.0.
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/benchmarks/db6-small/README.md)

> - Small-tier run (2026-10-17)
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/benchmarks/db6-small/README.md)

> lto = true
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/LOSAT/Cargo.toml)

> Standalone single executable. Does not wrap, link, or shell out to external NCBI binaries or libraries.
>
> — [github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf…](https://github.com/satoshikawato/LOSAT/blob/e50ece52718bb52d0a95a16bf32e2cf1dc3d369d/README.md)

</details>

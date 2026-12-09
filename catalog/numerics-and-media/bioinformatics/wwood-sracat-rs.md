# sracat-rs (SRA read extraction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust with a small C shim over ncbi-vdb` · `MIT` · 🟢 active

> Deterministic, temp-file-free replacement for fasterq-dump that is about 1.2-1.3x faster at 16 threads and ties it single-threaded.

| | |
|---|---|
| **Beats** | fasterq-dump from NCBI sra-tools (--fasta-unsorted, or --fasta for aligned runs); the original C++ sracat |
| **Claimed result** | SRR24704796 (2.7 GB, unaligned): 8.1 s at 16 threads vs 9.6 s for 16-thread fasterq-dump and 45.8 s for C++ sracat; 28.3 s vs 28.3 s single-threaded. ERR12726217 (0.6 GB): 3.4 s vs 4.4 s. README summary: ~1.2–1.3× faster than multi-threaded fasterq-dump. Aligned cSRA (9 MB): 6.7 s vs 11.7 s for 16-thread fasterq-dump, but C++ sracat 5.1 s. |
| **Workload** | Extracting all reads as FASTA from two unaligned SRA runs and one aligned cSRA, inputs staged to node-local storage; mean of 3 timed runs after a warm-up. |
| **Metric** | time |
| **Hardware** | Dedicated 16-core compute node (CPU model not stated) |
| **OS** | Linux |
| **Last commit** | 2026-07-23 |
| **Platforms** | Linux (links ncbi-vdb 3.x) |
| **Install** | conda install -c bioconda sracat-rs |
| **Links** | [repository](https://github.com/wwood/sracat-rs) · [benchmark](https://github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781f0aaa/README.md) |

## Verdict

On two unaligned SRA runs at 16 threads, it extracted reads in 8.1 s and 3.4 s against 9.6 s and 4.4 s for fasterq-dump, with identical read counts, deterministic order and no temp files. Single-threaded it ties fasterq-dump (28.3 s each), so the win is modest and comes with threads; the README's own claim is equally modest.

**Why tier C:** First-party, with a Snakefile, pixi environment and benchmark script in the repository, three timed runs after a warm-up, and mean and standard deviation reported. The node is described only as a dedicated 16-core compute node, with no CPU model or build flags.

## Use it when

- You stream SRA reads into a mapper or assembler and want no temporary files and repeatable read order
- You have many cores for unaligned runs

## Skip it when

- You extract single-threaded: it ties fasterq-dump
- Your runs are aligned cSRA: it caps itself at one thread and the C++ sracat was faster

## How it is fast

It reads the SEQUENCE table's READ, READ_LEN and READ_TYPE column blobs directly through the ncbi-vdb cursor API and does the read pairing itself, avoiding the NGS fragment iterator's virtual dispatch and per-fragment allocations; decoding of unaligned runs is split across threads while output stays in storage order.

## What it costs

- Depends on ncbi-vdb through a C shim; builds against a conda environment by default

## Problems with the evidence

- Three datasets on one unnamed node; first-party
- The fasterq-dump --fasta-unsorted baseline is multi-threaded but not order-stable, so the tools are not doing identical work

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Wall time in seconds (mean ± stdev of 3 timed runs after a warm-up) on a dedicated 16-core compute node:
>
> — [github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781…](https://github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781f0aaa/README.md)

> | SRR24704796 (2.7 GB, unaligned) | 45.8 ± 1.5 | 28.3 ± 1.5 | 9.6 ± 1.0 | 28.3 ± 0.4 | **8.1 ± 0.8** |
>
> — [github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781…](https://github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781f0aaa/README.md)

> | ERR12726217 (0.6 GB, unaligned) | 15.8 ± 0.8 | 9.9 ± 0.4 | 4.4 ± 0.2 | 10.3 ± 0.4 | **3.4 ± 0.3** |
>
> — [github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781…](https://github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781f0aaa/README.md)

> | ERR1540848 (9 MB, cSRA) | **5.1 ± 0.0** | 9.3 ± 2.7 | 11.7 ± 3.4 | 6.7 ± 0.8 | 7.3 ± 0.1 |
>
> — [github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781…](https://github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781f0aaa/README.md)

> landing ~1.2–1.3× faster than multi-threaded `fasterq-dump` and well ahead of the C++ `sracat`.
>
> — [github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781…](https://github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781f0aaa/README.md)

> All tools emit identical read counts per run (55,562,334 / 17,218,060 / 380,432).
>
> — [github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781…](https://github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781f0aaa/README.md)

> `fasterq-dump --fasta-unsorted` is multi-threaded but **not order-stable**
>
> — [github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781…](https://github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781f0aaa/README.md)

> (no per-fragment allocations, no NGS virtual-dispatch layer; reads column blobs directly)
>
> — [github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781…](https://github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781f0aaa/README.md)

> Aligned extraction does not parallelise, so `sracat-rs` **hard-caps aligned runs to a single thread**
>
> — [github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781…](https://github.com/wwood/sracat-rs/blob/e71c29f3d92f3f76837f246607acdaf3781f0aaa/README.md)

</details>

# prinseq-rust (FASTQ/FASTA QC and filtering)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-2.0` · 🟢 active

> Rust port of PRINSEQ++ read QC and filtering; about 1.7-1.8x faster than the C++ original in the author's table.

| | |
|---|---|
| **Beats** | PRINSEQ++ (C++), the multi-threaded rewrite of PRINSEQ |
| **Claimed result** | 150 bp reads, realistic filters: 10M reads (3 GB) 46.78 s vs 78.79 s for PRINSEQ++ on 1 thread (1.7×), 16.58 s vs 29.05 s on 4 threads (1.8×); 1M reads 4.64 s vs 7.91 s. |
| **Workload** | Length, mean-quality, N-count and low-complexity (entropy) filtering plus quality and poly-tail trimming of 150 bp reads, 100k to 10M reads. |
| **Metric** | time |
| **Last commit** | 2026-05-31 |
| **Platforms** | Linux and macOS (bioconda) |
| **Install** | conda install -c bioconda prinseq-rust |
| **Links** | [repository](https://github.com/metageni/prinseq-rust) · [benchmark](https://github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191ae79db6769b6/README.md) |

## Verdict

With a realistic filter set on 150 bp reads, it was 1.7x faster than PRINSEQ++ single-threaded (46.78 s vs 78.79 s on 10M reads) and 1.8x at 4 threads. The gain is modest and the README gives no machine, no repetition count and no explanation.

**Why tier C:** First-party table with the exact filter flags, but no hardware, OS, build settings, run count or date, and no benchmark script referenced.

## Use it when

- You already use PRINSEQ++ filters and want the same options somewhat faster

## Skip it when

- You can switch tools: dedicated trimmers report larger gains over cutadapt and fastp
- You need evidence beyond a single unattributed table

## How it is fast

Not explained in the README; it is a straight port of PRINSEQ++'s filters without the Boost dependency, and multi-threading scales the same as the original (about 1.7-2x from 1 to 4 threads).

## What it costs

- A small project with a modest speed gain over an already compiled tool

## Problems with the evidence

- No hardware, OS, repetitions or date stated; first-party
- It fixes a C++ trim_qual_right desync bug, so outputs can differ from PRINSEQ++ in that case

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked against the original C++ on 150 bp reads with a realistic filter set:
>
> — [github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191a…](https://github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191ae79db6769b6/README.md)

> | 1M reads (301 MB) | 7.91s | 4.64s | 1.7× | 2.84s | 1.62s | 1.8× |
>
> — [github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191a…](https://github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191ae79db6769b6/README.md)

> | 10M reads (3 GB) | 78.79s | 46.78s | 1.7× | 29.05s | 16.58s | 1.8× |
>
> — [github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191a…](https://github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191ae79db6769b6/README.md)

> Multi-threading scales similarly in both tools (~1.7–2× gain from 1→4 threads).
>
> — [github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191a…](https://github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191ae79db6769b6/README.md)

> - No Boost dependency
>
> — [github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191a…](https://github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191ae79db6769b6/README.md)

> - Fixes a minor bug in C++ `trim_qual_right` where sequence and quality could desync after trimming
>
> — [github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191a…](https://github.com/metageni/prinseq-rust/blob/27e96c10a934657ea820a1fe0191ae79db6769b6/README.md)

</details>

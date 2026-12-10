# Fastmash (GNU datamash-compatible statistics CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Statistics CLI that accepts GNU datamash's command language; about 5x faster than datamash 1.9 on quantiles and 1.2-3.7x on most grouped and numeric jobs in its own benchmarks.

| | |
|---|---|
| **Beats** | GNU datamash 1.9 (C), with the system sort for its -s grouping commands |
| **Claimed result** | Median elapsed time, GNU datamash → Fastmash, Intel Core i7-8550U laptop / AMD Ryzen 7 9800X3D desktop: RefGene exon-count quartiles 111.0 → 21.5 ms (5.16×) / 60.0 → 12.6 ms (4.76×); sum and mean of 1M decimals 325.4 → 87.5 ms (3.72×) / 114.8 → 37.2 ms (3.09×); transcripts per gene 1.52× / 1.50×; many small groups 1.26× / 1.24×; large sorted summary 547.2 → 495.1 ms (1.11×) / 204.4 → 240.2 ms (0.85×, slower). |
| **Workload** | Twelve datamash command lines run identically through both programs: quantiles, grouped counts, collapses and medians on UCSC RefGene (hg19) annotations, UCI Wine Quality tables, synthetic decimal tables of 100k and 1M rows, and synthetic group-size stress cases; output checked to match before timing. |
| **Metric** | elapsed time (mean of two rounds' medians of seven timed runs, warm file cache, C locale, output to /dev/null) |
| **Hardware** | Intel Core i7-8550U laptop and AMD Ryzen 7 9800X3D desktop |
| **OS** | CachyOS (Linux), native |
| **Toolchain** | Release profile opt-level 2, codegen-units 1, lto off, panic=abort, overflow checks on; rustc version not stated |
| **Measured** | 2026-12-09 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS 15 and later, Windows 11 |
| **Install** | brew install pederbe/tap/fastmash, the signed apt/dnf repositories, or cargo install fastmash |
| **Links** | [repository](https://github.com/pederbe/fastmash) · [documentation](https://fastmash.io) · [benchmark](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/docs/src/benchmarks/full-results.md) |

## Verdict

On the project's published Linux runs Fastmash beats GNU datamash 1.9 on 11 of 12 jobs on an Intel laptop and an AMD desktop: about 5x on RefGene quartiles, about 3-3.7x on summing and averaging a million decimals, and 1.2-2.5x on grouped summaries. The one large sorted summary is roughly even (1.11x on the laptop) or slower (0.85x on the desktop), and the project says so.

**Why tier A:** First-party, but the benchmark kit is public and checks that both programs print the same output before timing, the data sets are public or seeded, the CPUs and OS are stated, and the release profile (opt-level 2, codegen-units 1) is in Cargo.toml; the rustc version is not given.

## Use it when

- You run datamash in shell pipelines over large tables and want the same commands to finish faster
- You need percentiles, grouped means or pivot tables on CSV or TSV without writing a script
- You want numerically identical results across machines and operating systems

## Skip it when

- Your jobs are large sorted summaries with many groups and lots of collapse output: on the desktop Fastmash was slower than datamash there
- You only process small files where both programs finish in a few milliseconds

## How it is fast

A from-scratch Rust implementation of the datamash 1.9 command language. The whole command is planned before input is read so operations on the same field share work: median, q1 and q3 sort one retained sample set and moment statistics share one pass. Ungrouped calculations read records straight from the input buffer, and -s grouping uses a built-in sort with disk spill instead of piping through the external sort program that GNU datamash calls.

## What it costs

- Software arithmetic gives reproducible results but is not the platform's native floating point
- A newer, single-maintainer tool compared with GNU datamash, which ships in most distributions

## Problems with the evidence

- First-party benchmarks on two machines; no independent rerun found
- GNU datamash's -s timings include the system sort, so part of the grouped-job gap is the cost of the external sort rather than datamash's own code
- The large sorted summary was 0.85x (slower) on the AMD desktop
- Implements the datamash 1.9 language plus its own extensions; check the migration guide for differences in output formatting

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> About five times faster than GNU datamash on RefGene quartiles in
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/README.md)

> | Exon-count quantiles (RefGene)<br>`q1 9 median 9 q3 9 iqr 9` | 111.0 → 21.5 (5.16×) | 60.0 → 12.6 (4.76×) |
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/docs/src/benchmarks/full-results.md)

> | Sum and mean, 1M decimals<br>`-H sum 3 mean 3` | 325.4 → 87.5 (3.72×) | 114.8 → 37.2 (3.09×) |
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/docs/src/benchmarks/full-results.md)

> | Transcripts per gene (RefGene)<br>`-s -g 13 count 2 collapse 2` | 110.8 → 73.0 (1.52×) | 57.0 → 37.9 (1.50×) |
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/docs/src/benchmarks/full-results.md)

> | Many small groups (genes)<br>`-s -g 1 count 2 collapse 2` | 159.8 → 127.1 (1.26×) | 66.1 → 53.1 (1.24×) |
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/docs/src/benchmarks/full-results.md)

> | Large sorted summary<br>`-s -g 1 count 2 collapse 2` | 547.2 → 495.1 (1.11×) | 204.4 → 240.2 (0.85×) |
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/docs/src/benchmarks/full-results.md)

> Large sorted summaries can be slower than GNU datamash.
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/docs/src/benchmarks/index.md)

> Times faster than GNU datamash 1.9, by median elapsed time.
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/docs/src/benchmarks/core-jobs.svg)

> Each job runs in two rounds, with one warm-up and seven timed runs per program in each round. Program order alternates, and job order is shuffled between rounds. The tables show the mean of the two median elapsed times in milliseconds.
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/docs/src/benchmarks/method.md)

> GNU datamash's `-s` commands include the time taken by the system `sort`.
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/docs/src/benchmarks/method.md)

> | Laptop | Intel Core i7-8550U | CachyOS, native Linux |
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/docs/src/benchmarks/method.md)

> | Desktop | AMD Ryzen 7 9800X3D | CachyOS, native Linux |
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/docs/src/benchmarks/method.md)

> runs a subset of the [published benchmark jobs](https://fastmash.io/benchmarks/) on your machine with GNU datamash and Fastmash, checks that both print the same output
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/bench/README.md)

> [profile.release] opt-level = 2 panic = "abort" overflow-checks = true lto = false
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/Cargo.toml)

> Repeatable results.** Software arithmetic gives identical numerical results across supported machines for the same input, settings and Fastmash version.
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/README.md)

> `median`, `q1` and `q3` on one field sort one sample set, and the moment statistics share one pass over their inputs.
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/ARCHITECTURE.md)

> | Sorting | Built-in stable sorting with disk spill |
>
> — [github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eae…](https://github.com/pederbe/fastmash/blob/f691c17598546c289bf5f1ab3abae77eaee947af/ARCHITECTURE.md)

</details>

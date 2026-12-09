# Fasten (streaming FASTQ toolkit)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Rust FASTQ toolkit for interleaved reads; its own JOSS benchmark chart shows seqtk faster on most core operations, and the paper claims only 'competitive speeds'.

| | |
|---|---|
| **Beats** | seqtk (C), seqkit, seqfu, FASTX-Toolkit, jellyfish and BBNorm, per subcommand |
| **Claimed result** | No speedup claimed. The paper says Fasten 'does not consistently hold the fastest position'; the benchmark figure (chart only) shows seqtk faster on trimming, conversion, interleaving, head and subsampling, and Fasten faster than BBNorm and seqkit sample |
| **Workload** | Hyperfine timings (100 runs, 2 warmups) of nine FASTQ operations on the project's small test data: trim, FASTQ to FASTA, interleave/deinterleave, k-mer counting, depth normalization, regex search, subsampling, sorting and straightening. |
| **Metric** | time |
| **Measured** | 2024-02 |
| **Last commit** | 2026-10-12 |
| **Platforms** | Linux, macOS (cargo, conda or Docker) |
| **Install** | cargo install fasten |
| **Links** | [repository](https://github.com/lskatz/fasten) · [documentation](https://lskatz.github.io/fasten/) · [benchmark](https://github.com/lskatz/fasten/blob/2906b12b6d949765243935658ceab8afd249c1f2/paper/paper.md) |

## Verdict

Fasten's JOSS paper makes no speed claim beyond 'competitive speeds' and says it 'does not consistently hold the fastest position'. Its only benchmark is a chart of hyperfine runs on tiny inputs, all well under a second. In that chart seqtk is clearly faster for quality trimming, FASTQ-to-FASTA conversion, deinterleaving, head and subsampling, and seqkit grep and seqfu grep beat fasten_regex. Fasten wins against BBNorm (normalization), seqkit sample and seqkit sort, and roughly ties jellyfish on k-mer counting. A Rust rewrite of these streaming FASTQ operations is not faster than the C default, seqtk.

**Why tier D:** First-party chart only (no numbers in the text); hyperfine with 100 runs, but the inputs are tiny test files (times of 0.004 to 0.1 s for most tools) and no hardware or versions are given.

## Use it when

- You want interleaved paired-end FASTQ handled consistently through Unix pipes

## Skip it when

- You want the fastest trimming, conversion, subsampling or head: seqtk was faster in Fasten's own chart
- Regex search over reads: seqkit grep and seqfu grep were faster

## How it is fast

It isn't specially fast: each executable streams reads from stdin to stdout and does one job, with no SIMD or parallel I/O; the value is consistent interleaved paired-end handling in Unix pipes.

## What it costs

- Many small executables rather than one multi-command binary

## Problems with the evidence

- Chart-only evidence on tiny inputs where process start-up dominates
- No hardware or tool versions are stated
- 2024 paper; the code has changed since

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> We benchmarked Fasten on several categories. It exhibits strengths as shown in Figure 1 but it does not consistently hold the fastest position in all cases. Its major strengths include its competitive speeds,
>
> — [github.com/lskatz/fasten/blob/2906b12b6d949765243935658ceab8afd249c…](https://github.com/lskatz/fasten/blob/2906b12b6d949765243935658ceab8afd249c1f2/paper/paper.md)

> Analogous subcommands from widely used tools were timed and compared against Fasten using the Hyperfine framework [@Peter_hyperfine_2023]. Hyperfine options were kept as default, except using 100 replicates and 2 burn-ins.
>
> — [github.com/lskatz/fasten/blob/2906b12b6d949765243935658ceab8afd249c…](https://github.com/lskatz/fasten/blob/2906b12b6d949765243935658ceab8afd249c1f2/paper/paper.md)

</details>

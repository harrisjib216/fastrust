# fasterp (FASTQ preprocessing, against fastp)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Flag-compatible fastp rewrite with record-identical output: about 3.5-6x faster than fastp on paired-end data at equal worker counts in its published CSV.

| | |
|---|---|
| **Beats** | fastp 1.4.0 (C++), the FASTQ trimming/filtering tool fasterp mirrors flag for flag, at the same worker count |
| **Claimed result** | Apple M3 Max, gzip in and out, mean of 3 runs: SRR5808766 paired-end 1 worker fastp 10.975 s vs fasterp 3.097 s; 4 workers 7.870 s vs 1.343 s; ERR3239279 400M pairs, 8 workers 265.214 s vs 78.359 s (released 0.3.0: 109.205 s); README: 10M read pairs fastp 10s → fasterp 2.9s |
| **Workload** | Default fastp filters plus HTML/JSON reports on gzip FASTQ: single-end, paired-end, and paired with correction and merging, on mouse ATAC-seq, human WGS and NovaSeq runs from 2M records to 400M pairs, at 1, 4 and 8 workers |
| **Metric** | wall time (hyperfine mean), plus CPU seconds and peak RSS |
| **Hardware** | Apple M3 Max (14 CPUs) |
| **OS** | macOS (Darwin) |
| **Toolchain** | Release profile with fat LTO, codegen-units = 1, overflow checks off, panic = abort; fastp 1.4.0 |
| **Measured** | 2026-11-21 |
| **Last commit** | 2026-11-22 |
| **Platforms** | Linux and macOS; AVX2/NEON SIMD; also a WASM build |
| **Install** | cargo install --git https://github.com/drbh/fasterp.git |
| **Links** | [repository](https://github.com/drbh/fasterp) · [documentation](https://drbh.github.io/fasterp) · [benchmark](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/book/src/benchmarks.csv) |

## Verdict

With the same options and worker counts and record-identical output (the CSV stores a SHA-256 of each tool's decompressed output), the current build ran paired-end ATAC-seq 3.5x faster than fastp on one worker (10.975 s vs 3.097 s) and 5.9x on four, and the 400M-pair NovaSeq run 3.4x faster on eight (derived from page data), using a fraction of the CPU time. The released 0.3.0 is about 2.4x on the same inputs. Single-end ratios of up to 48x are inflated by fastp itself: its single-end run over the 300M bases of one ERR3534523 mate took 15.3 s, twice its paired-end run over 600M bases, and barely improved with more workers. fasterp's gzip output is up to 7% larger.

**Why tier A:** First-party, but the hyperfine harness, pinned public datasets with checksums, the fastp version, the machine, per-run CPU time, peak memory, output size and output digest are all published, and the release profile is in Cargo.toml; only 3 runs per cell and one machine.

## Use it when

- fastp is a bottleneck in a sequencing pipeline and you want the same flags and the same records out
- Single-end runs, where fastp barely uses extra workers

## Skip it when

- You need byte-identical gzip files: the records match but the compressed output differs and is up to 7% larger on full-range-quality data
- Validated clinical pipelines pinned to fastp

## How it is fast

SIMD (AVX2/NEON) scanning for quality and adapter work, a pipeline that keeps every worker busy (fastp's single-end mode stays near one core), little per-record allocation, and a FASTQ-aware gzip encoder at levels 2-4 for the output.

## What it costs

- Different gzip encoder: output is ~2% smaller on binned qualities but 4-7% larger on full-range qualities

## Problems with the evidence

- The fastest rows are an unreleased build (0.3.0+17b234b); the released 0.3.0 is roughly 2.4x faster than fastp on the same paired-end inputs
- Single-end speedups of up to 48x compare against fastp's single-end mode, which ran slower than its paired-end mode on the same data
- One machine, 3 runs per cell (one run for the 400M-pair set)

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> 10M read pairs:  fastp 10s → fasterp 2.9s
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/README.md)

> SRR5808766,paired-end,1,fastp,1.4.0,10.975,0.828,10.414,11.926,3,Apple M3 Max 14 cpus Darwin,2026-11-21,779995721,aed78fddf221eaa7,34.27,1135,999505752
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/book/src/benchmarks.csv)

> SRR5808766,paired-end,1,fasterp,0.3.0,4.602,0.039,4.575,4.647,3,Apple M3 Max 14 cpus Darwin,2026-11-21,783556895,aed78fddf221eaa7,25.32,1189,999505752
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/book/src/benchmarks.csv)

> SRR5808766,paired-end,1,fasterp,0.3.0+17b234b,3.097,0.009,3.089,3.106,3,Apple M3 Max 14 cpus Darwin,2026-11-21,824332944,aed78fddf221eaa7,15.14,348,999505752
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/book/src/benchmarks.csv)

> SRR5808766,paired-end,4,fastp,1.4.0,7.870,0.040,7.824,7.899,3,Apple M3 Max 14 cpus Darwin,2026-11-21,785340669,aed78fddf221eaa7,38.71,1128,999505752
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/book/src/benchmarks.csv)

> SRR5808766,paired-end,4,fasterp,0.3.0+17b234b,1.343,0.048,1.313,1.398,3,Apple M3 Max 14 cpus Darwin,2026-11-21,824332944,aed78fddf221eaa7,16.38,384,999505752
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/book/src/benchmarks.csv)

> ERR3239279-400M,paired-end,8,fastp,1.4.0,265.214,0.000,265.214,265.214,1,Apple M3 Max 14 cpus Darwin,2026-11-21,21849857353,ea0b71764e6aff67,2494.15,1292,120000000000 ERR3239279-400M,paired-end,8,fasterp,0.3.0,109.205,0.000,109.205,109.205,1,Apple M3 Max 14 cpus Darwin,2026-11-21,21926708206,ea0b71764e6aff67,1359.61,1356,120000000000 ERR3239279-400M,paired-end,8,fasterp,0.3.0+17b234b,78.359,0.000,…
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/book/src/benchmarks.csv)

> ERR3534523-2M,single-end,1,fastp,1.4.0,15.316,0.134,15.226,15.470,3,Apple M3 Max 14 cpus Darwin,2026-11-21,147437441,7512b04e9ea5968e,18.85,1301,300000000
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/book/src/benchmarks.csv)

> ERR3534523-2M,paired-end,1,fastp,1.4.0,7.088,0.051,7.030,7.127,3,Apple M3 Max 14 cpus Darwin,2026-11-21,289003671,cd820e79ff8a7771,16.90,1147,600000000
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/book/src/benchmarks.csv)

> ERR3534523-2M,single-end,8,fastp,1.4.0,13.523,0.065,13.448,13.562,3,Apple M3 Max 14 cpus Darwin,2026-11-21,147868956,7512b04e9ea5968e,19.78,1285,300000000
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/book/src/benchmarks.csv)

> The CSV also records each program's CPU time, peak memory, total gzip output size and a SHA-256 of its decompressed output, so a faster setting cannot hide larger files and any difference from fastp's records shows up.
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/book/src/benchmarks.md)

> With full-range qualities they are larger: about 4% on the 148 bp reads of SRR1766443, 5% on the 51 bp reads of SRR5808766 and 6 to 7% on the 50 bp reads of SRR891269.
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/book/src/benchmarks.md)

> lto = "fat"
>
> — [github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d…](https://github.com/drbh/fasterp/blob/659734385634e1e90c5d345c3809a19611a34d52/Cargo.toml)

</details>

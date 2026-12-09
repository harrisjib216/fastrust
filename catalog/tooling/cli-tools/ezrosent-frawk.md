# frawk (JIT-compiled AWK with CSV/TSV support)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> AWK dialect JIT-compiled with LLVM or Cranelift, with real CSV/TSV parsing; in its author's benchmarks up to 5.9x faster than gawk and mawk on one core, but tied gawk on group-by.

| | |
|---|---|
| **Beats** | gawk (5.0.1 on macOS, 5.1 on Linux, run with -b) and mawk 1.3.4, on the same Awk scripts; xsv 0.13.0 and tsv-utils 2.1.1 alongside |
| **Claimed result** | Minimum wall time of 5 runs, frawk (LLVM, one thread) vs gawk and mawk on TSV, macOS: sum two columns of TREE_GRM_ESTN 10.0s vs 14.0s (gawk) and 42.0s (mawk); of all_train 3.1s vs 10.4s and 10.8s; summary statistics 12.5s vs 1m13.3s and 1m12.6s; select 3 fields 3.2s vs 7.9s and 8.4s; numeric filter 3.1s vs 8.2s and 10.0s; group-by mean 14.8s vs 14.8s and 42.1s. Linux: all_train sum 4.6s vs 11.4s and 10.5s; statistics 18.7s vs 1m14.4s and 1m23.3s; select 4.6s vs 9.4s and 8.1s; group-by 22.1s vs 23.5s and 50.6s. That is about 1.0x to 5.9x over gawk and 1.8x to 5.8x over mawk (derived from page data). In parallel mode frawk did the statistics in 3.6s on the Mac, about 20x gawk (derived from page data). tsv-utils, single-threaded: 2.7s for the all_train sum, 2.0s for select and 4.9s for group-by on the Mac. |
| **Workload** | Short Awk scripts (sum two columns, xsv-style summary statistics, select three fields, a two-column numeric filter, group-by mean) over two public datasets: HEPMASS all_train (7 million rows, about 5.2 GB) and the Forest Service TREE_GRM_ESTN (36 million rows, 7.9 GB as TSV), output to /dev/null; frawk with -itsv/-icsv or -F'\t', gawk and mawk with -F |
| **Metric** | time |
| **Hardware** | 16-inch MacBook Pro, 8-core i9 at 2.3 GHz (late 2019); dual-socket workstation with 2 8-core Xeon 2620v4 and 64 GB RAM (mid-2016) |
| **OS** | macOS Big Sur 11.2.1; Ubuntu 18.04 (kernel 4.15) |
| **Toolchain** | frawk built with the use_jemalloc and allow_avx2 features, LLVM and Cranelift backends (nightly rustc, version not stated); gawk 5.0.1 (macOS) and 5.1 (Linux) with -b; mawk 1.3.4 (compiled with -march=native on Linux); xsv 0.13.0; tsv-utils 2.1.1 |
| **Measured** | 2021-02 |
| **Last commit** | 2025-09-25 |
| **Platforms** | Linux and macOS (x86_64; AVX2 optional); building the recommended LLVM backend needs LLVM 12, and the default build needs nightly Rust |
| **Install** | cargo +nightly install frawk (or, without LLVM: cargo +nightly install frawk --no-default-features --features use_jemalloc,allow_avx2,unstable) |
| **Links** | [repository](https://github.com/ezrosent/frawk) · [documentation](https://github.com/ezrosent/frawk/blob/master/info/overview.md) · [benchmark](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md) |

## Verdict

In the author's benchmark doc, single-threaded frawk (LLVM backend) ran the same Awk scripts on TSV input about 1.4x to 5.9x faster than gawk and 2.6x to 5.8x faster than mawk on the newer Mac, and 1.6x to 4.5x faster on the older Linux workstation, except on group-by, where it tied gawk (14.8 s each on the Mac). tsv-utils beat it on every single-threaded task it could run, as the doc says.

**Why tier A:** First-party, but the scripts and their outputs are in the repository, the inputs are public datasets, the tool versions, frawk's build features and both machines (CPU, RAM, OS) are stated; the rustc nightly version is not.

## Use it when

- Awk-style number crunching over multi-gigabyte CSV or TSV files, where it ran about 2.3x to 5.9x faster than gawk and mawk on one core (sums and summary statistics)
- CSV with quoted fields, which gawk (before --csv) and mawk cannot split correctly
- Aggregations that can run in parallel mode, where it reached about 20x gawk on the statistics task

## Skip it when

- Group-by over many keys, where it tied gawk
- Simple selects, sums and filters on TSV that tsv-utils covers, since tsv-utils was faster on one core
- You need full POSIX or gawk compatibility, or a binary you can build without a nightly toolchain and LLVM 12

## How it is fast

frawk type-checks the whole script and compiles it to machine code with LLVM or Cranelift instead of interpreting it, so numeric fields stay unboxed. Its CSV and TSV splitters use SIMD to find delimiters and parse only the columns the script reads, and with -pr or -pf it splits the input across worker threads and merges per-thread state at the end.

## What it costs

- Not a drop-in awk: types are inferred statically, so some programs behave differently (max() compared strings unless fields were forced numeric with +0)
- Maintenance has slowed; the LLVM 12 dependency makes building harder on current distributions
- Parallel mode needs scripts written to merge per-worker state (the PREPARE block)

## Problems with the evidence

- The numbers are from early 2021, with gawk 5.0/5.1 and mawk 1.3.4; gawk has since gained native CSV support (--csv in 5.3), which was not measured
- First-party benchmarks; the author asks readers to draw at most modest conclusions
- gawk ran with -b (no multibyte support), which the doc says helps gawk, sometimes by more than 2x
- Parallel select and filter do not preserve row order, so those parallel rows are not like-for-like
- frawk's times include compiling the script; on small inputs that cost is not amortised (not measured)

## Evidence

<details>
<summary>35 quotes from the sources, checked 2026-12-08</summary>

> All benchmark numbers report the minimum wall time across 5 iterations per hardware configuration, along with the composite system and user times for that invocation as reported by the `time` command.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> **MacOS (Newer Hardware)** This is a 16-inch Macbook Pro running MacOS Big Sur 11.2.1 with an 8-core i9 clocked at 2.3GHz, boosting up to 4.8GHz.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> **Linux (Older Hardware)** This is a dual-socket workstation with 2 8-core Xeon 2620v4 CPUs clocked at 2.2 GHz or so and boosting up to 2.9GHz on a single core, with 64GB of RAM.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> The machine is running Ubuntu 18.04 with a 4.15 kernel.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> All benchmarks include `frawk`, of course; in this case both the `use_jemalloc` and `allow_avx2` features were enabled.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> I used mawk v1.3.4 on MacOS and Linux. The Linux copy is   compiled from source with -march=native.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> I   used gawk v5.0.1 on MacOS and gawk v5.1 on Linux. All `gawk` invocations use the   `-b` flag, which disables multibyte character support.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> gawk performs substantially better with this option   enabled (sometimes >2x).
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> This is a 7 million-row file and both CSV and TSV   versions of the file are roughly 5.2GB, uncompressed.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> This   file is a little over 36 million rows; the CSV version is 8.9GB, and the TSV   version is 7.9GB.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | mawk | TSV | 42.0s (40.5s + 1.5s) | 187.81 MB/s | 10.8s (9.8s + 1.0s) | 478.38 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | TSV | 14.0s (12.7s + 1.3s) | 562.60 MB/s | 10.4s (9.6s + 0.9s) | 496.07 MB/s | | tsv-utils | TSV | 5.6s (5.0s + 0.6s) | 1397.24 MB/s | 2.7s (2.2s + 0.4s) | 1953.39 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | frawk (llvm) | TSV | 10.0s (9.0s + 1.0s) | 790.27 MB/s | 3.1s (2.5s + 0.6s) | 1650.23 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | mawk | TSV | 54.9s (53.0s + 1.9s) | 143.74 MB/s | 10.5s (9.1s + 1.4s) | 491.41 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | TSV | 23.1s (21.7s + 1.4s) | 341.23 MB/s | 11.4s (10.4s + 0.9s) | 456.21 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | frawk (llvm) | TSV | 14.7s (13.2s + 1.5s) | 536.59 MB/s | 4.6s (3.8s + 0.9s) | 1119.42 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | TSV | 1m13.3s (1m11.9s + 1.4s) | 107.69 MB/s | | mawk | TSV | 1m12.6s (1m11.1s + 1.5s) | 108.73 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | frawk (llvm) | TSV | 12.5s (11.5s + 1.0s) | 631.23 MB/s | | frawk (llvm, parallel) | CSV | 5.1s (23.6s + 1.2s) | 1762.30 MB/s | | frawk (llvm, parallel) | TSV | 3.6s (16.4s + 1.1s) | 2178.20 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | TSV | 1m14.4s (1m12.8s + 1.6s) | 106.05 MB/s | | mawk | TSV | 1m23.3s (1m21.4s + 1.9s) | 94.75 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | frawk (llvm) | TSV | 18.7s (17.0s + 1.7s) | 422.67 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | TSV | 7.9s (7.1s + 0.9s) | 654.26 MB/s | | mawk | CSV | 8.4s (7.4s + 1.0s) | 612.83 MB/s | | mawk | TSV | 8.4s (7.4s + 1.0s) | 616.85 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | frawk (llvm) | TSV | 3.2s (2.7s + 0.7s) | 1598.78 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | tsv-utils | TSV | 2.0s (1.6s + 0.4s) | 2589.22 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | TSV | 9.4s (8.4s + 1.0s) | 551.01 MB/s | | mawk | CSV | 8.3s (7.0s + 1.3s) | 621.14 MB/s | | mawk | TSV | 8.1s (7.0s + 1.1s) | 638.68 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | frawk (llvm) | TSV | 4.6s (4.0s + 0.9s) | 1115.08 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | TSV | 8.2s (7.4s + 0.9s) | 630.52 MB/s | | mawk | CSV | 10.1s (9.1s + 1.0s) | 511.25 MB/s | | mawk | TSV | 10.0s (9.0s + 1.0s) | 517.69 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | frawk (llvm) | TSV | 3.1s (2.6s + 0.7s) | 1684.04 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | TSV | 14.8s (13.5s + 1.3s) | 534.48 MB/s | | mawk | TSV | 42.1s (40.6s + 1.5s) | 187.61 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | frawk (llvm) | TSV | 14.8s (13.8s + 1.0s) | 534.66 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | tsv-utils | TSV | 4.9s (4.3s + 0.6s) | 1614.16 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | TSV | 23.5s (21.9s + 1.6s) | 335.70 MB/s | | mawk | TSV | 50.6s (48.5s + 2.1s) | 155.86 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | frawk (llvm) | TSV | 22.1s (20.5s + 1.6s) | 356.80 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> I encourage everyone reading this document to draw at most modest conclusions based on the numbers below.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> running the `select` > script in parallel mode does not preserve the original ordering of the rows in > the input file.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> I've had much less time over the last 1-2 years to devote to bug fixes and feature requests for frawk.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/README.md)

</details>

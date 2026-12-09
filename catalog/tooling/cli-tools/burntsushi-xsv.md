# xsv (CSV command-line toolkit)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Unlicense OR MIT` · 🔴 abandoned

> BurntSushi's CSV slicing, statistics and join toolkit, now unmaintained; about 2x faster than awk on column statistics in an independent run, roughly even on plain selects.

| | |
|---|---|
| **Beats** | csvkit (Python) for the README's statistics claim; gawk and mawk running equivalent Awk scripts in frawk's independent benchmarks |
| **Claimed result** | xsv README: xsv stats --everything on worldcitiespop.csv (3173958 rows) takes about 12 seconds, about 8 seconds with an index (built in less than 2 seconds), while csvkit takes about 2 minutes for similar statistics, roughly 10x (derived from page data). frawk benchmarks (independent), xsv 0.13.0 on CSV vs gawk and mawk on TSV: summary statistics of a 36-million-row file 34.7s vs 1m13.3s and 1m12.6s on macOS, 34.2s vs 1m14.4s and 1m23.3s on Linux; select 3 columns of a 7-million-row file 5.4s vs 7.9s (gawk) and 8.4s (mawk) on macOS, 8.1s vs 9.4s and 8.3s on Linux (CSV for all three). That is 1.0x to 2.4x faster than awk (derived from page data). frawk (LLVM, one thread) did the macOS select in 3.8s and tsv-utils in 2.0s. |
| **Workload** | Summary statistics over every column of a 3.2-million-row CSV (README); in frawk's benchmarks, sum/mean/min/max/length statistics of two columns of the 36-million-row TREE_GRM_ESTN file, and selecting three fields from the 7-million-row HEPMASS all_train file, output to /dev/null |
| **Metric** | time |
| **Hardware** | frawk's runs: 16-inch MacBook Pro with an 8-core i9 at 2.3 GHz; dual Xeon 2620v4 workstation with 64 GB RAM. README anecdote: not stated |
| **OS** | macOS Big Sur 11.2.1 and Ubuntu 18.04 (frawk's runs) |
| **Toolchain** | xsv 0.13.0; gawk 5.0.1 / 5.1 with -b; mawk 1.3.4 |
| **Measured** | 2021-02 |
| **Last commit** | 2025-04-24 |
| **Platforms** | Linux, macOS and Windows binaries (last release 0.13.0, 2018) |
| **Install** | cargo install xsv (unmaintained; the README recommends qsv or xan instead) |
| **Links** | [repository](https://github.com/BurntSushi/xsv) · [documentation](https://docs.rs/crate/xsv/latest) · [benchmark](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md) |

## Verdict

The README's only comparison is a rounded 2014 anecdote: about 12 seconds (8 with an index) for xsv stats against about 2 minutes for csvkit, with no versions. In frawk's 2021 benchmarks xsv 0.13.0 computed column statistics about 2.1x to 2.4x faster than gawk and mawk but selected columns barely faster than mawk on Linux (8.1s vs 8.3s), and frawk and tsv-utils beat it. xsv is unmaintained; its author now points users to qsv or xan.

**Why tier B:** The awk comparisons come from frawk's benchmark doc, independent of xsv's author, with machines and versions stated and scripts published. The csvkit claim is first-party, approximate and unversioned.

## Use it when

- Existing scripts already depend on it and work; for new work its author recommends qsv or xan, which descend from it

## Skip it when

- New projects: it is unmaintained and last released in 2018
- Simple column selection on large files, where it was no faster than mawk on Linux and slower than tsv-utils and frawk

## How it is fast

It parses with the csv crate, which reads records into reused buffers through a DFA without allocating per field, and an optional index of record offsets lets slice and stats jump into the file or split it across threads.

## What it costs

- Unmaintained: no fixes or new features since 2018
- A fixed menu of commands; anything else needs another tool

## Problems with the evidence

- The csvkit comparison is from 2014, rounded ("about"), single-run and unversioned; csvkit has changed a lot since
- In frawk's runs xsv read CSV while gawk and mawk read TSV for the statistics task, because the file had quoted fields
- gawk ran with -b, which helps it
- The benchmarks are frawk's, designed to show frawk; xsv appears only where it could express the task

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> # `xsv` is now unmaintained  In lieu of `xsv`, I'd recommend either [qsv](https://github.com/dathere/qsv) or [xan](https://github.com/medialab/xan).
>
> — [github.com/BurntSushi/xsv/blob/f4304660231d7907798e831411871d2679d3…](https://github.com/BurntSushi/xsv/blob/f4304660231d7907798e831411871d2679d335c3/README.md)

> So, this command takes about 12 seconds to run on my machine, but we can speed it up by creating an index and re-running the command:
>
> — [github.com/BurntSushi/xsv/blob/f4304660231d7907798e831411871d2679d3…](https://github.com/BurntSushi/xsv/blob/f4304660231d7907798e831411871d2679d335c3/README.md)

> Which cuts it down to about 8 seconds on my machine. (And creating the index takes less than 2 seconds.)  Notably, the same type of "statistics" command in another [CSV command line toolkit](https://csvkit.readthedocs.io/) takes about 2 minutes to produce similar statistics on the same data set.
>
> — [github.com/BurntSushi/xsv/blob/f4304660231d7907798e831411871d2679d3…](https://github.com/BurntSushi/xsv/blob/f4304660231d7907798e831411871d2679d335c3/README.md)

> $ xsv count worldcitiespop.csv 3173958
>
> — [github.com/BurntSushi/xsv/blob/f4304660231d7907798e831411871d2679d3…](https://github.com/BurntSushi/xsv/blob/f4304660231d7907798e831411871d2679d335c3/README.md)

> I used xsv   v0.13.0 on both platforms
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> This is a 7 million-row file and both CSV and TSV   versions of the file are roughly 5.2GB, uncompressed.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> This   file is a little over 36 million rows; the CSV version is 8.9GB, and the TSV   version is 7.9GB.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | TSV | 1m13.3s (1m11.9s + 1.4s) | 107.69 MB/s | | mawk | TSV | 1m12.6s (1m11.1s + 1.5s) | 108.73 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | xsv | CSV | 34.7s (33.6s + 1.1s) | 258.14 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | TSV | 1m14.4s (1m12.8s + 1.6s) | 106.05 MB/s | | mawk | TSV | 1m23.3s (1m21.4s + 1.9s) | 94.75 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | xsv | CSV | 34.2s (32.5s + 1.7s) | 261.54 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | CSV | 7.9s (7.0s + 0.9s) | 657.00 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | mawk | CSV | 8.4s (7.4s + 1.0s) | 612.83 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | frawk (llvm) | CSV | 3.8s (3.2s + 0.7s) | 1373.59 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | tsv-utils | TSV | 2.0s (1.6s + 0.4s) | 2589.22 MB/s | | xsv | CSV | 5.4s (4.8s + 0.6s) | 961.28 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | gawk | CSV | 9.4s (8.3s + 1.1s) | 550.72 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | mawk | CSV | 8.3s (7.0s + 1.3s) | 621.14 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> | xsv | CSV | 8.1s (7.2s + 0.9s) | 642.73 MB/s |
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

> Benchmarks for the `TREE_GRM_ESTN` dataset are not run on CSV input with   `mawk` or `gawk`, as it contains quoted fields and these utilities do   not handle CSV escaping out of the box.
>
> — [github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e60…](https://github.com/ezrosent/frawk/blob/d548b159a5a76c12de508f8bf415fdc09e609f0a/info/performance.md)

</details>

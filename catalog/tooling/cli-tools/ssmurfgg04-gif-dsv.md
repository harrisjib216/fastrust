# dsv (maintained xsv fork with Parquet and JSONL)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Unlicense/MIT` · 🟢 active

> Maintained xsv fork adding Parquet/JSONL; 1.1-1.5x faster than xsv 0.13.0 on sort, frequency and stats, level or slightly slower elsewhere.

| | |
|---|---|
| **Beats** | xsv 0.13.0 (BurntSushi's original, unmaintained) |
| **Claimed result** | i5-4210M, worldcitiespop_mil.csv, best of 10 (xsv vs dsv): count 129.2 vs 134.1 ms (0.96); select 211.1 vs 201.4 ms (1.05); search 163.4 vs 182.7 ms (0.89); sort 2.71 vs 2.35 s (1.15); sort -N 0.85 vs 0.61 s (1.39); frequency 3.83 vs 3.44 s (1.11); stats 1.42 vs 0.96 s (1.48); flatten 4.36 vs 4.69 s (0.93) |
| **Workload** | xsv commands over worldcitiespop_mil.csv (47.7 MB, 1,000,000 rows, 7 columns) held in the page cache |
| **Metric** | Wall time (hyperfine minimum of 10 runs) |
| **Hardware** | Intel i5-4210M (2 cores, 4 threads), 16 GB RAM, HDD |
| **Toolchain** | --release with lto = "thin", codegen-units = 1 (dsv); --release (xsv 0.13.0) |
| **Last commit** | 2026-10-09 |
| **Platforms** | Linux, macOS and Windows (crates.io, cargo-binstall, Homebrew tap, AUR) |
| **Install** | cargo install dsv |
| **Links** | [repository](https://github.com/ssmurfgg04-gif/dsv) · [benchmark](https://github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be96304281054/BENCHMARKS.md) |

## Verdict

The claim is modest and the head-to-head supports it: on xsv's own 47.7 MB worldcitiespop benchmark file, on the same laptop, dsv was faster on stats (0.96 vs 1.42 s, 1.48x), numeric sort (0.61 vs 0.85 s, 1.39x), sort (1.15x) and frequency (1.11x), tied on count and select, and slower on search (0.89x) and flatten (0.93x). The page calls the figures unscientific and attributes the gains to newer csv and regex crates and LTO rather than algorithmic changes. Its comparison with xsv's 2016 published numbers on a different machine is not like-for-like and is ignored here.

**Why tier C:** First-party hyperfine runs (2 warmups, 10 runs, best time) with the machine, dataset and commands stated; one old laptop, and minimum rather than mean times.

## Use it when

- You use xsv and want a maintained drop-in with Parquet and JSONL input and output

## Skip it when

- You expect a large speedup over xsv: gains are up to 1.5x on a few commands

## How it is fast

It keeps xsv's design (csv crate streaming, optional indexes for random access) and gains mostly from newer csv and regex crate versions and a release profile with thin LTO and a single codegen unit.

## What it costs

- Larger binary and dependency tree with Arrow/Parquet support

## Problems with the evidence

- Single old dual-core laptop; minimum times; described by the author as unscientific
- The cross-machine comparison with xsv's 2016 published numbers is not like-for-like

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Modern fork of [BurntSushi/xsv](https://github.com/BurntSushi/xsv)
>
> — [github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be963…](https://github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be96304281054/README.md)

> dsv beats upstream xsv on the same hardware on`sort`, numeric`sort`,`frequency`, and`stats` (up to 48% faster), and ties on`count`/`select`.
>
> — [github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be963…](https://github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be96304281054/README.md)

> (47.7 MB, 1,000,000 rows, 7 columns)
>
> — [github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be963…](https://github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be96304281054/BENCHMARKS.md)

> Both binaries built in `--release` on an Intel i5-4210M (2 cores, 4 threads), 16 GB RAM, mechanical HDD, input cached in page cache.
>
> — [github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be963…](https://github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be96304281054/BENCHMARKS.md)

> count           129.2 ms   134.1 ms   0.96      xsv (tie) select          211.1 ms   201.4 ms   1.05      dsv (tie) search          163.4 ms   182.7 ms   0.89      xsv sort            2.71  s    2.35  s    1.15      dsv sort -N         0.85  s    0.61  s    1.39      dsv frequency       3.83  s    3.44  s    1.11      dsv stats           1.42  s    0.96  s    1.48      dsv flatten         4.36  s …
>
> — [github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be963…](https://github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be96304281054/BENCHMARKS.md)

> head-to-head comparison against upstream `xsv` v0.13.0
>
> — [github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be963…](https://github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be96304281054/BENCHMARKS.md)

> These are some very basic and unscientific benchmarks
>
> — [github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be963…](https://github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be96304281054/BENCHMARKS.md)

> - dsv is built with `lto = "thin"`, `strip = "symbols"`, `codegen-units = 1`   and newer versions of csv/regex than upstream xsv
>
> — [github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be963…](https://github.com/ssmurfgg04-gif/dsv/blob/45b3a87ec9ead53755fe5aeb3d2be96304281054/BENCHMARKS.md)

</details>

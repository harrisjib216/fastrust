# hist (hist-rs, counting unique lines)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> A CLI that replaces sort | uniq -c | sort -n with one hash-counting pass; about 24x faster than the pipeline in the default locale and about 5x faster than it with LC_ALL=C on a 1M-line file.

| | |
|---|---|
| **Beats** | The shell pipeline sort <file \| uniq -c \| sort -n with coreutils sort and uniq in the default locale (the README also times it with LC_ALL=C, with uutils coreutils, and an awk counting one-liner) |
| **Claimed result** | hyperfine mean, count unique lines of a 1M-line FASTQ file and sort by count: hist 231.5 ms; coreutils sort \| uniq -c \| sort -n in the default locale 5637.6 ms (24.35x), the same with LC_ALL=C 1219.5 ms (5.27x); awk 1265.4 ms (5.47x); uutils coreutils pipeline 890.1 ms (3.84x); cuniq 561.9 ms (2.43x); huniq 2814.8 ms (12.16x). Deduplicating the stream: hist 180.6 ms vs awk 1307.1 ms (7.24x) and ripuniq 215.5 ms (1.19x) |
| **Workload** | nucgen generates a random 1,000,000-line FASTQ file (reads of length 20); each tool reads it on stdin and writes the counted (or deduplicated) lines to a file. hyperfine with 10 warmup runs reports mean, min and max. |
| **Metric** | time |
| **Hardware** | MacBook M3 Pro |
| **OS** | macOS |
| **Toolchain** | cargo install hist-rs with the crate's release profile (lto = true, codegen-units = 1); rustc version not stated |
| **Measured** | 2025-10 |
| **Last commit** | 2025-12-08 |
| **Platforms** | Any platform Rust targets (a plain CLI reading stdin or a file) |
| **Install** | cargo install hist-rs (the binary is called hist) |
| **Links** | [repository](https://github.com/noamteyssier/hist-rs) · [documentation](https://docs.rs/crate/hist-rs/latest) · [benchmark](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/README.md) |

## Verdict

The 25x headline is real but is against sort in the default locale, where collation dominates; with LC_ALL=C, the standard fix, the same pipeline takes 1219.5 ms against hist's 231.5 ms, about 5.3x, and a one-line awk hash count is about 5.5x slower (derived from page data). hist is the fastest tool in both tables, but the realistic margin over a tuned shell pipeline is around 5x, on one synthetic 1M-line FASTQ file measured on one laptop.

**Why tier A:** First-party, but the justfile has the exact hyperfine commands for every competitor, the machine (MacBook M3 Pro) is named and the release profile (LTO, one codegen unit) is in Cargo.toml; the rustc version is not stated.

## Use it when

- Counting or deduplicating lines in large logs or sequence files where you would otherwise write sort | uniq -c | sort -n
- Pipelines that run in a UTF-8 locale and pay for collation you don't need
- You also want filtering, thresholds or regex substitution in the same pass (-e, -i, -m, -s)

## Skip it when

- The input has mostly unique lines and doesn't fit in memory: hist keeps every unique line in a hash map, where sort spills to disk
- You already run the pipeline with LC_ALL=C or use awk's hash counting; the remaining gain is about 5x, not 25x
- Scripts must run on machines where only POSIX tools are guaranteed

## How it is fast

Instead of sorting every line, then collapsing runs, then sorting again, hist reads the input once with bstr's byte-line reader, counts lines in a hashbrown HashMap keyed by byte slices (no UTF-8 validation, no per-line String), and only sorts the unique entries at the end with sort_unstable_by. Locale-aware collation, which makes GNU sort slow by default, never happens.

## What it costs

- Memory grows with the number of distinct lines; sort can do an external merge instead
- Output ordering is by count (or key) with ties in hash order, not the byte order of sort

## Problems with the evidence

- One synthetic input (random FASTQ, where every record repeats the same '+' separator line) on one laptop; no other line distributions or file sizes are measured
- The naive baseline runs sort in the default locale; on macOS the README labels it coreutils, but the sort that actually ran is not shown
- First-party benchmark; the README's numbers were last updated in October 2025

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> I use [`nucgen`](https://crates.io/crates/nucgen) to generate a random 1M line [FASTQ file](https://en.wikipedia.org/wiki/FASTQ_format) and pipe it into different tools to compare their throughput with [`hyperfine`](https://lib.rs/crates/hyperfine).
>
> — [github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf24178…](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/README.md)

> I am measuring the performance of equivalent `sort <file | uniq -c | sort -n` functionality.
>
> — [github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf24178…](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/README.md)

> > Measured on MacBook M3 Pro
>
> — [github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf24178…](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/README.md)

> | `hist` | 231.5 ± 4.6 | 226.4 | 243.8 | 1.00 | | `cuniq` | 561.9 ± 12.4 | 538.2 | 576.9 | 2.43 ± 0.07 | | `naive-rust` | 890.1 ± 4.5 | 883.6 | 897.5 | 3.84 ± 0.08 |
>
> — [github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf24178…](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/README.md)

> | `naive-no-locale` | 1219.5 ± 28.7 | 1188.2 | 1276.6 | 5.27 ± 0.16 | | `awk` | 1265.4 ± 7.1 | 1254.5 | 1278.5 | 5.47 ± 0.11 | | `huniq` | 2814.8 ± 67.8 | 2735.9 | 2951.7 | 12.16 ± 0.38 |
>
> — [github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf24178…](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/README.md)

> | `naive` | 5637.6 ± 67.2 | 5527.9 | 5781.1 | 24.35 ± 0.56 |
>
> — [github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf24178…](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/README.md)

> | `hist` | 180.6 ± 5.8 | 167.2 | 188.9 | 1.00 | | `ripuniq` | 215.5 ± 4.7 | 210.4 | 226.2 | 1.19 ± 0.05 | | `awk` | 1307.1 ± 20.0 | 1289.3 | 1357.0 | 7.24 ± 0.26 |
>
> — [github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf24178…](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/README.md)

> -n "naive-no-locale" "export LC_ALL=C; sort < {{input_file}} | uniq -c | sort -n >{{output_file}}"
>
> — [github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf24178…](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/justfile)

> -n "naive" "export LC_ALL=; sort < {{input_file}} | uniq -c | sort -n >{{output_file}}"
>
> — [github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf24178…](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/justfile)

> nucgen -n 1000000 -l 20 {{input_file}}
>
> — [github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf24178…](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/justfile)

> [profile.release] lto = true codegen-units = 1
>
> — [github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf24178…](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/Cargo.toml)

> type Map<'a> = HashMap<&'a [u8], usize>;
>
> — [github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf24178…](https://github.com/noamteyssier/hist-rs/blob/f475ea916b0a6faf01507bdbf2417853ec6cee4b/src/main.rs)

</details>

# topfew-rs (top-N field counter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Rust port of Tim Bray's topfew log counter; its 2.9x and 6.7x speedups were measured against the 2020 Go version, which has since adopted the same parallel design.

| | |
|---|---|
| **Beats** | Tim Bray's Go topfew as it was in 2020 (and the awk \| sort \| uniq -c \| sort -rn \| head pipeline it replaces) |
| **Claimed result** | First Rust version 2.9x faster than the Go implementation; later main around 6.7x faster (both against the Go topfew of that time) |
| **Workload** | Counting the most frequent values of selected fields in a large log file (an access_log-style top-N) |
| **Metric** | Wall-clock time ratio |
| **Toolchain** | Release profile with lto = "fat", codegen-units = 1 (rustc version not stated) |
| **Measured** | 2020 |
| **Last commit** | 2026-04-16 |
| **Platforms** | Any Rust target |
| **Install** | cargo install topfew (binary: tf) |
| **Links** | [repository](https://github.com/djc/topfew-rs) · [documentation](https://docs.rs/topfew) · [benchmark](https://github.com/djc/topfew-rs/blob/609b55a76fc38de06df8c0d0e9dcedd49cfbe8b2/README.md) |

## Verdict

The README says the first Rust version was 2.9x faster than Tim Bray's Go implementation and a later main about 6.7x faster, with no table, machine or date. Those figures are against the 2020 Go version. The Go tool has since been rebuilt around splitting a named file into segments processed by parallel threads, an approach Bray says came chiefly from this port's author, so the published multiples no longer describe the current pair. No newer head-to-head numbers are published.

**Why tier C:** First-party multiples in the README with no benchmark command, data set or hardware.

## Use it when

- Replacing an awk | sort | uniq -c | sort -rn | head pipeline over big log files

## Skip it when

- You already use the Go topfew 1.x, which now also processes segments in parallel and adds grep, vgrep and sed filters
- Input arrives on stdin, where neither tool can split the file

## How it is fast

Splits the input file into one byte-range chunk per available core and counts keys in each chunk on rayon, using FxHash maps and inline small strings for keys, then merges the per-chunk counts.

## What it costs

- Fewer options than the current Go tool (no grep/vgrep/sed filters)

## Problems with the evidence

- The 2.9x and 6.7x figures are against the 2020 Go implementation and come with no data set, machine or command
- Go topfew 1.0 adopted segment-parallel processing, crediting this port's author, so the gap is likely much smaller now

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> The initial Rust version was 2.9x faster than Tim's Go implementation; current main appears to be around 6.7x faster thanks to some additional optimizations.
>
> — [github.com/djc/topfew-rs/blob/609b55a76fc38de06df8c0d0e9dcedd49cfbe…](https://github.com/djc/topfew-rs/blob/609b55a76fc38de06df8c0d0e9dcedd49cfbe8b2/README.md)

> size / available_parallelism()?.get() as u64,
>
> — [github.com/djc/topfew-rs/blob/609b55a76fc38de06df8c0d0e9dcedd49cfbe…](https://github.com/djc/topfew-rs/blob/609b55a76fc38de06df8c0d0e9dcedd49cfbe8b2/src/chunks.rs)

> If a file name is specified then **topfew**, rather than reading it from end to end, will divide it into segments and process it in multiple parallel threads.
>
> — [github.com/timbray/topfew/blob/8d90efa782221e167611676b130aa672990f…](https://github.com/timbray/topfew/blob/8d90efa782221e167611676b130aa672990f77a6/README.md)

> Tim Bray created version 0.1 of Topfew, and the path toward 1.0 was based chiefly on ideas stolen from Dirkjan Ochtman and contributed by Simon Fell.
>
> — [github.com/timbray/topfew/blob/8d90efa782221e167611676b130aa672990f…](https://github.com/timbray/topfew/blob/8d90efa782221e167611676b130aa672990f77a6/README.md)

</details>

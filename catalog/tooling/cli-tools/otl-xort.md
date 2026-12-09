# xort (parallel sort, against GNU sort)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Parallel, GNU-flag-compatible sort with byte-identical C-locale output: 1.7-2.4x faster than GNU sort on 4 cores, plus CSV, JSONL and top-N modes.

| | |
|---|---|
| **Beats** | GNU coreutils sort 9.4 under LC_ALL=C, using all cores |
| **Claimed result** | 4-core Xeon @ 2.80GHz, LC_ALL=C, hyperfine: 10M ints -n 4.81 s vs 2.03 s (2.37×); 10M decimals 4.92 s vs 2.32 s (2.12×); 8M text lines 2.15 s vs 1.23 s (1.74×); -u 2.54 s vs 1.54 s (1.65×); top-100 2.12 s vs 0.64 s (3.33×, against full sort); external -S 4M on 10M rows 8.080 s vs 5.794 s |
| **Workload** | In-memory sorts of 1M-100M generated integers, decimals and text lines across several distributions, field-key sorts, and an external merge sort with a 4 MB memory budget |
| **Metric** | wall time (hyperfine mean of 3 runs after a warm-up) |
| **Hardware** | Intel Xeon Processor @ 2.80GHz, 4 cores, 15.7 GiB RAM (virtual machine, ext4) |
| **OS** | Linux 6.18.5 |
| **Toolchain** | Release profile with thin LTO and codegen-units = 1; GNU sort 9.4; hyperfine 1.20.0 |
| **Measured** | 2026-07 |
| **Last commit** | 2026-07-08 |
| **Platforms** | Unix-like systems; single binary |
| **Install** | cargo install xort |
| **Links** | [repository](https://github.com/otl/xort) · [documentation](https://docs.rs/xort) · [benchmark](https://github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/benchmarks/results.md) |

## Verdict

With both tools in the C locale on the same 4 cores and output checked byte-identical, xort sorted 10M integers 2.37x faster, 8M text lines 1.74x faster and an external (-S 4M) sort of 10M ints 1.39x faster (derived from page data). The README deliberately avoids GNU sort's slow UTF-8 collation, so these are conservative; multi-key -k sorts are only on par.

**Why tier A:** First-party, but the hyperfine script that generates the results file is in the repository, the CPU, core count, kernel and tool versions are recorded, outputs are verified identical before timing, and the release profile is in Cargo.toml; only 3 timed runs per case.

## Use it when

- Large sort pipelines in scripts where GNU sort is the bottleneck
- You want sort | head, sort | uniq -c, CSV or JSONL sorting in one tool

## Skip it when

- Locale-aware collation: xort compares bytes like LC_ALL=C
- Multi-key -k sorts, where it measured roughly on par with GNU

## How it is fast

It sorts in parallel across all cores, compares raw bytes, extracts each key once up front (decorate-sort-undecorate) instead of re-parsing per comparison, and for -n on exact i64 values switches to a stable LSD radix sort; --top N does bounded selection instead of a full sort.

## What it costs

- Uses every core by default, which may contend with other work in a pipeline

## Problems with the evidence

- One 4-core VM, 3 runs per case
- The --top 3.33x compares bounded selection with a full sort
- Single author; young project with few releases

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Measured with [`hyperfine`](https://github.com/sharkdp/hyperfine) against **GNU coreutils sort 9.4**. To be fair, **both tools run under `LC_ALL=C` and use all cores** — we deliberately do *not* exploit GNU sort's much larger slowdown in a UTF-8 locale. Output is verified **byte-identical** to GNU.
>
> — [github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/R…](https://github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/README.md)

> | Numeric, 10M ints (`-n`) | 4.81 s | **2.03 s** | **2.37×** | | Float, 10M decimals (`-n`) | 4.92 s | **2.32 s** | **2.12×** | | Text, 8M lines | 2.15 s | **1.23 s** | **1.74×** | | Unique text, 8M lines (`-u`) | 2.54 s | **1.54 s** | **1.65×** | | Top-100, 10M ints (`--top 100`) | 2.12 s | **0.64 s** | **3.33×** |
>
> — [github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/R…](https://github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/README.md)

> multi-key sorts (e.g. `-k2,2 -k3,3n`) land **roughly on par** with GNU
>
> — [github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/R…](https://github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/README.md)

> | CPU | Intel(R) Xeon(R) Processor @ 2.80GHz | | Cores | 4 | | RAM | 15.7 GiB | | Kernel | Linux 6.18.5 |
>
> — [github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/b…](https://github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/benchmarks/results.md)

> - 3 timed runs, 1 warmup (page cache primed); inputs are regular files.
>
> — [github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/b…](https://github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/benchmarks/results.md)

> | `GNU sort -S 4M` | 8.080 ± 0.052 | 8.024 | 8.126 | 3.67 ± 0.17 | | `xort -S 4M (external)` | 5.794 ± 0.102 | 5.679 | 5.873 | 2.63 ± 0.13 |
>
> — [github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/b…](https://github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/benchmarks/results.md)

> Forced spill with `-S 4M` on 10000000 rows
>
> — [github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/b…](https://github.com/otl/xort/blob/b5f4307581478c4a0fd5cc1a94a7aacbbb5d09fd/benchmarks/results.md)

</details>

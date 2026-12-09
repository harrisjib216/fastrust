# rust-sort / gnu-sort crate (sort(1) rewrite, against 'GNU sort')

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Parallel sort(1) rewrite whose '33x faster than GNU sort' was measured against macOS's BSD system sort; against uutils it is 0.6-3x.

| | |
|---|---|
| **Beats** | Labelled GNU sort, but measured as macOS's system /usr/bin/sort; uutils (rust_coreutils) sort alongside |
| **Claimed result** | 10M lines, 'GNU sort' (macOS system sort) vs uutils vs rust-sort: numeric 6.21s vs 0.77s vs 0.45s (13.8x / 1.7x); text 6.00s vs 0.75s vs 0.43s (14.0x / 1.7x); unique 2.50s vs 0.39s vs 0.55s (4.5x / 0.7x); stable 3.28s vs 0.31s vs 0.55s (6.0x / 0.6x); 1M numeric 1.00s vs 0.08s vs 0.03s (33.3x) |
| **Workload** | Sorting 100K-10M generated lines with -n, -r, -u, -f, -R, -s, -g and combinations |
| **Metric** | wall time of a single run (/usr/bin/time, 0.01 s resolution) |
| **Hardware** | Apple M2 Max (MacBook Pro), 32 GB RAM |
| **OS** | macOS 15.5 |
| **Measured** | 2024-12 |
| **Last commit** | 2025-09-11 |
| **Platforms** | Unix-like systems |
| **Install** | cargo install gnu-sort (or build from source; the binary is named sort) |
| **Links** | [repository](https://github.com/acefsm/rust_sort) · [documentation](https://docs.rs/gnu-sort) · [benchmark](https://github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217c602ce/README.md) |

## Verdict

The 'up to 33x faster than GNU sort' figures were measured on a Mac against the system sort, which the project's own benchmark script calls the BSD sort (it labels Homebrew's gsort as GNU), not GNU coreutils sort. Against an actual Rust sort(1), uutils, the same table shows 1.1-3x at 10M lines and slower results for -u and -s (0.7x and 0.6x), and the 100K-line rows are below the 0.01 s timer resolution. For reference, a fair same-locale, all-cores comparison with GNU sort in this catalog (xort) found about 1.7-2.4x.

**Why tier C:** First-party; the benchmark script and machine (Apple M2 Max, macOS 15.5) are given, but each case is a single /usr/bin/time run with 10 ms resolution and the reference tool is mislabelled.

## Skip it when

- Replacing GNU sort on Linux on the strength of these numbers: GNU sort was not what was measured

## How it is fast

Parallel sorting across all cores, byte comparisons in the C locale, and specialised numeric parsing; the BSD sort it was timed against is single-threaded and slow on large inputs.

## What it costs

- Locale-aware collation is experimental

## Problems with the evidence

- Reference tool is macOS's system sort, labelled GNU sort
- Single runs timed to 0.01 s; 100K-line ratios are below timer resolution
- Benchmark dated December 2024, before the crate's first release

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> **A blazingly fast, drop-in replacement for GNU sort with up to 33x performance improvements**
>
> — [github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217…](https://github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217c602ce/README.md)

> | 1M lines    | Numeric (`-n`) | 1.00s       | 0.08s          | **0.03s**     | **33.3x**         | **2.7x** |
>
> — [github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217…](https://github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217c602ce/README.md)

> | **10M lines**| **Numeric (`-n`)**| **6.21s**  | **0.77s**      | **0.45s**     | **13.8x**         | **1.7x** | | **10M lines**| **Text**   | **6.00s**  | **0.75s**      | **0.43s**     | **14.0x**         | **1.7x** |
>
> — [github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217…](https://github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217c602ce/README.md)

> | **10M lines**| **Unique (`-u`)**| **2.50s** | **0.39s**      | **0.55s**     | **4.5x**          | **0.7x** |
>
> — [github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217…](https://github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217c602ce/README.md)

> | **10M lines**| **Stable (`-s`)**| **3.28s** | **0.31s**      | **0.55s**     | **6.0x**          | **0.6x** |
>
> — [github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217…](https://github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217c602ce/README.md)

> - **Hardware**: Apple M2 Max (MacBook Pro), 32GB RAM - **OS**: macOS 15.5 (Sequoia)
>
> — [github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217…](https://github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217c602ce/README.md)

> - **Comparison tools**: GNU sort (system), rust_coreutils (from uutils project)
>
> — [github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217…](https://github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217c602ce/README.md)

> - GNU sort: System sort (macOS) - Date: December 2024
>
> — [github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217…](https://github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217c602ce/performance_comparison_table.md)

> $0 --add-sort "GNU:/usr/local/bin/gsort" --add-sort "BSD:/usr/bin/sort"
>
> — [github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217…](https://github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217c602ce/benchmark.sh)

> REFERENCE_SORT="sort"  # Use system sort as reference
>
> — [github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217…](https://github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217c602ce/benchmark.sh)

> /usr/bin/time -l $cmd > /dev/null
>
> — [github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217…](https://github.com/acefsm/rust_sort/blob/b28ba1e90d5cf017a8e6c5c22aebdf1217c602ce/benchmark.sh)

</details>

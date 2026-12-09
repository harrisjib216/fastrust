# pff (Pretty Fast Find)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Multithreaded breadth-first file finder: 7-10x faster than GNU find and 1.3-1.5x faster than fd on a warm llvm-project tree.

| | |
|---|---|
| **Beats** | GNU find 4.10.0; also fd 10.1.0 and bfs 4.0.4 |
| **Claimed result** | Ryzen 9800X3D, 543 results: pff 8.9 ms vs find 89.9 ms (10.10x slower), bfs 32.5 ms (3.65x slower), fd 13.2 ms (1.48x slower); 107410 results: pff 10.4 ms, find 8.64x slower, fd 1.50x slower. i5 9500T: pff 31.1 ms vs find 265.3 ms (8.53x slower) and fd 40.0 ms (1.29x slower); large search find 7.17x slower, fd 1.37x slower |
| **Workload** | Find file names matching a substring ('clang', 's') in the llvm-project 20.1.0 source tree (~150k files, ~14.5k directories), unsorted output, warm cache |
| **Metric** | wall time (hyperfine mean) |
| **Hardware** | AMD Ryzen 9800X3D with NM790 Gen4 NVMe SSD; Intel i5 9500T with SATA SSD |
| **OS** | Fedora Workstation; Fedora Server |
| **Toolchain** | cargo --release; rustc version not stated; hyperfine --warmup 250 |
| **Last commit** | 2025-05-16 |
| **Platforms** | Unix-like systems (benchmarked on Linux) |
| **Install** | cargo install --git https://github.com/pericles-tpt/pretty_fast_find (the pff crate on crates.io is an unrelated project) |
| **Links** | [repository](https://github.com/pericles-tpt/pretty_fast_find) · [benchmark](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md) |

## Verdict

In hyperfine runs over the llvm-project source tree on two machines, pff is 7.17-10.10x faster than GNU find and 1.29-1.50x faster than fd, for both a 543-result and a 107,410-result name search. The runs use a warm cache (250 warmup runs) and plain substring patterns, and the author notes the published numbers may not match the latest release.

**Why tier C:** First-party hyperfine output with tool versions, CPUs, disks and OS stated, on two machines; the rustc version is not stated.

## Use it when

- Interactive name searches over large source trees on a multi-core machine
- You want built-in sort, filter and labels without piping to sort

## Skip it when

- You rely on find's predicates (-mtime, -exec, -size) or fd's .gitignore handling
- Cold-cache or network filesystems: only warm-cache runs were measured

## How it is fast

Breadth-first, iterative traversal of directory lists split across rayon threads, with the name pattern matched by the regex crate; each thread prints and discards its results instead of collecting them.

## What it costs

- Uses more memory than find (about 14.5 MB vs 0.7 MB observed), and up to 60 MB when sorting

## Problems with the evidence

- Warm cache only (250 warmup runs)
- Author notes results may not match the latest release
- One directory tree and two simple patterns

## Evidence

<details>
<summary>27 quotes from the sources, checked 2026-12-09</summary>

> The following are the results of benchmarking this tool against `fd` (v10.1.0), `bfs` (v4.0.4) and `find` (v4.10.0).
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> ## Benchmarks (using `hyperfine`, with `--warmup 250`)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> - CPU: Ryzen 9800X3D (8C/16T, 96MB L3 cache)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> - CPU: Intel i5 9500T (6C/12T, 9MB L3 cache)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> #### Small Number of Results (543 results)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> #### Large Number of Results (107410 results)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> ##### find (10.10x slower)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> Time (mean ± σ):      89.9 ms ±   0.8 ms
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> ##### bfs (3.65x slower)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> Time (mean ± σ):      32.5 ms ±   1.4 ms
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> ##### fd (1.48x slower)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> Time (mean ± σ):      13.2 ms ±   0.8 ms
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> Time (mean ± σ):       8.9 ms ±   0.3 ms
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> ##### find (8.64x slower)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> ##### fd (1.50x slower)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> Time (mean ± σ):      10.4 ms ±   0.3 ms
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> ##### find (8.53x slower)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> Time (mean ± σ):     265.3 ms ±   1.5 ms
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> ##### fd  (1.29x slower)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> Time (mean ± σ):      40.0 ms ±   2.6 ms
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> Time (mean ± σ):      31.1 ms ±   0.6 ms
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> ##### find (7.17x slower)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> ##### fd (1.37x slower)
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> NOTE: These benchmarks are manually updated to reflect the state of the latest, performance altering, commit. As such, these results may not match the performance of the latest release.
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> | pff     | 14.5MB       | 1.00x                   |
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> | find    |  0.7MB       | 0.05x                   |
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/BENCHMARKS.md)

> It uses the `rayon` library to multi-thread those traversals up to a thread limit
>
> — [github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c9…](https://github.com/pericles-tpt/pretty_fast_find/blob/d3245d31682e3cd5034c98e4cd594b7b22ab0c8b/README.md)

</details>

# hunt (hunt-rs, parallel file finder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Opinionated multithreaded 'where did I put that file' search that runs 5-12x faster than GNU find on the author's machine, at the cost of find's predicates and actions.

| | |
|---|---|
| **Beats** | GNU find (findutils) searching by name, e.g. find ~/ -name SomeFile -print -quit |
| **Claimed result** | First occurrence under ~/: 180.2 ms vs find 2.219 s, '12.31 ± 0.64 times faster' (also 5.07x vs fd, 6.90x vs locate); all matches from /: 633.6 ms vs find 3.473 s, '5.48 ± 0.31 times faster' (2.29x vs fd) |
| **Workload** | Name search for 'SomeFile' on a system with about 2,762,223 files (including a network drive and an external drive): first exact match in a deeply nested hidden folder under ~/, and every name containing the pattern from / |
| **Metric** | mean wall time (hyperfine) |
| **OS** | Linux |
| **Measured** | 2023-05 |
| **Last commit** | 2025-07-06 |
| **Platforms** | Linux, macOS and Windows (prebuilt binaries) |
| **Install** | cargo install hunt (or cargo binstall hunt) |
| **Links** | [repository](https://github.com/LyonSyonII/hunt-rs) · [documentation](https://docs.rs/crate/hunt/latest) · [benchmark](https://github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da06384d391457/README.md) |

## Verdict

hyperfine output in the README shows hunt 12.31x faster than find for a first-match search under ~/ (180.2 ms vs 2.219 s) and 5.48x faster for a full search from / (633.6 ms vs 3.473 s); a multithreaded walk beating single-threaded find on a warm cache is expected and the gap is plausible. The win is for name-only searches: hunt has none of find's predicates, and the numbers are from one unspecified machine in May 2023.

**Why tier C:** First-party hyperfine runs with a benchmark script in the repository, but no CPU, disk, OS or rustc version is stated, and the README still points to a benchmarks.sh that has been replaced by benchmarks/run.

## Use it when

- Interactive name searches over a large home directory or whole filesystem
- You want results split into exact and partial matches

## Skip it when

- You need find's predicates (-mtime, -size, -exec, -newer) or regex matching
- Scripts that must run on systems where only POSIX find is available

## How it is fast

Walks directories in parallel on a rayon thread pool (with mimalloc and memchr substring matching) instead of find's single-threaded traversal, and only compares file names.

## What it costs

- Name matching only (contains/exact/starts/ends); no regex or metadata filters
- Output is sorted by default, so all results are collected before printing

## Problems with the evidence

- Benchmarks run on one unspecified machine with a warm cache; hardware and disk types are not given
- The --first benchmark depends on traversal order: find walks depth-first in directory order while hunt searches in parallel
- README refers to a benchmarks.sh file that no longer exists

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> 'hunt --hidden --first --exact SomeFile ~/' ran     5.07 ± 0.36 times faster than 'fd --hidden --no-ignore --glob --color=never --max-results=1 SomeFile ~/'     6.90 ± 0.30 times faster than 'locate -n 1 -A SomeFile'    12.31 ± 0.64 times faster than 'find ~/ -name SomeFile -print -quit 2>/dev/null'
>
> — [github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da0638…](https://github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da06384d391457/README.md)

> Benchmark 1: hunt --hidden --first --exact SomeFile ~/   Time (mean ± σ):     180.2 ms ±   7.4 ms
>
> — [github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da0638…](https://github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da06384d391457/README.md)

> Benchmark 3: find ~/ -name SomeFile -print -quit 2>/dev/null   Time (mean ± σ):      2.219 s ±  0.071 s
>
> — [github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da0638…](https://github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da06384d391457/README.md)

> Benchmark 1: hunt -H SomeFile /   Time (mean ± σ):     633.6 ms ±  25.1 ms
>
> — [github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da0638…](https://github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da06384d391457/README.md)

> Benchmark 3: find / -name "*SomeFile*"   Time (mean ± σ):      3.473 s ±  0.144 s
>
> — [github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da0638…](https://github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da06384d391457/README.md)

> 'hunt -H SomeFile /' ran   2.29 ± 0.09 times faster than 'fd -HI -c never SomeFile /'   5.48 ± 0.31 times faster than 'find / -name "*SomeFile*"'
>
> — [github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da0638…](https://github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da06384d391457/README.md)

> These are done in a system with approximately 2,762,223 files, with a network drive and an external one.
>
> — [github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da0638…](https://github.com/LyonSyonII/hunt-rs/blob/43703732a0f3ad2fe3c80110f0da06384d391457/README.md)

</details>

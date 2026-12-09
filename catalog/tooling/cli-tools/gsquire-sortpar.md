# sortpar (sp, parallel sort)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> In-memory parallel sort CLI (rayon par_sort) shown 5.9x faster than GNU sort, but against GNU sort's locale collation rather than the byte order sp itself produces.

| | |
|---|---|
| **Beats** | GNU sort (gsort --parallel=4) in a UTF-8 locale |
| **Claimed result** | sp big.txt 445.1 ms vs gsort --parallel=4 big.txt 2.604 s on a 6.2MB file; about 5.9x (derived from page data) |
| **Workload** | Sorting the lines of Peter Norvig's big.txt (6.2 MB) with default options |
| **Metric** | wall time (hyperfine mean) |
| **Measured** | 2018-08 |
| **Last commit** | 2018-08-29 |
| **Platforms** | Unix-like systems (whole input read into memory) |
| **Install** | cargo install sortpar |
| **Links** | [repository](https://github.com/gsquire/sortpar) · [benchmark](https://github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568ece2c/README.md) |

## Verdict

The 445 ms vs 2.604 s result on Norvig's 6.2 MB big.txt pits sortpar's plain byte-order comparison (a.cmp(b)) against GNU sort doing locale collation, which is slower and gives a different order. The author skipped LC_ALL=C on the reasoning that it would spare GNU sort UTF-8 decoding, but byte order is exactly what sp outputs, so the like-for-like run was never published. One 2018 run, machine not stated.

**Why tier C:** First-party hyperfine numbers for one file; code is public but the machine, OS and toolchain are not stated.

## Use it when

- You want a byte-order sort of a file that fits in memory and want all cores used

## Skip it when

- You need locale-aware ordering or GNU sort's key and field options
- Input does not fit in RAM: there is no external merge
- Compare against LC_ALL=C sort --parallel before switching

## How it is fast

Reads all lines into memory and sorts them with rayon's parallel sort using plain byte-wise string comparison, with no locale collation and no external merge.

## What it costs

- Whole input held in memory
- Unmaintained since 2018

## Problems with the evidence

- GNU sort ran without LC_ALL=C, so it did locale collation while sp compared bytes; outputs can differ
- One 6.2 MB file, machine not stated, 2018

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Benchmark #1: sp big.txt    Time (mean ± σ):     445.1 ms ±   7.6 ms
>
> — [github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568…](https://github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568ece2c/README.md)

> Benchmark #1: gsort --parallel=4 big.txt    Time (mean ± σ):      2.604 s ±  0.023 s
>
> — [github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568…](https://github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568ece2c/README.md)

> **WARNING**, the link leads to a 6.2MB file.
>
> — [github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568…](https://github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568ece2c/README.md)

> Why didn't I use `LC_ALL=C` for the GNU sort benchmark? Because it would be unfair to allow GNU sort to avoid the overhead of UTF-8 decoding.
>
> — [github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568…](https://github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568ece2c/README.md)

> Regular => a.cmp(b),
>
> — [github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568…](https://github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568ece2c/src/main.rs)

> lines.par_sort_unstable_by(|a, b| sort_closure(a, b, matches, &filters));
>
> — [github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568…](https://github.com/gsquire/sortpar/blob/8ff0cd5d505cc0af20b93edf0d492a72568ece2c/src/main.rs)

</details>

# jwalk (parallel directory walk)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Parallel, sorted, streaming directory walker on rayon; about 3.6x walkdir on deep trees with 8 threads, no faster on one thread.

| | |
|---|---|
| **Beats** | walkdir 2.2.8 (single-threaded), and ignore 0.4.7's parallel walker |
| **Claimed result** | About 4x walkdir speed for sorted results with metadata (author's tests). Linux source tree, sorted with metadata: 86.985 ms with 8 threads vs 310.26 ms for walkdir (3.6x, derived from page data); unsorted: 54.631 ms with 8 threads vs 134.28 ms for walkdir. Single-threaded jwalk is no faster: 141.66 ms vs 134.28 ms unsorted, 313.91 ms vs 310.26 ms sorted with metadata. Against ignore's parallel walker at 8 threads: 54.631 ms vs 70.848 ms unsorted, 86.985 ms vs 122.08 ms sorted with metadata. |
| **Workload** | Walk a checkout of the Linux kernel source tree, unsorted, sorted by name, and sorted with metadata loaded for each entry, at 1, 2 and 8 threads. |
| **Metric** | time |
| **Hardware** | iMac (Retina 5K, 27-inch, Late 2015) |
| **Measured** | 2019-06-10 |
| **Last commit** | 2026-08-05 |
| **Platforms** | Any target with std::fs and threads (uses rayon) |
| **Install** | cargo add jwalk |
| **Links** | [repository](https://github.com/Byron/jwalk) · [documentation](https://docs.rs/jwalk) · [benchmark](https://github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb128/benches/benchmarks.md) |

## Verdict

The README's "about 4x walkdir" works out to about 3.6x in the published table, and only with 8 threads against walkdir's one: run single-threaded, jwalk is slightly slower than walkdir. The only numbers are from 2019, on a 2015 iMac, for jwalk 0.4.

**Why tier C:** First-party. The criterion benchmark is in the repository and the machine is named, but no OS, rustc version or flags are stated, and the results have not been rerun since 2019.

## Use it when

- Walking large, deep trees (source checkouts, build outputs, home directories) where directory reads dominate
- You want ignore-style parallelism but walkdir's sorted, streaming iterator API, or a hook to sort, filter and skip entries per directory

## Skip it when

- Single-threaded or small trees: one thread measured 141.66 ms vs walkdir's 134.28 ms
- Reading one directory with many files, which the README says the per-directory parallelism doesn't help
- You need .gitignore handling, which the ignore crate's walker provides

## How it is fast

Each directory is read as a separate rayon task, so many read_dir and metadata calls are in flight at once across the thread pool, while results are reordered and streamed back through an iterator in walkdir's depth-first, optionally sorted order. Parallelism is per directory, so it helps deep trees with many directories, not one huge directory.

## What it costs

- Pulls in rayon and runs on its global pool by default, competing with other rayon work
- Larger and less tested than walkdir, as the README itself notes

## Problems with the evidence

- Numbers are from 2019 for jwalk 0.4.1-alpha against walkdir 2.2.8 and ignore 0.4.7; jwalk is now 0.9.0
- One machine (a 2015 iMac with an unstated disk) and one tree; results depend heavily on the file system, the page cache and the storage device
- The headline compares 8 jwalk threads with single-threaded walkdir
- No OS, rustc version or build flags stated

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-05</summary>

> In my tests it's about 4x `walkdir` speed for sorted results with metadata.
>
> — [github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb12…](https://github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb128/README.md)

> This crate's parallelism happens at the directory level. It will help when walking deep file systems with many directories. It wont help when reading a single directory with many files.
>
> — [github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb12…](https://github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb128/README.md)

> then `walkdir` provides a smaller and more tested single threaded implementation.
>
> — [github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb12…](https://github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb128/README.md)

> Time to walk Linux's source tree on iMac (Retina 5K, 27-inch, Late 2015):
>
> — [github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb12…](https://github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb128/benches/benchmarks.md)

> | unsorted           | 8        | 54.631 ms  | 70.848 ms  | -            |
>
> — [github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb12…](https://github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb128/benches/benchmarks.md)

> | sorted, metadata   | 8        | 86.985 ms  | 122.08 ms  | -            |
>
> — [github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb12…](https://github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb128/benches/benchmarks.md)

> | unsorted           | 1        | 141.66 ms  | -          | 134.28 ms    |
>
> — [github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb12…](https://github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb128/benches/benchmarks.md)

> | sorted, metadata   | 1        | 313.91 ms  | -          | 310.26 ms    |
>
> — [github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb12…](https://github.com/Byron/jwalk/blob/a5b1ea634fcacee06f7ef6e9411e0cfecfccb128/benches/benchmarks.md)

> version = "0.4.1-alpha.0"
>
> — [github.com/Byron/jwalk/blob/fd9af20e6e523449f07f3810fd8eb2987812ec1…](https://github.com/Byron/jwalk/blob/fd9af20e6e523449f07f3810fd8eb2987812ec13/Cargo.toml)

> walkdir = "2.2.8" ignore = "0.4.7"
>
> — [github.com/Byron/jwalk/blob/fd9af20e6e523449f07f3810fd8eb2987812ec1…](https://github.com/Byron/jwalk/blob/fd9af20e6e523449f07f3810fd8eb2987812ec13/Cargo.toml)

</details>

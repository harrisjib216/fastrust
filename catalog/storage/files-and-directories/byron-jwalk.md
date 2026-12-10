# jwalk (parallel directory walk)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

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

**Why tier B:** First-party 2019 criterion numbers (machine named, no OS, rustc or flags), plus an independent 2026 criterion comparison of jwalk 0.8.1 with walkdir in the README of the competing dirstride crate on three platforms, which finds far less than the claimed 4x (1.1x to 1.5x faster on macOS and Linux, slower on Windows).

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
- Independent check: the README of the competing dirstride crate (Codeberg, March 2026) ran criterion on synthetic depth-3 trees with jwalk 0.8.1 and walkdir 2.5.0 both reading each entry's metadata with default settings (unsorted); at 100k files jwalk took 210.59 ms against walkdir's 310.47 ms on an Apple M1 (1.47x) and 93.5 ms against 104.0 ms under WSL2 on a Ryzen 7 9800X3D (1.11x), and was about 5.9x slower on native Windows 11 on the same CPU (1,262 ms against 215 ms) (ratios derived from page data); the measurer competes with jwalk, so the verdict is unchanged.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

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

> Synthetic fixtures with randomized file/directory names. All times are mean wall-clock. Parallel variants use all available cores.
>
> — [codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5…](https://codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5da2b865e687d/README.md)

> **Platform:** Windows 11, AMD Ryzen 7 9800X3D (8 cores)
>
> — [codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5…](https://codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5da2b865e687d/README.md)

> | walkdir | 2.15 ms | 20.3 ms | 215 ms | | jwalk | 11.9 ms | 122 ms | 1,262 ms |
>
> — [codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5…](https://codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5da2b865e687d/README.md)

> **Platform:** macOS Sonoma 14.5 (Apple M1)
>
> — [codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5…](https://codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5da2b865e687d/README.md)

> | walkdir | 2.51 ms | 31.41 ms | 310.47 ms | | jwalk | 1.81 ms | 21.25 ms | 210.59 ms |
>
> — [codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5…](https://codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5da2b865e687d/README.md)

> **Platform:** WSL2 (Linux 6.6.87), AMD Ryzen 7 9800X3D (8 cores)
>
> — [codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5…](https://codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5da2b865e687d/README.md)

> | walkdir | 0.94 ms | 9.0 ms | 104.0 ms | | jwalk | 1.2 ms | 7.2 ms | 93.5 ms |
>
> — [codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5…](https://codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5da2b865e687d/README.md)

> for entry in jwalk::WalkDir::new(path) {                 if let Ok(e) = entry {                     if let Ok(m) = e.metadata() {
>
> — [codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5…](https://codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5da2b865e687d/dirstride-bench/benches/walk.rs)

> name = "jwalk" version = "0.8.1"
>
> — [codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5…](https://codeberg.org/madk/dirstride/raw/commit/ccccd121ed4dd015716cdea59fb5da2b865e687d/Cargo.lock)

</details>

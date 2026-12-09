# dumac (parallel du -sh for macOS using getattrlistbulk)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `none stated (no LICENSE file or Cargo.toml license field)` · 🟡 stale

> macOS-only du -sh clone; 5.7-6.4x faster than du and 2.6-3.3x faster than diskus on a warm 409,500-file tree in its author's hyperfine runs.

| | |
|---|---|
| **Beats** | macOS's BSD du -sh (diskus also measured) |
| **Claimed result** | README (hyperfine, warm cache): du -sh 3.186 s, diskus 1.834 s, dumac 563.1 ms; '3.26 ± 0.31 times faster than diskus', '5.66 ± 0.42 times faster than du -sh'. July 2025 post: du -sh 3.330 s, diskus 1.342 s, dumac 521.0 ms; '6.4x faster than du and 2.58x faster than diskus' |
| **Workload** | Total size of a generated directory tree 12 levels deep with a branching factor of two and 100 small files per directory (4,095 directories, 409,500 files), warm disk cache |
| **Metric** | Wall time (hyperfine mean) |
| **Hardware** | Apple M1 Pro (stated in the July 2025 post; the README does not name a machine) |
| **OS** | macOS (version not stated) |
| **Measured** | 2025-08 |
| **Last commit** | 2025-08-07 |
| **Platforms** | macOS only (getattrlistbulk, available since Mac OS X 10.10) |
| **Install** | git clone https://github.com/healeycodes/dumac && cargo build --release (not on crates.io or Homebrew) |
| **Links** | [repository](https://github.com/healeycodes/dumac) · [benchmark](https://github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74edc1076/README.md) |

## Verdict

Two hyperfine runs by the author on the same synthetic tree of 4,095 directories and 409,500 small files agree: the July 2025 post measured 521.0 ms against du -sh's 3.330 s (6.39x) and diskus's 1.342 s (2.58x) on an Apple M1 Pro, and the README's later run, after the rayon rewrite, 563.1 ms against 3.186 s (5.66x) and 1.834 s (3.26x). The gain comes from a macOS-only syscall that returns sizes with the directory listing, so it is real but specific to macOS, warm caches and trees of many small files.

**Why tier C:** First-party hyperfine output with the tree generator and commands in the repository; the post names an Apple M1 Pro, but neither page gives the macOS, Rust or diskus versions, and only warm-cache runs were made.

## Use it when

- You need directory totals for large trees of small files on macOS, for example in scripts that call du -sh repeatedly

## Skip it when

- Linux or Windows: the syscall it relies on is macOS-only
- You need du's options (depth limits, per-directory listings, apparent sizes) rather than one total

## How it is fast

Instead of readdir plus one lstat per file, it calls macOS's getattrlistbulk, which returns names, types, inodes and allocated sizes for a batch of directory entries in one syscall (into a 128 KB buffer), and walks subdirectories in parallel on a rayon pool, deduplicating hard links through a 128-way sharded inode set.

## What it costs

- Prints only a single human-readable total, like du -sh

## Problems with the evidence

- Warm-cache only: the author found no reliable way to clear the macOS disk cache and states that warm results correlate with cold ones
- A synthetic tree of uniformly small files; trees of fewer, larger files leave less syscall overhead to remove
- diskus uses portable POSIX calls, which the author calls 'a bit of an unfair comparison'
- No license file, so reuse terms are unclear; not published to crates.io or Homebrew

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> It's a parallelized version of `du -sh` and uses highly efficient macOS syscalls
>
> — [github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74…](https://github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74edc1076/README.md)

> My benchmark is a directory with 12 levels, 100 small files per level, with a branching factor of two — 4095 directories, 409500 files.
>
> — [github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74…](https://github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74edc1076/README.md)

> Benchmark 1: du -sh temp/deep   Time (mean ± σ):      3.186 s ±  0.198 s
>
> — [github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74…](https://github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74edc1076/README.md)

> Benchmark 2: diskus temp/deep   Time (mean ± σ):      1.834 s ±  0.157 s
>
> — [github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74…](https://github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74edc1076/README.md)

> Benchmark 3: ./target/release/dumac temp/deep   Time (mean ± σ):     563.1 ms ±  22.6 ms
>
> — [github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74…](https://github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74edc1076/README.md)

> 3.26 ± 0.31 times faster than diskus temp/deep     5.66 ± 0.42 times faster than du -sh temp/deep
>
> — [github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74…](https://github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74edc1076/README.md)

> It's ran with a warm disk cache as I found that warm disk cache performance strongly correlates with cold disk cache performance on macOS with modern Apple hardware.
>
> — [github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74…](https://github.com/healeycodes/dumac/blob/1ffbe3c38d1066c45cac9b4ec1e31eb74edc1076/README.md)

> On a large benchmark, dumac is 6.4x faster than du and 2.58x faster than diskus with a warm disk cache.
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> Jul 2025
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> On my Apple M1 Pro, the CPU is not saturated and the majority of the time is spent waiting on each sequential syscall.
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> Time (mean ± σ): 3.330 s ± 0.220 s
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> Time (mean ± σ): 1.342 s ± 0.068 s
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> Time (mean ± σ): 521.0 ms ± 24.1 ms
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> 2.58 ± 0.18 times faster than diskus temp/deep 6.39 ± 0.52 times faster than du -sh temp/deep
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> It doesn't use macOS native APIs so it's a bit of an unfair comparison
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> Aug 2025
>
> — [healeycodes.com/optimizing-my-disk-usage-program](https://healeycodes.com/optimizing-my-disk-usage-program)

</details>

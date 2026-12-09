# fmv (multi-threaded mv replacement for Linux)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Linux mv replacement using renameat2 and a copy_file_range thread pool; 1.5x to 1.8x faster than GNU mv moving small files and trees across filesystems, level on renames.

| | |
|---|---|
| **Beats** | GNU coreutils 9.12 mv |
| **Claimed result** | hyperfine, GNU mv vs fmv: same-fs rename of 5000 files 106.6 ms vs 99.7 ms (1.07x faster); cross-fs 1000 x 4 KiB files 29.0 ms vs 19.5 ms (1.49x faster); cross-fs one 256 MiB file 91.1 ms vs 83.0 ms (1.10x faster); cross-fs tree of 100 dirs x 20 files 48.3 ms vs 26.4 ms (1.83x faster). Headline: 'about 2x faster on cross-filesystem tree moves'. |
| **Workload** | Moving freshly generated files with bench/bench.sh: 5,000 empty files renamed within one filesystem; 1,000 4 KiB files, one 256 MiB file and a 100 x 20-file tree moved from tmpfs to btrfs on NVMe |
| **Metric** | wall time (ms, hyperfine mean) |
| **Hardware** | 12-core machine (CPU model not stated), btrfs on NVMe as destination |
| **OS** | Linux 7.3.6 |
| **Toolchain** | cargo build --release (opt-level 3, lto = true, codegen-units = 1); rustc version not stated |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux only (renameat2, copy_file_range); static x86_64 binaries on GitHub Releases |
| **Install** | cargo install fmv-rs (installs the fmv binary), or the AUR package |
| **Links** | [repository](https://github.com/Sqrilizz/fmv) · [documentation](https://github.com/Sqrilizz/fmv/blob/dde0675296885994c6e525220dec28fc1b73bf0a/README.md) · [benchmark](https://github.com/Sqrilizz/fmv/blob/dde0675296885994c6e525220dec28fc1b73bf0a/README.md) |

## Verdict

The README's own hyperfine table backs a win on cross-filesystem moves (1.49x for 1,000 small files, 1.83x for a 100-directory tree) but only 1.10x for one 256 MiB file and 1.07x for same-filesystem renames; the headline 'about 2x' rounds the best case up, and every case finishes in tens of milliseconds on a warm cache.

**Why tier C:** First-party; bench/bench.sh is public and states the hyperfine settings, kernel and filesystems, but the CPU is given only as '12-core', the rustc version is not stated and each case has 5 runs.

## Use it when

- You move many small files or whole directory trees between filesystems (tmpfs, another disk, a network mount) on Linux
- You want machine-readable --json events or a --dry-run from a mv-compatible tool

## Skip it when

- Your moves are renames within one filesystem, where the gain was 1.07x
- You need portability beyond Linux or the full GNU mv option set

## How it is fast

Same-filesystem moves are a single renameat2(RENAME_NOREPLACE) without stat'ing an empty destination. Cross-filesystem moves are planned once and executed by a worker pool that copies with copy_file_range (pread/pwrite fallback), splits a single large file into 1 MiB chunks across threads and sizes the copy buffer to the file, where GNU mv copies one file at a time.

## What it costs

- Parallel copying issues more concurrent I/O, which may not help on spinning disks or network filesystems
- A young project (0.3.0, December 2026) reimplementing mv's overwrite, hard-link and metadata semantics; GNU mv has decades of edge-case fixes

## Problems with the evidence

- The headline 'about 2x' rounds up the best case (1.83x); single-file and same-filesystem cases gain 7-10%
- Warm page cache, 5 runs per case, sub-110 ms timings; cold-cache or slow-disk moves were not measured
- Source was on tmpfs, so cross-filesystem reads were from memory
- The CPU model and rustc version are not stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked against GNU coreutils 9.12: about 2x faster on cross-filesystem tree moves, with parity on same-filesystem renames.
>
> — [github.com/Sqrilizz/fmv/blob/dde0675296885994c6e525220dec28fc1b73bf…](https://github.com/Sqrilizz/fmv/blob/dde0675296885994c6e525220dec28fc1b73bf0a/README.md)

> Measured with `bench/bench.sh` (`hyperfine`, warm cache, 5 runs):
>
> — [github.com/Sqrilizz/fmv/blob/dde0675296885994c6e525220dec28fc1b73bf…](https://github.com/Sqrilizz/fmv/blob/dde0675296885994c6e525220dec28fc1b73bf0a/README.md)

> | same-fs rename, 5000 files | 106.6 ms | 99.7 ms | 1.07x faster | | cross-fs, 1000 x 4 KiB (tmpfs to btrfs) | 29.0 ms | 19.5 ms | 1.49x faster | | cross-fs, one 256 MiB file | 91.1 ms | 83.0 ms | 1.10x faster | | cross-fs tree, 100 dirs x 20 files | 48.3 ms | 26.4 ms | 1.83x faster |
>
> — [github.com/Sqrilizz/fmv/blob/dde0675296885994c6e525220dec28fc1b73bf…](https://github.com/Sqrilizz/fmv/blob/dde0675296885994c6e525220dec28fc1b73bf0a/README.md)

> Environment: 12-core Linux 7.3.6, source on tmpfs, destination on btrfs/NVMe.
>
> — [github.com/Sqrilizz/fmv/blob/dde0675296885994c6e525220dec28fc1b73bf…](https://github.com/Sqrilizz/fmv/blob/dde0675296885994c6e525220dec28fc1b73bf0a/README.md)

> A single large file is split into 1 MiB-aligned chunks and copied by several   threads, which keeps the NVMe queue busy.
>
> — [github.com/Sqrilizz/fmv/blob/dde0675296885994c6e525220dec28fc1b73bf…](https://github.com/Sqrilizz/fmv/blob/dde0675296885994c6e525220dec28fc1b73bf0a/README.md)

</details>

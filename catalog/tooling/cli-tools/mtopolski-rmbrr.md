# rmbrr (parallel directory deletion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Parallel bottom-up directory deleter: 1.8x rimraf on Windows and 3.7x rm -rf under WSL, but only 1.09x rimraf on macOS; single runs.

| | |
|---|---|
| **Beats** | rm -rf on Unix, and rimraf, PowerShell, rmdir and robocopy on Windows |
| **Claimed result** | Windows, 28,434 files: rmbrr 1,780ms vs rimraf 3,175ms (1.78x), PowerShell 6,824ms (3.83x), robocopy 9,528ms (5.35x). Linux (WSL): 192ms vs rimraf 660ms (3.44x), rm -rf 711ms (3.70x). macOS M1: 1,170ms vs rimraf 1,270ms (1.09x), rm -rf 3,000ms (2.56x) |
| **Workload** | Deleting a freshly copied node_modules directory of about 28,000 files and 5,100 directories (350-446 MB) |
| **Metric** | wall time per deletion (ms) |
| **Hardware** | Windows machine unstated; WSL run on a 16-core CPU with SSD; macOS run on a 2020 M1 MacBook Pro with SSD |
| **OS** | Windows; Ubuntu under WSL; macOS |
| **Measured** | 2025-11 |
| **Last commit** | 2025-11-07 |
| **Platforms** | Windows 10 1607+ (NTFS), Linux, macOS |
| **Install** | cargo install rmbrr (or npx rmbrr, brew) |
| **Links** | [repository](https://github.com/mtopolski/rmbrr) · [benchmark](https://github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde78589/README.md) |

## Verdict

Deleting a node_modules tree, rmbrr was 1.78x faster than rimraf on Windows and 3.7x faster than rm -rf under WSL, but only 1.09x faster than rimraf on an M1 Mac. Each number is a single run on a tree copied immediately beforehand, rmbrr's figure is the best of several thread counts, and the Linux run was under WSL rather than a native filesystem.

**Why tier C:** First-party; the benchmark scripts are in the repository but each result is one run, the WSL machine is described only as a 16-core CPU with an SSD and the Windows machine not at all.

## Use it when

- Deleting large node_modules or build trees on Windows, where Explorer, rmdir and PowerShell are slow

## Skip it when

- macOS with rimraf available: the gain was 9%
- Network filesystems where parallel deletes may not help

## How it is fast

One scan builds the directory tree, then worker threads delete files and empty directories bottom-up in parallel; on Windows it uses POSIX-semantics deletes through SetFileInformationByHandle, which remove names immediately.

## What it costs

- Uses every core by default while deleting

## Problems with the evidence

- One run per method; rmbrr reported as its best thread count
- Linux numbers from WSL
- Hardware loosely described

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Benchmark on node_modules (28,434 files, 5,122 directories, 350 MB):
>
> — [github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde…](https://github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde78589/README.md)

> | rmbrr               | 1,780ms   | 1.00x    | | rimraf              | 3,175ms   | 1.78x slower | | PowerShell          | 6,824ms   | 3.83x slower |
>
> — [github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde…](https://github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde78589/README.md)

> | robocopy /MIR       | 9,528ms   | 5.35x slower |
>
> — [github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde…](https://github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde78589/README.md)

> ### Linux (Ubuntu, WSL)
>
> — [github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde…](https://github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde78589/README.md)

> | rmbrr               | 192ms     | 1.00x    | | rimraf              | 660ms     | 3.44x slower | | rm -rf              | 711ms     | 3.70x slower |
>
> — [github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde…](https://github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde78589/README.md)

> Test system: 16-core CPU, SSD. Default thread count (CPU cores).
>
> — [github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde…](https://github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde78589/README.md)

> | rmbrr               | 1,170ms   | 1.00x    | | rimraf              | 1,270ms   | 1.09x slower | | rm -rf              | 3,000ms   | 2.56x slower |
>
> — [github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde…](https://github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde78589/README.md)

> Test system: 2020 M1 Macbook Pro, SSD. Default thread count (CPU cores).
>
> — [github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde…](https://github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde78589/README.md)

> cp -r "$SOURCE_DIR" "$TEST_DIR"
>
> — [github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde…](https://github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde78589/bench/benchmark.sh)

> # Find best rmbrr time
>
> — [github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde…](https://github.com/mtopolski/rmbrr/blob/8e1808d145038acc5d86999c85f34c68dde78589/bench/benchmark.sh)

</details>

# cpx (parallel cp)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> cp replacement with parallel workers, progress bars and resume; 2-4x faster than cp -r on trees of many small files.

| | |
|---|---|
| **Beats** | GNU cp -r (coreutils), and rsync |
| **Claimed result** | tmpfs, warm cache, mean of 5: rust-lang/rust (63,115 files) cp -r 415 ms vs cpx -j4 227 ms vs cpx -j16 141 ms; torvalds/linux (2.1 GB) 962 ms vs 430 ms vs 240 ms. Cold cache SSD, 13 GB, 773,996 files: cpx 28.72s vs cp 80.56s (2.81× faster); per repository 1.04× (OpenEXR) to 4.17× (Rust) |
| **Workload** | Recursive copies of shallow clones of large repositories (rust-lang/rust, linux, Chromium and others) and 200k small synthetic files, destination removed before each run; warm-cache runs on tmpfs and cold-cache runs on an SSD. |
| **Metric** | time (mean wall clock) |
| **Hardware** | 24-core Linux machine (tmpfs runs); Intel Core i7-1165G7 (4C/8T), SSD (cold-cache runs) |
| **OS** | Ubuntu 25.10 (cold-cache runs) |
| **Measured** | 2026 |
| **Last commit** | 2026-09-30 |
| **Platforms** | Linux |
| **Install** | cargo install cpx |
| **Links** | [repository](https://github.com/11happy/cpx) · [documentation](https://docs.rs/crate/cpx) · [benchmark](https://github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada69598/docs/benchmarks.md) |

## Verdict

Copying many-file source trees, cpx -j16 takes 141 ms against cp -r's 415 ms on the rust-lang/rust tree on tmpfs and 28.72 s against 80.56 s for 13 GB of repositories from a cold SSD (2.81x). The gain comes from copying many files at once, so it shrinks on trees of fewer, larger files: 1.04x on OpenEXR.

**Why tier C:** First-party hyperfine runs with the commands, dataset and CPU of the SSD run stated; the tmpfs machine is only "24-core Linux" and no build details are given.

## Use it when

- Copying source trees, node_modules or other directories of many small files
- You want progress and resumable copies

## Skip it when

- Copying a few large files, where one cp stream already saturates the disk (1.04x on OpenEXR)
- You need cp's exact flag set on non-Linux systems

## How it is fast

Walks the source tree and copies files on a pool of worker threads (4 by default), overlapping the per-file open, create, copy and metadata system calls that cp issues one file at a time; on Linux it uses copy_file_range where available.

## What it costs

- More threads and memory than cp
- Less battle-tested on edge cases such as sparse files, ACLs and special files

## Problems with the evidence

- The tmpfs numbers use -j16 while the default is -j4 (227 ms instead of 141 ms on rust-lang/rust)
- The cold-cache machine has 4 cores and 8 threads but ran with 16 workers
- No rustc or coreutils versions given

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> | Tree | files | size | cp -r | cpx -j4 | cpx -j16 | |------|-------|------|-------|---------|----------| | rust-lang/rust (depth 1) | 63,115 | 465 MB | 415 ms | 227 ms | **141 ms** | | torvalds/linux (depth 1) | 95,966 | 2.1 GB | 962 ms | 430 ms | **240 ms** |
>
> — [github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada6959…](https://github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada69598/docs/benchmarks.md)

> on a 24-core Linux machine, source and destination on tmpfs, warm cache. Times are the mean.
>
> — [github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada6959…](https://github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada69598/docs/benchmarks.md)

> | cpx | **28.72s ± 1.46s** | **2.81× faster** | | cp | 80.56s ± 2.79s | baseline |
>
> — [github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada6959…](https://github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada69598/docs/benchmarks.md)

> - **Dataset:** 11 major open-source repositories (773,996 files, 13 GB) - **Hardware:** Intel Core i7-1165G7 (4C/8T), SSD storage - **OS:** Ubuntu 25.10 (Kernel 6.x)
>
> — [github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada6959…](https://github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada69598/docs/benchmarks.md)

> | **Rust** | ~65k | 1,091ms | 4,553ms | **4.17×**  |
>
> — [github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada6959…](https://github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada69598/docs/benchmarks.md)

> | **OpenEXR** | ~2.5k | 273ms | 286ms | **1.04×**  |
>
> — [github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada6959…](https://github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada69598/docs/benchmarks.md)

> Measured with [hyperfine](https://github.com/sharkdp/hyperfine) (`-N`, 1 warmup, 5 runs,
>
> — [github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada6959…](https://github.com/11happy/cpx/blob/1d360e9513f5d685b826f12c73222afeada69598/docs/benchmarks.md)

</details>

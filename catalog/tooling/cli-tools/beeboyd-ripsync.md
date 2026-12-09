# ripsync (parallel local and SSH directory sync)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust rsync alternative for local and SSH sync; 2.2x faster on 100k tiny files on a Mac, 1.1-1.3x on Linux, and tied on re-syncs in its own benchmarks.

| | |
|---|---|
| **Beats** | rsync 3.4.4 from Homebrew on macOS (rsync 3.4.2 on Linux) |
| **Claimed result** | macOS/APFS medians (ripsync --reflink never vs rsync 3.4.4): 100k tiny files 11.21 s vs 24.46 s (2.2×); 5 GiB + 250 large files 3.74 s vs 6.69 s (1.8×); re-sync of 100 changed files 0.50 s vs 0.53 s (~1.0×); copy-on-write 5 GiB in 0.05 s ('480× faster'). Linux v0.3 (io_uring / portable / rsync): 100k tiny 0.568 / 0.688 / 0.657 s; 1M tiny 5.568 / 6.889 / 6.065 s; 10 GiB / 500 files 16.923 / 18.281 / 22.701 s |
| **Workload** | Local initial copies of 100k tiny files and of 5 GiB in 250 large files, and a re-sync of a 100k-file tree with 100 changed files; Linux runs used tmpfs for tiny files and NVMe for 10 GiB |
| **Metric** | Median wall time (10 warm-cache repetitions on macOS, 5 on Linux) |
| **Hardware** | Apple silicon, 14 cores, 48 GiB (chip not named); AMD Ryzen 7 9800X3D, 30 GiB for the Linux reference |
| **OS** | macOS 26 (APFS); Linux 7.0.3 |
| **Toolchain** | ripsync release build v1.2.0 (Linux numbers from v0.3) |
| **Measured** | 2026-06 |
| **Last commit** | 2026-06-21 |
| **Platforms** | Linux, macOS and Windows (x86_64 and aarch64) |
| **Install** | cargo install ripsync |
| **Links** | [repository](https://github.com/beeboyd/ripsync) · [documentation](https://docs.rs/ripsync-core) · [benchmark](https://github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f3639c3b/docs/performance.md) |

## Verdict

The headline '2.2x faster than rsync' is one scenario on one Mac: 100,000 17-byte files copied in 11.21 s against rsync's 24.46 s with copy-on-write off. On the same Mac a 5 GiB copy is 3.74 s against 6.69 s (1.8x; the performance page rounds it to 2.0x) and a 100-file re-sync is a tie (0.50 vs 0.53 s). The project's own Linux run on a Ryzen 7 9800X3D shows 1.09x to 1.34x with its io_uring backend, and its portable engine slower than rsync on both tiny-file sets (0.688 vs 0.657 s, 6.889 vs 6.065 s) (derived from page data). The '480x' for copy-on-write clones does not match the table either: 6.69 s against 0.05 s is about 134x (derived from page data).

**Why tier C:** First-party, but with ten-repetition raw timings in a committed CSV, a public bench script, stated rsync versions and machine descriptions (the Mac's chip model is not named); no Rust toolchain stated.

## Use it when

- Initial copies of large trees of small files on macOS
- Copies on copy-on-write filesystems, where --reflink auto clones instead of copying

## Skip it when

- Incremental re-syncs, where it ties rsync
- You need rsync's protocol, daemon mode or its full option set

## How it is fast

Copies files in parallel with page-aligned buffers and parallel hashing, uses fcopyfile on macOS and batched io_uring submissions on Linux for many-small-file workloads, can clone files with reflinks (APFS clonefile, Btrfs/XFS) instead of copying data, and keeps a persistent index for quick re-sync checks.

## What it costs

- Copy-on-write mode is slower than plain copies for many tiny files (14.44 s vs 11.21 s)

## Problems with the evidence

- The 2.2x is the best of three macOS scenarios; Linux gains are 1.09x-1.34x with io_uring and the portable engine loses on tiny files
- The 480x figure does not follow from the published table
- Linux numbers are from an older v0.3 build and partly on tmpfs

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> 2.2× faster than rsync. Works on Linux, macOS, Windows.
>
> — [github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f36…](https://github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f3639c3b/README.md)

> | **100k tiny files, initial** | 14.44 s (0.20) | **11.21 s** (0.21) | 24.46 s (1.27) | **2.2×** | | **5 GiB / 250 files, initial** | **0.05 s** (0.02) | 3.74 s (1.62) | 6.69 s (1.96) | **2.0×** | | **100k tree, 100 changed (re-sync)** | 0.87 s (0.16) | **0.50 s** (0.19) | 0.53 s (0.03) | **~1.0×*** |
>
> — [github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f36…](https://github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f3639c3b/docs/performance.md)

> | 5 GiB + 250 large files | 0.05s | 3.74s | 6.69s | **1.8×** |
>
> — [github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f36…](https://github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f3639c3b/README.md)

> - **Hardware:** Apple silicon, 14 cores; 48 GiB RAM; macOS 26 (Darwin 25)
>
> — [github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f36…](https://github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f3639c3b/docs/performance.md)

> - **Tools:** Homebrew `rsync` 3.4.4; ripsync release build v1.2.0
>
> — [github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f36…](https://github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f3639c3b/docs/performance.md)

> | **CoW (auto)** is 480× faster on 5 GiB |
>
> — [github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f36…](https://github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f3639c3b/docs/performance.md)

> Earlier five-repetition measurements on an AMD Ryzen 7 9800X3D (8c/16t, 30 GiB RAM, Linux 7.0.3, rsync 3.4.2)
>
> — [github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f36…](https://github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f3639c3b/docs/performance.md)

> | 100k tiny, initial | 0.568 s | 0.688 s | 0.657 s | | 1M tiny, initial | 5.568 s | 6.889 s | 6.065 s | | 10 GiB / 500, initial | 16.923 s | 18.281 s | 22.701 s |
>
> — [github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f36…](https://github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f3639c3b/docs/performance.md)

> warm,tiny-small,rsync,23.086519,100000,1700000,4331.53,0.000069,/
>
> — [github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f36…](https://github.com/beeboyd/ripsync/blob/9a96118aa025302162c425a215e49817f3639c3b/bench-results.csv)

</details>

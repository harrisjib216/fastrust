# xcp (extended cp)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> A partial cp clone in Rust with a progress bar; its 2018 numbers beat GNU cp on one large file and lose on a directory tree, and its 10x NFS win is now matched by cp's own copy_file_range.

| | |
|---|---|
| **Beats** | GNU cp from coreutils on the author's 2018 Linux laptop (version not stated; coreutils only started using copy_file_range in 9.0, September 2021) |
| **Claimed result** | Firefox git checkout on a laptop NVMe disk, cp vs xcp: single 4.1GB file, cache dropped ~6.2s vs ~4.2s; warmed cache ~1.85s vs ~1.7s; directory copy, cache dropped ~48s vs ~56s; warmed ~6.9s vs ~7.4s. Single 4.1GB file on an NFSv4 mount 6m18s vs 0m37s. xcp about 1.48x and 1.09x faster on the single file, about 0.86x and 0.93x (slower) on the directory, about 10x on NFS (derived from page data) |
| **Workload** | Copying a recently gc'd git checkout of the Firefox codebase (one 4.1 GB pack file plus the working tree) on a laptop NVMe disk in single-user mode, with fstrim and a page-cache drop before each cold run and three runs each warm; and copying the 4.1 GB pack file within an NFSv4 mount. |
| **Metric** | time |
| **Hardware** | A laptop with an NVMe disk (model not stated) |
| **OS** | Linux, single-user mode |
| **Measured** | 2018-10 |
| **Last commit** | 2026-11-22 |
| **Platforms** | Linux (copy_file_range, reflinks, sparse files); macOS and the BSDs through a fallback copy without sparse-file support |
| **Install** | cargo install xcp, or the AUR or NetBSD package |
| **Links** | [repository](https://github.com/tarka/xcp) · [documentation](https://crates.io/crates/xcp) · [benchmark](https://github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/README.md) |

## Verdict

The README's own 2018 figures are mixed: xcp copied a single 4.1 GB file faster (about 1.48x cold, 1.09x warm) but a directory tree slower (about 0.86x cold, 0.93x warm), all derived from page data. The headline NFS result, 6m18s vs 0m37s (about 10x), came from copy_file_range doing the copy server-side, which GNU cp has also used since coreutils 9.0, so it no longer separates the two.

**Why tier C:** First-party, approximate figures ('~6.2s') from one laptop with the method described (fstrim and dropped caches before each run) but no CPU, disk model, kernel, filesystem, coreutils or rustc version; the author calls benchmarks 'mostly meaningless'.

## Use it when

- Copying large files or many files on fast NVMe storage where parallel I/O helps, and you want a progress bar
- You're on a system whose cp predates coreutils 9.0 and copy to NFS or reflink-capable filesystems
- You want .gitignore-aware copies

## Skip it when

- Copying directory trees of many small files: the README's own runs were slower than cp
- Spinning disks, where the README says it is likely to perform worse unless they are in highly parallel arrays
- Anything critical: the README calls it beta-level software that probably shouldn't be used for anything critical yet
- You need cp's full option set, simple backups, or copies of /proc and /sys files

## How it is fast

On Linux each file is copied with copy_file_range, so data moves inside the kernel (and server-side on NFSv4, or as a reflink on filesystems that support it) instead of through user-space buffers; the default parfile driver walks the tree and copies files on several threads, and an experimental parblock driver splits single files into blocks copied in parallel.

## What it costs

- Copies permissions, xattrs and ACLs by default and handles sockets and pipes as devices: behaviour differs from cp
- --reflink=never may still reflink because copy_file_range can
- Parallel copying uses more threads and memory; the project describes itself as tuned for many cores, lots of RAM and solid-state disks

## Problems with the evidence

- The numbers date from October 2018, before GNU coreutils 9.0 (2021-09-24) made cp, install and mv use copy_file_range and made cp default to --reflink=auto
- Values are approximate ('~'), from one unnamed laptop, with no coreutils, kernel, filesystem or rustc version; the cold-cache run count is not stated
- The NFS result measures server-side copy versus copying through the client, not xcp's own code

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Benchmarks are mostly meaningless, but the following are results from a laptop with an NVMe disk and in single-user mode. The target copy directory is a git checkout of the Firefox codebase, having been recently gc'd (i.e. a single 4.1GB pack file).
>
> — [github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/…](https://github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/README.md)

> * Single 4.1GB file copy, with the kernel cache dropped each run:     * `cp`: ~6.2s     * `xcp`: ~4.2s * Single 4.1GB file copy, warmed cache (3 runs each):     * `cp`: ~1.85s     * `xcp`: ~1.7s * Directory copy, kernel cache dropped each run:     * `cp`: ~48s     * `xcp`: ~56s * Directory copy, warmed cache (3 runs each):     * `cp`: ~6.9s     * `xcp`: ~7.4s
>
> — [github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/…](https://github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/README.md)

> * Single 4.1GB file on NFSv4 mount     * `cp`: 6m18s     * `xcp`: 0m37s
>
> — [github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/…](https://github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/README.md)

> `xcp` uses `copy_file_range`, which is filesystem aware. On NFSv4 this will result in the copy occurring server-side rather than transferring across the network.
>
> — [github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/…](https://github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/README.md)

> *Warning*: `xcp` is currently beta-level software and almost certainly contains bugs and unexpected or inconsistent behaviour. It probably shouldn't be used for anything critical yet.
>
> — [github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/…](https://github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/README.md)

> In particular it is likely to perform worse on spinning disks unless they are in highly parallel arrays.
>
> — [github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/…](https://github.com/tarka/xcp/blob/f7bf32a46265c6b96905952c5e45bf25be7f64a7/README.md)

> * Noteworthy changes in release 9.0 (2021-09-24) [stable]
>
> — [github.com/coreutils/coreutils/blob/21901bd6ee481e1ab4233bed192f5cb…](https://github.com/coreutils/coreutils/blob/21901bd6ee481e1ab4233bed192f5cb2eda07426/NEWS)

> cp, install and mv now use the copy_file_range syscall if available.
>
> — [github.com/coreutils/coreutils/blob/21901bd6ee481e1ab4233bed192f5cb…](https://github.com/coreutils/coreutils/blob/21901bd6ee481e1ab4233bed192f5cb2eda07426/NEWS)

> I.e., cp now uses --reflink=auto mode by default.
>
> — [github.com/coreutils/coreutils/blob/21901bd6ee481e1ab4233bed192f5cb…](https://github.com/coreutils/coreutils/blob/21901bd6ee481e1ab4233bed192f5cb2eda07426/NEWS)

</details>

# xcp (extended cp)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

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

**Why tier B:** xcp's own figures are approximate first-party numbers from one unnamed laptop; the competing fuc project publishes an independent hyperfine comparison of xcp, GNU cp and others on generated directory trees with the exact commands, CPU, kernel and filesystem, though not the xcp or coreutils version.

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
- An independent hyperfine comparison in the benchmarks of fuc, whose cpz competes with xcp (March 2023, Intel i7-7700, RHEL 9 kernel 5.14, XFS, generated trees with warm caches, xcp version not stated), found xcp faster than GNU cp on directory trees, the opposite of the README's own directory result: 1 million empty files 11.829 s vs 18.436 s (1.56x), 1 million files totalling 1 GB 13.374 s vs 28.173 s (2.1x) and 100,000 empty files 0.957 s vs 1.632 s (1.7x, all derived from page data), while cpz was faster than xcp (5.076 s on the first test).

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-10</summary>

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

> - Linux: 5.14.0-162.18.1.el9_1.x86_64 - CPU: Intel i7-7700 - Memory: 15GiB
>
> — [github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f…](https://github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f11fc/comparisons/README.md)

> cargo install fcp xcp
>
> — [github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f…](https://github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f11fc/comparisons/README.md)

> | `xcp -r /tmp/ftzz /tmp/ftzzz`                                                       | 11.829 ± 0.066 |  11.733 |  11.920 |    5.420 |     39.040 | 2.33 ± 0.45 |
>
> — [github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f…](https://github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f11fc/comparisons/README.md)

> | `cp -r /tmp/ftzz /tmp/ftzzz`                                                        | 18.436 ± 0.097 |  18.313 |  18.622 |    2.836 |     15.261 | 3.63 ± 0.70 |
>
> — [github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f…](https://github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f11fc/comparisons/README.md)

> | `xcp -r /tmp/ftzz /tmp/ftzzz`                                                       | 13.374 ± 0.149 |  13.103 |  13.559 |    6.218 |     46.409 |  1.76 ± 0.17 |
>
> — [github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f…](https://github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f11fc/comparisons/README.md)

> | `cp -r /tmp/ftzz /tmp/ftzzz`                                                        | 28.173 ± 0.091 |  28.047 |  28.343 |    2.950 |     24.495 |  3.71 ± 0.36 |
>
> — [github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f…](https://github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f11fc/comparisons/README.md)

> | `xcp -r /tmp/ftzz /tmp/ftzzz`                                                       | 0.957 ± 0.015 |   0.939 |   0.982 |    0.529 |      3.295 | 2.52 ± 0.07 |
>
> — [github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f…](https://github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f11fc/comparisons/README.md)

> | `cp -r /tmp/ftzz /tmp/ftzzz`                                                        | 1.632 ± 0.023 |   1.611 |   1.682 |    0.277 |      1.323 | 4.30 ± 0.11 |
>
> — [github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f…](https://github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f11fc/comparisons/README.md)

> | *`./target/release/cpz /tmp/ftzz /tmp/ftzzz`*                                       |  5.076 ± 0.976 |   4.283 |   6.700 |    2.769 |     23.713 |        1.00 |
>
> — [github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f…](https://github.com/SUPERCILEX/fuc/blob/34cec2feb97519fcd593e041bcb81988071f11fc/comparisons/README.md)

</details>

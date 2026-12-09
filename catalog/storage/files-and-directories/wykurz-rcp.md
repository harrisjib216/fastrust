# rcp (parallel local and remote file copy tool, with rrm/rcmp companions)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Parallel cp/scp replacement: 13-23x faster than serial cp or rsync on million-file trees on shared filesystems, about 7x faster than rsync between hosts, no faster than cp's reflink copies locally.

| | |
|---|---|
| **Beats** | GNU cp (coreutils 9.8) and rsync 3.4.1, single-process and scripted 10-way; mpiFileUtils dcp 0.12 with 32 MPI ranks |
| **Claimed result** | Lustre 1 MB files: rcp 520 s vs serial cp 12,127 s and rsync 6,895 s; remote ~1 TB: 255 s vs 1,790 s for rsync (about seven times faster); vs dcp 8.7 vs 99.4 minutes (11.5×); local XFS and Linux source tree: level with cp (2.484 vs 2.497 s) |
| **Workload** | Copying generated filesets (1,000 x 1 GB, 10,240 x 100 MB, 1,024,000 x 1 MB, 10,240,000 x 1 kB) and a Linux source tree locally on Lustre, Weka, NFS, XFS and ZFS, and between hosts |
| **Metric** | mean command wall time over three copies |
| **Hardware** | Compute hosts with 32 CPUs and 200G memory requested (91 CPUs in affinity for Lustre/Weka); CPU models not stated |
| **OS** | Linux |
| **Toolchain** | rcp 0.40.0/0.41.0; GNU coreutils 9.8, rsync 3.4.1, mpiFileUtils 0.12, Open MPI 5.0.9 (Lustre/Weka manifest) |
| **Measured** | 2026-10-11 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Linux |
| **Install** | cargo install rcp-tools-rcp, or the nixpkgs rcp package |
| **Links** | [repository](https://github.com/wykurz/rcp) · [documentation](https://www.wykurz.org/rcp/) · [benchmark](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/docs/reports/performance.md) |

## Verdict

The project's own performance report, with three repetitions per configuration, cache eviction before each attempt and the raw packet in the repo, supports 'MUCH faster than cp on large filesets' where the bottleneck is per-file latency. On Lustre's 1,024,000 x 1 MB fileset, default rcp takes 520 s against 12,127 s for serial cp and 6,895 s for serial rsync (about 23x and 13x, derived from page data). Serial cp and rsync did not finish the NFS 1 kB workload within 12 hours; rcp took about 53 minutes. For remote copies of about 1 TB, rcp is about seven times faster than single-process rsync (255 s vs 1,790 s for 1 GB files) and level with a hand-partitioned ten-process rsync. The report also shows where it does not win: on local XFS, cp's reflink copy is as fast or faster (0.071 s vs 0.184 s for 1 TB of 1 GB files), the Linux source tree copies in 2.484 s vs 2.497 s for cp, and for 10.24 million 1 kB files the scripted ten-process cp or rsync and 32-rank dcp beat default rcp (e.g. 74 s vs 349 s remote).

**Why tier A:** First-party but unusually complete: public harness, preserved raw measurement packet with exact commands, three repetitions, cache control, tool versions and per-setting resource allocations (CPU counts and memory); CPU models are not named and storage servers differ between settings.

## Use it when

- You copy trees of many files on Lustre, Weka, NFS or similar network filesystems
- You transfer large datasets between hosts and do not want to hand-partition rsync

## Skip it when

- Local copies on a reflink filesystem, where cp is as fast
- Trees of millions of tiny files, where dcp or scripted parallel cp/rsync were faster than default rcp
- You need rsync's delta transfer for updating an existing copy

## How it is fast

Copies many files concurrently with async I/O and, remotely, over multiple parallel connections to an rcpd daemon, so per-file metadata latency on network filesystems overlaps; locally it uses copy_file_range so reflink and block-cloning filesystems avoid moving data.

## What it costs

- Remote copies need the rcpd daemon on both ends
- Higher CPU time and memory than cp (e.g. 26.6 s CPU and 160 MiB RSS vs 1.8 s and 3 MiB on the Linux tree)

## Problems with the evidence

- First-party report; hardware differs between filesystem settings
- Default concurrency was more than 20% off the best tested setting in four scenarios
- ZFS ARC effects were not fully isolated

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> - `rcp` is for copying files; similar to `cp` but generally MUCH faster when dealing with large   filesets.
>
> — [github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951…](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/README.md)

> On Lustre's 1 MB fileset, default rcp takes 520 seconds, compared with 12,127 seconds for serial cp and 6,895 seconds for serial rsync.
>
> — [github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951…](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/docs/reports/performance.md)

> For the 1.024-million-file workload, default rcp takes **8.7 minutes on Lustre versus 99.4 minutes for 32-rank dcp**, an 11.5× difference.
>
> — [github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951…](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/docs/reports/performance.md)

> Serial cp and rsync each fail to finish that NFS workload within 12 hours.
>
> — [github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951…](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/docs/reports/performance.md)

> For the three workloads of roughly 1 TB, automatic rcp takes 255, 262, and 281 seconds as file size decreases from 1 GB to 100 MB to 1 MB. Single-process rsync takes 1,790, 1,832, and 1,938 seconds: approximately seven times as long.
>
> — [github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951…](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/docs/reports/performance.md)

> | 1 GB      |    0.184 |        302.2 | 0.071 |    0.053 | 679.9 |       304.1 |
>
> — [github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951…](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/docs/reports/performance.md)

> Local rcp takes 2.484 seconds and cp takes 2.497 seconds, a difference of 0.013 seconds.
>
> — [github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951…](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/docs/reports/performance.md)

> The 10.24-million-file workload is an exception. Default rcp takes 349 seconds versus 528 seconds for serial rsync, but scripted rsync takes 74 seconds.
>
> — [github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951…](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/docs/reports/performance.md)

> | Local  | rcp auto       |         2.484 |       26.607 |          160.1 |
>
> — [github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951…](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/docs/reports/performance.md)

> | Local  | cp             |         2.497 |        1.847 |            3.0 |
>
> — [github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951…](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/docs/reports/performance.md)

> The Lustre/Weka manifest records mpiFileUtils 0.12, Open MPI 5.0.9, GNU coreutils 9.8, and rsync 3.4.1.
>
> — [github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951…](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/docs/reports/performance.md)

> | XFS local       | Same host's local instance storage                        | 32 CPUs and 200G memory requested or allocated          |
>
> — [github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951…](https://github.com/wykurz/rcp/blob/8724ad8ddf1fcec61dbcf173bd7fd40e45b74951/docs/reports/performance.md)

</details>

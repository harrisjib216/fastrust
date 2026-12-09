# xsz (multi-threaded Btrfs compression analysis, compsize rewrite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-2.0-or-later` · 🟢 active

> compsize-compatible Btrfs compression reporter; on cold cache 1.5x faster single-threaded and 5.4x with 4 threads than compsize on an SSD volume, 2.5x-2.9x on an HDD.

| | |
|---|---|
| **Beats** | compsize (C), the standard Btrfs compression-ratio reporter |
| **Claimed result** | SATA SSD (5663444 files): xsz -j1 1:14.13 elapsed, xsz -j4 0:20.42, compsize 1:50.07; system time 37.46 / 37.88 / 72.98 s; max RSS 31420 / 35820 / 80132 KB. HDD (393486 files): xsz -j1 1:07.54, xsz -j4 0:57.72, compsize 2:49.78. |
| **Workload** | Reporting compression types and ratios for a whole Btrfs mount: an SSD volume with snapshots and media (827G on disk, 1.3T referenced) and an HDD with many small files (29G), cold cache |
| **Metric** | elapsed wall time (time), single run |
| **Hardware** | SATA SSD and HDD (CPU not stated) |
| **OS** | Linux (Btrfs) |
| **Last commit** | 2026-09-18 |
| **Platforms** | Linux with Btrfs |
| **Install** | nix run github:SaltyKitkat/xsz, or cargo build --release |
| **Links** | [repository](https://github.com/SaltyKitkat/xsz) · [documentation](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md) · [benchmark](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md) |

## Verdict

With the cache cleared before each run, xsz reported identical totals and took 1:14.13 single-threaded and 0:20.42 with -j4 against 1:50.07 for compsize on a 5.66-million-file SATA SSD volume (1.5x and 5.4x), and 1:07.54 / 0:57.72 against 2:49.78 on an HDD with 393,486 files (2.5x and 2.9x) (ratios derived from page data). Even one thread is faster because it issues far fewer open/close syscalls; extra threads help on SSDs and little on HDDs.

**Why tier C:** First-party; raw `time` output for both tools on the same volumes with cache cleared, but single runs, unstated CPU, kernel and compsize version, and private filesystems.

## Use it when

- You run compsize on large Btrfs volumes or snapshots and wait minutes for it

## Skip it when

- You need byte-identical output to compsize: xsz rounds instead of truncating and treats symlinks and inline dedup differently

## How it is fast

Fewer open and close syscalls per file, the per-file extent ioctls (where most time goes) and the directory walk spread over worker threads, plus an optional -t mode that scans the Btrfs tree directly instead of opening files.

## What it costs

- Uses more CPU at once (209% with -j4)
- Btrfs-only, needs root like compsize

## Problems with the evidence

- Single runs with no CPU or compsize version stated
- Private volumes; the gain depends on disk type and cache state (the README notes multithreading barely helps on HDD)
- Less widely tested than compsize, per its own FAQ

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> On a SATA SSD device, with some snapshots for backing up, and some large media files.  Cache is cleared before each run.
>
> — [github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484…](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md)

> $ sudo time ./xsz -j1 /mnt/1 Processed 5663444 files, 1097233 regular extents (3859780 refs), 3459956 inline.
>
> — [github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484…](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md)

> 4.27user 37.46system 1:14.13elapsed 56%CPU (0avgtext+0avgdata 31420maxresident)k
>
> — [github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484…](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md)

> 4.89user 37.88system 0:20.42elapsed 209%CPU (0avgtext+0avgdata 35820maxresident)k
>
> — [github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484…](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md)

> 3.72user 72.98system 1:50.07elapsed 69%CPU (0avgtext+0avgdata 80132maxresident)k
>
> — [github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484…](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md)

> $ sudo time ./xsz -j1 /mnt/guest Processed 393486 files, 215207 regular extents (215207 refs), 178308 inline.
>
> — [github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484…](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md)

> 0.37user 3.47system 1:07.54elapsed 5%CPU
>
> — [github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484…](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md)

> 0.40user 3.97system 0:57.72elapsed 7%CPU
>
> — [github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484…](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md)

> 0.42user 9.45system 2:49.78elapsed 5%CPU
>
> — [github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484…](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md)

> A: TL;DR: Because we use multi-threading, and do less syscalls.
>
> — [github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484…](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md)

> And, `xsz` is not widely used and tested like `compsize`.
>
> — [github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484…](https://github.com/SaltyKitkat/xsz/blob/33928368b156efab1ee954ac165ddf04484df4a3/README.md)

</details>

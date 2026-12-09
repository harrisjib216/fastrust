# rustyfiles (Windows file manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [File managers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> GPU-drawn Rust file manager for Windows that opened folders about 5x faster than File Explorer from a cold start and copied 10,000 small files 17x faster.

| | |
|---|---|
| **Beats** | Windows 11 File Explorer (and Windows' own copy engine) |
| **Claimed result** | Opening a 100,000-file folder: 101 ms (resident) or 237 ms (cold start) vs File Explorer 1,148 ms; empty folder 52/180 ms vs 972 ms. Copying 10,000 small files (40 MB) NVMe to NVMe: 1.0 s vs 17.0 s (robocopy /MT:16 also 1.0 s); 3.3 GB of photos 0.70 s vs 1.32 s; one 4.3 GB file 1.53 s vs 1.92 s (FastCopy 1.35 s); 10,000 files to a DRAM-less exFAT SSD 3.9 s vs 44.9 s (robocopy 2.0 s). 20,000 files to the Recycle Bin 0.02 s vs 2.3 s; extracting a 10,000-file ZIP 3.2 s vs 26.2 s; indexed name search over 3.6 million entries 0.38 s vs 1.8 s |
| **Workload** | Opening folders of 0 to 100,000 files in a new window, copying small and large files between NVMe SSDs, deleting to the Recycle Bin, extracting a ZIP, and name search, all with files in the OS cache |
| **Metric** | Wall time to a settled list or to the operation's completion (median of three) |
| **Hardware** | AMD Ryzen 7 9800X3D, 32 GB RAM, NVMe SSD |
| **OS** | Windows 11 |
| **Toolchain** | Release build of rustyfiles 1.1.5 (rustc version not stated) |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Windows (macOS in beta) |
| **Install** | Installer from GitHub Releases or its Scoop bucket |
| **Links** | [repository](https://github.com/gelenmedya/rustyfiles) · [benchmark](https://github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd54952c4849bc/README.md) |

## Verdict

On one stated machine, with medians of three runs and other file managers in the same table, rustyfiles opened every folder faster than File Explorer (237 ms from a cold start vs 1,148 ms for 100,000 files), copied 10,000 small files in 1.0 s vs 17.0 s and extracted a 10,000-file ZIP in 3.2 s vs 26.2 s. The small-file copy win matches robocopy /MT:16 rather than beating it, and FastCopy was faster on a single large file.

**Why tier A:** First-party, but the machine (Ryzen 7 9800X3D, Windows 11), versions and dates are stated, the folder timings come from a speed test built into the open-source app, and the copy benchmark is a published example (crates/rf-win/examples/copybench.rs).

## Use it when

- You browse very large folders or copy thousands of small files on Windows and Explorer's latency is the bottleneck
- You want indexed file-name search and archive browsing without extra tools

## Skip it when

- You copy single large files or to spinning disks, where it was no faster than FastCopy or behaves like Explorer
- Scripts already use robocopy /MT, which matched it on small files and beat it on the exFAT SSD

## How it is fast

Folder listings are read on background threads and drawn with gpui; a resident process (optional) skips app start-up; its copy engine copies many small files in parallel like robocopy /MT, and name search answers from an in-memory index of the drives kept current by a folder watcher and the NTFS change journal.

## What it costs

- A resident background process trades memory for the fastest open times
- Windows-first: the macOS build is a beta

## Problems with the evidence

- File Explorer was timed on 2026-12-02 and rustyfiles on 2026-12-08 on the same machine; the search figure is from rustyfiles 0.4
- The fastest folder figures assume rustyfiles is already running in the background
- Single machine, first-party, all files in the Windows file cache

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | Empty folder | **52 ms** | 180 ms | 972 ms | 700 ms | 74 ms | 291 ms | 494 ms | 544 ms | | 1,000 files | **52 ms** | 195 ms | 1,147 ms | 1,489 ms | 78 ms | 300 ms | 824 ms | 590 ms | | 10,000 files | **55 ms** | 216 ms | 1,088 ms | 1,707 ms | 84 ms | 313 ms | 1,986 ms | 589 ms | | 100,000 files | **101 ms** | 237 ms | 1,148 ms | 3,962 ms | 111 ms | 362 ms | 14,913 ms | 1,395 ms |
>
> — [github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd5…](https://github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd54952c4849bc/README.md)

> Measured on one machine (Ryzen 7 9800X3D, 32 GB, NVMe SSD, Windows 11): rustyfiles 1.1.5, Files 4.3 and Arke 0.12 on 2026-12-08; File Explorer (except the empty folder), Explorer++ and Double Commander on 2026-12-02.
>
> — [github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd5…](https://github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd54952c4849bc/README.md)

> | 10,000 small files (40 MB) | **1.0 s** | 17.0 s | **1.0 s** | 5.1 s | 5.3 s | | 150 photos and clips (3.3 GB) | **0.70 s** | 1.32 s | 0.82 s | 0.98 s | 3.02 s | | One 4.3 GB file | 1.53 s | 1.92 s | 1.66 s | **1.35 s** | 3.41 s | | 10,000 small files to a DRAM-less SSD (exFAT) | 3.9 s | 44.9 s | **2.0 s** | 32.5 s | 17.4 s |
>
> — [github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd5…](https://github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd54952c4849bc/README.md)

> | 20,000 files (2.48 GB) to the Recycle Bin | **0.02 s** | 2.3 s | | Extracting a ZIP of 10,000 files | **3.2 s** | 26.2 s |
>
> — [github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd5…](https://github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd54952c4849bc/README.md)

> Searching every subfolder of a user folder with 3.6 million files and folders for "rapor", timed until the results on screen stopped changing:
>
> — [github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd5…](https://github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd54952c4849bc/README.md)

> | rustyfiles 0.4 | **0.38 s** | | File Explorer | 1.8 s (its fastest of 4 runs; the others took 11–32 s) |
>
> — [github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd5…](https://github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd54952c4849bc/README.md)

> The copy test script is `crates/rf-win/examples/copybench.rs`.
>
> — [github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd5…](https://github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd54952c4849bc/README.md)

</details>

# eDirStat (parallel disk usage analyzer with treemap GUI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> WinDirStat-style disk usage analyzer with a parallel work-stealing walker; 6x to 9.6x faster than QDirStat's Perl cache writer on warm caches, no data for its WinDirStat claim.

| | |
|---|---|
| **Beats** | QDirStat 2.0.01's qdirstat-cache-writer, the single-threaded Perl headless scanner shipped with QDirStat; WinDirStat 2.6.2 and WizTree 4.31 claimed without published numbers |
| **Claimed result** | Median of 5 warm runs, eDirStat vs qdirstat-cache-writer: dense git tree on NVMe 865.67ms vs 6.91s ('7.99x'); game library on SATA SSD 471.00ms vs 4.54s ('9.64x'); large files on HDD 5.48ms vs 33.06ms ('6.03x'); tiny files on HDD 537.08ms vs 3.54s ('6.60x'). Headline: 'Up to 9.6x speedup' vs QDirStat, 'Up to 2.8x speedup' vs WinDirStat and 'Up to 2.5x speedup' vs WizTree (no data for the last two). |
| **Workload** | End-to-end traversal of four real directory trees (a dense git checkout on NVMe btrfs, a Steam library on SATA SSD, and two btrfs HDDs), each tool launched as a subprocess after 2 warm-up runs |
| **Metric** | wall time (median of 5 runs) |
| **Hardware** | AMD Ryzen 9 9950X3D (32 threads); Samsung 990 Pro NVMe, Samsung 870 QVO SATA SSD, Seagate Exos X18 and Toshiba MG09 HDDs |
| **OS** | Linux 6.18.34-1-cachyos-lts |
| **Toolchain** | cargo bench --bench compare, release profile (lto = thin, codegen-units = 1); rustc version not stated |
| **Last commit** | 2026-12-03 |
| **Platforms** | Linux, Windows and macOS (NTFS MFT scanning on Windows and Linux) |
| **Install** | cargo install edirstat, the AUR package, or paid prebuilt binaries on itch.io |
| **Links** | [repository](https://github.com/Xangelix/edirstat) · [documentation](https://docs.rs/edirstat) · [benchmark](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/README.md) |

## Verdict

The published runs back a 6.0x to 9.6x lead over qdirstat-cache-writer on four directories, but that baseline is QDirStat's Perl background cache writer rather than the C++ scanner in the QDirStat application, and it writes a cache file (to /dev/null) while eDirStat only traverses; the 'up to 2.8x' and 'up to 2.5x' claims against WinDirStat and WizTree come with no numbers, only a pending video.

**Why tier C:** First-party; the comparison harness (crates/edirstat/benches/compare.rs), CPU, kernel, drives and per-run times are published, but there are 5 warm-cache runs per directory and no rustc version.

## Use it when

- You scan large, deeply nested trees on fast SSDs where a single-threaded walker leaves cores idle
- You want a treemap GUI with duplicate detection and saved snapshots

## Skip it when

- You only need a quick total, where du, dua or dust already run in parallel
- Your disk is a single spinning drive and the scan is cold, which the benchmark did not measure

## How it is fast

Directory traversal is spread over all CPU threads with a crossbeam-deque work-stealing scheduler (modelled on ripgrep's walker), results go into a compact arena, and the UI is decoupled from the scanner; on NTFS it can read the Master File Table directly.

## What it costs

- Uses every CPU thread during a scan
- Official prebuilt binaries are paid; source builds are free under MIT

## Problems with the evidence

- Compared against QDirStat's Perl cache writer, not the QDirStat GUI's C++ scanner
- Warm page cache after 2 warm-up runs; cold-cache scans were not measured
- No numbers published for the WinDirStat and WizTree claims

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> To evaluate traversal performance, `edirstat` includes a custom comparison benchmark target comparing it against `qdirstat-cache-writer` (the official headless command-line crawler shipped with `QDirStat` for background scanning).
>
> — [github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba…](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/README.md)

> Across a diverse suite of storage devices and directory layouts, **eDirStat** consistently exceeds the performance of `QDirStat` in duplicate, delivering up to a **9.6x speedup** (ranging from 6.0x to 9.6x) in scan time!
>
> — [github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba…](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/README.md)

> AMD Ryzen 9 9950X3D (32)  Linux 6.18.34-1-cachyos-lts
>
> — [github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba…](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/README.md)

> Median: 865.67ms   Mean  : 864.78ms QDirStat (Perl writer):   Min   : 6.70s   Max   : 7.31s   Median: 6.91s   Mean  : 6.98s Speedup (QDirStat / eDirStat): 7.99x
>
> — [github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba…](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/README.md)

> Median: 471.00ms   Mean  : 468.93ms QDirStat (Perl writer):   Min   : 4.24s   Max   : 8.45s   Median: 4.54s   Mean  : 5.32s Speedup (QDirStat / eDirStat): 9.64x
>
> — [github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba…](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/README.md)

> Median: 5.48ms   Mean  : 5.85ms QDirStat (Perl writer):   Min   : 32.67ms   Max   : 33.49ms   Median: 33.06ms   Mean  : 33.14ms Speedup (QDirStat / eDirStat): 6.03x
>
> — [github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba…](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/README.md)

> Median: 537.08ms   Mean  : 553.22ms QDirStat (Perl writer):   Min   : 3.50s   Max   : 4.24s   Median: 3.54s   Mean  : 3.77s Speedup (QDirStat / eDirStat): 6.60x
>
> — [github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba…](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/README.md)

> [**Up to 9.6x speedup** vs `QDirStat`](#vs-qdirstat-v2001)
>
> — [github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba…](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/README.md)

> ### Vs `WinDirStat` (v2.6.2)  A dense Windows primary drive.  `NVMe PCIe Gen3 [ntfs]`  **Up to 2.8x speedup**  video coming soon!
>
> — [github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba…](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/README.md)

> **Up to 2.5x speedup**
>
> — [github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba…](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/README.md)

> Performing 2 warm-up runs... Performing 5 sample runs...
>
> — [github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba…](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/README.md)

> Command::new("qdirstat-cache-writer")
>
> — [github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba…](https://github.com/Xangelix/edirstat/blob/63f4439ffe61d3c30e57fc86b30b6d7ba103d3f3/crates/edirstat/benches/compare.rs)

</details>

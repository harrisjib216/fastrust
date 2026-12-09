# Arke (Windows file manager with an MFT search index)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [File managers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `AGPL-3.0-only` · 🟢 active

> Rust file manager for Windows that indexes a disk about 2x faster than Everything and opens a 100,000-file folder 3x faster than File Explorer.

| | |
|---|---|
| **Beats** | Windows 11 File Explorer; Everything 1.4.1 for whole-disk indexing |
| **Claimed result** | Whole-disk index of about 4 million files: about 10 s and 130 MB vs Everything 1.4.1 21 s and 400 MB. Open a 100,000-file folder: about 0.7 s, 128 MB vs File Explorer 2–3 s (File Pilot 1.0–1.4 s). 20,000 files (2.48 GB) to the Recycle Bin: 0.2 s vs File Explorer 47.3 s. Independent run (rustyfiles README): 100,000-file folder 362 ms from scratch (111 ms resident) vs File Explorer 1,148 ms; Recycle Bin 22 ms vs 2.3 s |
| **Workload** | Building an NTFS MFT name index of a whole disk, opening a generated 100,000-file folder from a cold start, finding one file on C:, and sending 20,000 files in 20 folders to the Recycle Bin |
| **Metric** | Wall time (median of three for folder open) and working-set memory |
| **Hardware** | Intel Core i9-13900, 64 GB RAM, Samsung 990 PRO NVMe (cross-check: Ryzen 7 9800X3D, 32 GB) |
| **OS** | Windows 11 build 26200, real-time antivirus on |
| **Toolchain** | Release build of Arke 0.12 (MSRV 1.100) |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Windows (MFT index and shell integration are Windows-specific) |
| **Install** | Installer or portable build from GitHub Releases |
| **Links** | [repository](https://github.com/koimsurai/arke) · [benchmark](https://github.com/koimsurai/arke/blob/42f65b11e6292afedf53f85317f7474d2c52c629/docs/benchmarks.md) |

## Verdict

Arke's own single-PC figures (index 4 million files in about 10 s vs Everything's 21 s, open a 100,000-file folder in about 0.7 s vs Explorer's 2-3 s, Recycle Bin 0.2 s vs 47.3 s) point the same way as a competitor's independent run on another PC, where Arke opened the 100,000-file folder in 362 ms from scratch vs Explorer's 1,148 ms and recycled 20,000 files in 22 ms vs 2.3 s. The 47.3 s Explorer figure is inflated by real-time antivirus on the author's PC.

**Why tier C:** First-party; method, machine and cache state are described and the index benchmark (arke --bench index) and folder generator ship in the repository, but timings are rounded 'about' figures; the cross-check comes from the rustyfiles README, a competing project.

## Use it when

- You search whole NTFS drives by name and want Everything-style speed inside the file manager
- You browse or delete very large folders on local SSDs

## Skip it when

- Your files live on network drives or OneDrive, which Arke leaves to Windows' slower paths
- AGPL licensing is a problem for redistribution or embedding

## How it is fast

A search service reads the NTFS master file table directly and keeps it current from the change journal, so whole-disk search needs no crawling; folder listings are virtualized in a gpui window, and large folders go to the Recycle Bin in one move instead of Windows' per-file checks.

## What it costs

- Fast Recycle Bin skips Windows' per-file checks on local drives (can be turned off)
- Windows only

## Problems with the evidence

- The 47.3 s Explorer Recycle Bin time was measured with real-time antivirus on; another PC measured Explorer at 2.3 s for the same job
- Search 'results appear as you type' has no number; Explorer's slow result is outside the Windows Search index, per the README
- Figures are rounded and from one PC

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | Build the whole-disk index from scratch (about 4 million files) | about 10 s, about 130 MB of memory afterwards | Everything 1.4.1: 21 s, about 400 MB | | Find one file anywhere on C: | results appear as you type | Files 4.3: about 26 s · File Explorer: no result after 30 s* | | Open a folder with 100,000 files | about 0.7 s, 128 MB | File Pilot 0.8.5: 1.0–1.4 s, 563 MB · File Explorer: 2–3 s | …
>
> — [github.com/koimsurai/arke/blob/42f65b11e6292afedf53f85317f7474d2c52…](https://github.com/koimsurai/arke/blob/42f65b11e6292afedf53f85317f7474d2c52c629/README.md)

> One PC: Intel i9-13900, 64 GB RAM, Samsung 990 PRO NVMe, Windows 11 (build 26200), with real-time antivirus scanning on, which slows every program down. File system caches were warm.
>
> — [github.com/koimsurai/arke/blob/42f65b11e6292afedf53f85317f7474d2c52…](https://github.com/koimsurai/arke/blob/42f65b11e6292afedf53f85317f7474d2c52c629/docs/benchmarks.md)

> - **Folder**: a folder of 100,000 generated files (`cargo run -p genfiles -- 100000`), opened from a   cold start of each program; median of three runs after a warm-up, timed until the window stopped   changing.
>
> — [github.com/koimsurai/arke/blob/42f65b11e6292afedf53f85317f7474d2c52…](https://github.com/koimsurai/arke/blob/42f65b11e6292afedf53f85317f7474d2c52c629/docs/benchmarks.md)

> - Big folders go to the Recycle Bin at once on local drives, since Windows doesn't check every file   first. Restore works as usual, and anything Arke can't vouch for (network drives, OneDrive, files   in use, policies) is left to Windows. It can be turned off in Settings. Loose files take a few   milliseconds each, still two to six times faster than Windows.
>
> — [github.com/koimsurai/arke/blob/42f65b11e6292afedf53f85317f7474d2c52…](https://github.com/koimsurai/arke/blob/42f65b11e6292afedf53f85317f7474d2c52c629/docs/features.md)

> The Recycle Bin race is [Arke's own](https://github.com/Koimsurai/Arke/blob/main/docs/benchmarks.md): 20 folders of 1,000 files, timed from the Delete key until the folder is gone. Arke 0.12 took 22 ms on the same files (median of three; rustyfiles 19 ms).
>
> — [github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd5…](https://github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd54952c4849bc/README.md)

> | 20,000 files (2.48 GB) to the Recycle Bin | **0.02 s** | 2.3 s |
>
> — [github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd5…](https://github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd54952c4849bc/README.md)

> | 100,000 files | **101 ms** | 237 ms | 1,148 ms | 3,962 ms | 111 ms | 362 ms | 14,913 ms | 1,395 ms |
>
> — [github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd5…](https://github.com/gelenmedya/rustyfiles/blob/bce2a9d9f7cca8c93b0df40e09cd54952c4849bc/README.md)

</details>

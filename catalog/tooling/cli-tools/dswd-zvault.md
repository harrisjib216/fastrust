# zVault (deduplicating backup tool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0` · 🔴 abandoned

> Deduplicating backup tool with FastCDC chunking and brotli compression; it beat borg's zlib mode 3x at equal size in 2018, but was never compared to borg's lz4 default or zstd.

| | |
|---|---|
| **Beats** | BorgBackup (borg create) with no compression and with zlib, plus attic and zbackup, on the same data |
| **Claimed result** | Silesia corpus, first backup: zvault/brotli3 4.0s into 65 MiB vs borg 4.2s into 203 MiB (no compression) and borg/zlib 13.2s into 66 MiB (about 3.3x faster than borg/zlib at equal size, derived from page data); unchanged second run 0.0s vs 0.5s and 0.4s. Ubuntu 16.04 docker image: zvault/brotli3 2.0s (30 MiB) vs borg 3.0s (83 MiB) and borg/zlib 7.9s (36 MiB); attic 12.7s and zbackup 52.3s on Silesia |
| **Workload** | First and second (unchanged) backup of the Silesia compression corpus and of an Ubuntu 16.04 docker image into a fresh local repository |
| **Metric** | wall-clock time per backup run; repository size |
| **Measured** | 2018-03 |
| **Last commit** | 2018-03-08 |
| **Platforms** | Linux (FUSE mount optional) |
| **Install** | Build from source with cargo build --release (not published on crates.io); Debian packages were offered upstream |
| **Links** | [repository](https://github.com/dswd/zvault) · [documentation](https://github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706e/docs/comparison.md) · [benchmark](https://github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706e/docs/comparison.md) |

## Verdict

On the author's March 2018 run zVault with brotli level 3 backed up the Silesia corpus in 4.0s into 65 MiB, where borg took 4.2s uncompressed (203 MiB) and 13.2s with zlib (66 MiB): about 3.3x faster than borg at the same size (derived from page data), with the same pattern on an Ubuntu image (2.0s vs 7.9s). But borg was not run with its own default, lz4, nor with the zstd compressor it had shipped in 1.1.4 three months earlier, which sit exactly on that speed/size trade-off; the corpora are 200 MB, the machine is not given, and zVault has had no commit since March 2018.

**Why tier C:** First-party comparison with the full shell trace committed next to it; no hardware, OS or tool versions are given and the runs are single wall-clock timings.

## Use it when

- Reading the design: the comparison shows how much the compressor choice dominates first-backup time.

## Skip it when

- You need a maintained backup tool: zVault has had no commits since 2018; borg 1.4, restic or rustic are maintained.
- You want the trade-off it measured: borg's zstd or lz4 modes give a similar speed/size point today.

## How it is fast

Files are cut into content-defined chunks with FastCDC, fingerprints go into a memory-mapped hash table so known chunks are skipped without I/O, unmodified files are recognised from the previous backup's metadata, and chunks are bundled and compressed with brotli at a low level, which compresses about as well as zlib at a fraction of its time.

## What it costs

- Repository format and tool are pre-1.0 and unmaintained.
- Higher brotli or lzma levels trade much more time for a few MiB (16.1s and 45.1s on Silesia).

## Problems with the evidence

- borg was run with -C none and -C zlib only; its default (lz4 since 1.1) and zstd (new in 1.1.4, 2017-12-31) were not measured.
- Machine, OS and the versions of borg, attic and zbackup are not stated; each figure is one run.
- Both data sets are small (the repositories are 22-203 MiB), so fixed start-up costs weigh heavily.
- The 0.0s second runs reflect zVault skipping unchanged files from metadata; borg's files cache does the same, at 0.4-0.5s.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | zvault/brotli3 |    4.0s |    0.0s |    65 MiB | | zvault/brotli6 |   16.1s |    0.0s |    58 MiB | | zvault/lzma2   |   45.1s |    0.0s |    55 MiB | | attic          |   12.7s |    0.3s |    68 MiB | | borg           |    4.2s |    0.5s |   203 MiB | | borg/zlib      |   13.2s |    0.4s |    66 MiB | | zbackup        |   52.3s |    2.0s |    52 MiB |
>
> — [github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706…](https://github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706e/docs/comparison.md)

> ## Ubuntu 16.04 docker image
>
> — [github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706…](https://github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706e/docs/comparison.md)

> | zvault/brotli3 |    2.0s |    0.1s |    30 MiB |
>
> — [github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706…](https://github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706e/docs/comparison.md)

> | borg           |    3.0s |    0.9s |    83 MiB | | borg/zlib      |    7.9s |    1.0s |    36 MiB |
>
> — [github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706…](https://github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706e/docs/comparison.md)

> ++ borg create -C none repos/borg::silesia1 test_data/silesia
>
> — [github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706…](https://github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706e/docs/Comparison.txt)

> ++ borg create -C zlib repos/borg-zlib::silesia1 test_data/silesia
>
> — [github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706…](https://github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706e/docs/Comparison.txt)

> A blazingly fast memory-mapped hash table tracks the fingerprints of all known chunks so that chunks that are already in the repository can be skipped quickly.
>
> — [github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706…](https://github.com/dswd/zvault/blob/98a09fea2ee86351df66e448d9e6f05927cf706e/README.md)

> - use lz4 compression by default, #2179
>
> — [github.com/borgbackup/borg/blob/74c1e8f4c14acbd85699a1042296b6155db…](https://github.com/borgbackup/borg/blob/74c1e8f4c14acbd85699a1042296b6155db5bdc5/docs/changes.rst)

> Version 1.1.4 (2017-12-31)
>
> — [github.com/borgbackup/borg/blob/74c1e8f4c14acbd85699a1042296b6155db…](https://github.com/borgbackup/borg/blob/74c1e8f4c14acbd85699a1042296b6155db5bdc5/docs/changes.rst)

> - added zstd compression. try it!
>
> — [github.com/borgbackup/borg/blob/74c1e8f4c14acbd85699a1042296b6155db…](https://github.com/borgbackup/borg/blob/74c1e8f4c14acbd85699a1042296b6155db5bdc5/docs/changes.rst)

</details>

# arx (mountable, random-access file archive on the Jubako container format)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> tar alternative whose archives list and extract single files 10x to 75x faster than tar.zst and mount directly, but take longer to create.

| | |
|---|---|
| **Beats** | tar piped through zstd -5 -T16 (tar.zst), with zip and squashfs (kernel and FUSE mounts) alongside; tar and zip mounted through archivemount |
| **Claimed result** | Other format's time as a percentage of arx's (A ratio > 100% means Arx is better). Entire Linux source tree, tar.zst: creation 70%, extraction 215%, listing 3595%, single-file dump 7561%; zip: creation 1511%, extraction 1436%. Documentation subtree, tar.zst: 93%, 171%, 1012%, 750%. Drivers subtree, tar.zst: 86%, 213%, 4961%, 7010%. Linux source: arx 02s104ms to create and 435ms846μs to extract (170.97 MB) vs tar.zst 01s479ms and 938ms758μs (168.77 MB). Kernel build from a mounted arx archive: 40m vs 32m from the plain filesystem |
| **Workload** | Create, size, extract, list, diff-through-mount and dump one file for the Linux kernel source tree, its Documentation directory and its drivers directory, with archives and output on tmpfs. |
| **Metric** | time and archive size |
| **OS** | Linux (FUSE mounts; squashfs also mounted by the kernel) |
| **Measured** | 2024-07-25 |
| **Last commit** | 2026-09-20 |
| **Platforms** | Linux and macOS (mounting via FUSE); Python bindings |
| **Install** | cargo install arx (needs fuse3 development headers) |
| **Links** | [repository](https://github.com/jubako/arx) · [documentation](https://docs.rs/arx) · [benchmark](https://github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a/README.md) |

## Verdict

On three Linux kernel trees in tmpfs, arx lists an archive 10x to 50x faster than tar.zst and pulls out a single file 7.5x to 75x faster, extracts everything about 2x faster, and beats zip on every column, at about the same size as tar.zst. But the README's 'fast creation' does not hold against tar.zst: tar.zst needed only 70% to 93% of arx's creation time, and squashfs 65% to 78%. The case for arx is random access and mounting, not archiving speed.

**Why tier C:** First-party; the comparison script with every command line is in the repository, but the CPU, OS and arx build are not stated.

## Use it when

- Shipping large trees that people browse, mount or pull single files from
- Replacing zip, which was slower on every measured operation

## Skip it when

- Write-once backups that are only ever fully extracted, where tar.zst creates faster at the same size
- Interchange with tools that only read tar or zip

## How it is fast

The Jubako container keeps a directory index and compresses content in independently addressable clusters, so listing reads only the index and a single file is found and decompressed without scanning the archive, unlike a tar stream; the same index serves a FUSE mount.

## What it costs

- Slower archive creation than tar.zst and squashfs
- A new format with a small tool ecosystem

## Problems with the evidence

- Hardware and OS not stated; everything ran on tmpfs
- Measured against one tar.zst setting (zstd -5 with 16 threads)
- Compiling the kernel from a mounted arx archive took 40 minutes against 32 from the plain filesystem

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> **Ratio `<Archive> time / Arx time` (A ratio > 100% means Arx is better):**
>
> — [github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a…](https://github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a/README.md)

> |          Tar |      70% |  99% |    215% |   3595% |          - | 7561% | |          Zip |    1511% | 148% |   1436% |   1152% |          - |  431% |
>
> — [github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a…](https://github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a/README.md)

> |          Tar |      93% |  87% |    171% |   1012% |     53997% | 750% |
>
> — [github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a…](https://github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a/README.md)

> |          Tar |      86% | 100% |    213% |   4961% |          - | 7010% |
>
> — [github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a…](https://github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a/README.md)

> |          Arx | 02s104ms | 170.97 MB | 435ms846μs | 022ms238μs |   02s829ms | 010ms613μs |
>
> — [github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a…](https://github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a/README.md)

> |          Tar | 01s479ms | 168.77 MB | 938ms758μs | 799ms550μs |          - | 802ms427μs |
>
> — [github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a…](https://github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a/README.md)

> |  Arx |         40m | |   FS |         32m |
>
> — [github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a…](https://github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a/README.md)

> All tests were run on a tmpfs (archive and extracted files stored in memory).
>
> — [github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a…](https://github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a/README.md)

> Arx archives are slightly larger (about 1%) than tar.zst archives but 15% smaller than squashfs. Creation and full extraction times are comparable to other formats, but listing files and accessing individual files from the archive are much faster using arx or squashfs.
>
> — [github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a…](https://github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a/README.md)

> * **Fast Creation and Extraction:**  Arx leverages optimized compression algorithms and a structured data layout for significantly faster archive creation and extraction times compared to traditional methods, particularly for larger datasets.
>
> — [github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a…](https://github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a/README.md)

> ["zstd", "--no-progress", "-q", "-5", "-T16", "-o", archive],
>
> — [github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a…](https://github.com/jubako/arx/blob/83da7da6a585c7866eb631751a65e7e6fd482d1a/script/compare_archive.py)

</details>

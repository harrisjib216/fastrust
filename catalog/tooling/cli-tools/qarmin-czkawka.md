# Czkawka (duplicate and junk file finder, duplicate search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Multi-tool cleaner (duplicates, empty files, similar images and more) with CLI and GUIs; one independent 2021 run found duplicates about 2.7x faster than fdupes, though 3.7x slower than fclones.

| | |
|---|---|
| **Beats** | fdupes 2.1.1 and jdupes 1.18.2 (independent run); FSlint 2.4.7 and dupeGuru 4.1.1 (the author's own, since removed) |
| **Claimed result** | fclones README (independent), NVMe SSD, 1,460,720 paths and 316 GB, page cache dropped before each run: Czkawka 3.1.0 2:09.00 vs fdupes 5:46.19, jdupes 5:01.91 and rmlint 2:28.43, about 2.7x, 2.3x and 1.15x (derived from page data); fclones 0:34.59. Peak memory 1.4 GB vs 342 MB for fdupes. Czkawka README before the benchmark section was removed (first-party), 363 215 files on a 256 GB SSD: FSlint 2.4.7 86s first run and 43s second, Czkawka 3.0.0 8s and 7s, DupeGuru 4.1.1 22s and 21s. |
| **Workload** | Find duplicate files in a large tree (1.46 million files and 316 GB in the independent run; 363,215 files and 221.8 GB with a 1 KB minimum size in the author's run) |
| **Metric** | time |
| **Hardware** | Independent run: Dell Precision 5520, Xeon E3-1505M v6 at 3.00 GHz, 32 GB RAM, 512 GB NVMe SSD. Author's run: i7-4770, 256 GB SSD |
| **OS** | Ubuntu Linux 20.10 (kernel 5.8.0-53) for the independent run; not stated for the author's |
| **Toolchain** | Czkawka 3.1.0 (independent) and 3.0.0 (author); fdupes 2.1.1, jdupes 1.18.2, rmlint 2.9.0, FSlint 2.4.7, DupeGuru 4.1.1 |
| **Measured** | 2021-06 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Linux, macOS and Windows (CLI and GUIs); Android (Cedinia) |
| **Install** | cargo install czkawka_cli (or release binaries, Flatpak, or your package manager), then czkawka_cli dup -d <dir> |
| **Links** | [repository](https://github.com/qarmin/czkawka) · [documentation](https://github.com/qarmin/czkawka/blob/master/instructions/Instruction.md) · [benchmark](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md#benchmarks) |

## Verdict

In fclones' independent cold-cache run Czkawka 3.1.0 found duplicates among 1.46 million files in 2:09.00 against 5:46.19 for fdupes and 5:01.91 for jdupes (about 2.7x and 2.3x), and the author's own 2021 run had it at 8 s against 86 s for the Python FSlint. Both are from 2021, and in the same independent run fclones was 3.7x faster than Czkawka and used a fifth of the memory.

**Why tier B:** The fdupes and jdupes comparison was run by the author of a competing tool (fclones), with machine, kernel and versions stated but a private file set; the FSlint numbers are first-party and were taken out of the README in February 2024.

## Use it when

- You want a GUI or a single tool that also finds empty folders, similar images, broken files and similar music
- Repeated scans of the same tree, where the hash cache makes later runs much faster
- Replacing fdupes or the unmaintained FSlint on multi-core machines

## Skip it when

- Pure duplicate finding at scale from the command line, where fclones was 3.7x faster in the same run
- Memory-constrained machines: it peaked at 1.4 GB on the large file set, against 266 MB for fclones and 342 MB for fdupes
- You need a byte-for-byte check before deleting; it relies on hashes

## How it is fast

Files are grouped by size, then by a partial hash of a small chunk (a prehash) so most non-duplicates are dropped without being read in full, and only the survivors get a full Blake3 (or XXH3 or CRC32) hash. Hashing runs on all cores, and hashes are cached on disk so later scans of the same tree skip unchanged files.

## What it costs

- High peak memory on large trees in the independent run (1.4 GB)
- Hash-only comparison: no byte-by-byte confirmation of duplicates
- The default GUI (Krokiet) is GPL-3.0, unlike the MIT core and CLI

## Problems with the evidence

- Both measurements are from 2021 with Czkawka 3.x; the current release is 12.x, and no newer numbers were found
- The author removed the README's benchmark section in February 2024 without replacing it
- The independent run used a private file set, and the SSD command lines are not shown
- FSlint and dupeGuru are Python tools; the author's run says nothing about C tools like fdupes or jdupes

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Before each run, the system page cache was evicted with `echo 3 > /proc/sys/vm/drop_caches`.
>
> — [github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef…](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md)

> - Model: Dell Precision 5520 - CPU: Intel(R) Xeon(R) CPU E3-1505M v6 @ 3.00GHz - RAM: 32 GB - Storage: local NVMe SSD 512 GB  - System: Ubuntu Linux 20.10, kernel 5.8.0-53-generic - Task: 1,460,720 paths, 316 GB of data
>
> — [github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef…](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md)

> fclones                                                |  0.12.1   | Rust      |  0:34.59          | 266 MB
>
> — [github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef…](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md)

> [czkawka](https://qarmin.github.io/czkawka/)           |  3.1.0    | Rust      |  2:09.00          | 1.4 GB [rmlint](https://github.com/sahib/rmlint)              |  2.9.0    | C, Python |  2:28.43          | 942 MB [jdupes](https://github.com/jbruchon/jdupes)           |  1.18.2   | C         |  5:01.91          | 332 MB
>
> — [github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef…](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md)

> [fdupes](https://github.com/adrianlopezroche/fdupes)   |  2.1.1    | C         |  5:46.19          | 342 MB
>
> — [github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef…](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md)

> Since Czkawka is written in Rust and it aims to be a faster alternative to FSlint or DupeGuru which are written in Python, we need to compare the speed of these tools.  I tested it on a 256 GB SSD and an i7-4770 CPU.
>
> — [github.com/qarmin/czkawka/blob/51198c20438f7d964d58c012968fe7bc734d…](https://github.com/qarmin/czkawka/blob/51198c20438f7d964d58c012968fe7bc734dee39/README.md)

> The disk contained 363 215 files, took 221,8 GB and had 62093 duplicate files in 31790 groups which occupied 4,1 GB.  I set the minimal file size to check to 1KB on all programs.
>
> — [github.com/qarmin/czkawka/blob/51198c20438f7d964d58c012968fe7bc734d…](https://github.com/qarmin/czkawka/blob/51198c20438f7d964d58c012968fe7bc734dee39/README.md)

> | FSlint 2.4.7 (First Run)    |      86s       | | FSlint 2.4.7 (Second Run)   |      43s       | | Czkawka 3.0.0 (First Run)   |       8s       | | Czkawka 3.0.0 (Second Run)  |       7s       | | DupeGuru 4.1.1 (First Run)  |      22s       | | DupeGuru 4.1.1 (Second Run) |      21s       |
>
> — [github.com/qarmin/czkawka/blob/51198c20438f7d964d58c012968fe7bc734d…](https://github.com/qarmin/czkawka/blob/51198c20438f7d964d58c012968fe7bc734dee39/README.md)

> Czkawka uses hashes only (size + prehash + full hash pipeline) - no byte-by-byte comparison.
>
> — [github.com/qarmin/czkawka/blob/9945e3521593e5c17247062942906aa0cc04…](https://github.com/qarmin/czkawka/blob/9945e3521593e5c17247062942906aa0cc04b60e/instructions/FAQ.md)

</details>

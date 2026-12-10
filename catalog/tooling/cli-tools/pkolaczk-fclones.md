# fclones (duplicate file finder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Parallel duplicate file finder that rules out files by size and by hashes of their first and last blocks before hashing them whole; 9x to 10x faster than fdupes and jdupes on an SSD in its README.

| | |
|---|---|
| **Beats** | fdupes (2.1.1 on SSD, 1.6.1 on HDD) and jdupes (1.18.2 on SSD, 1.9 on HDD), with rmlint, rdfind, czkawka, yadf, dupe-krill and dupeGuru alongside |
| **Claimed result** | SSD, 1,460,720 paths and 316 GB, page cache dropped before each run: fclones 0.12.1 0:34.59 vs fdupes 2.1.1 5:46.19, jdupes 1.18.2 5:01.91, rdfind 5:53.07, rmlint 2:28.43 and czkawka 3.1.0 2:09.00; about 10x fdupes, 8.7x jdupes and 4.3x rmlint (derived from page data). Peak memory 266 MB vs 342 MB (fdupes) and 942 MB (rmlint). HDD, 51370 paths and 2 GB: fclones 0.9.1 0:19.45 vs fdupes 1.6.1 1:33.71, jdupes 1.9 1:18.47 and rdfind 0:33.70; about 4.8x fdupes, 4x jdupes and 1.7x rdfind (derived from page data). |
| **Workload** | Find groups of identical files in a large directory tree, cold page cache: 1.46 million files (316 GB) on a laptop NVMe SSD, and 51,370 files (2 GB, 6,811 duplicates) on a 7200 RPM SATA disk |
| **Metric** | time |
| **Hardware** | SSD run: Dell Precision 5520, Xeon E3-1505M v6 at 3.00 GHz, 32 GB RAM, 512 GB NVMe SSD. HDD run: Dell Precision M4600, Core i7-2760QM at 2.40 GHz, 24 GB RAM, Seagate Momentus 7200 RPM SATA drive (EXT4) |
| **OS** | Ubuntu Linux 20.10 (kernel 5.8.0-53) for the SSD run; Mint Linux 19.3 (kernel 5.4.0-70) for the HDD run |
| **Toolchain** | fclones 0.12.1 (SSD) and 0.9.1 (HDD); fdupes 2.1.1 / 1.6.1, jdupes 1.18.2 / 1.9, rmlint 2.9.0, rdfind 1.4.1 / 1.3.5, czkawka 3.1.0 |
| **Measured** | 2021-06 |
| **Last commit** | 2025-03-03 |
| **Platforms** | Linux (best supported), macOS, Windows, FreeBSD; packaged for several distributions and as a snap |
| **Install** | cargo install fclones (or a release package, brew install fclones, snap install fclones) |
| **Links** | [repository](https://github.com/pkolaczk/fclones) · [documentation](https://docs.rs/fclones) · [benchmark](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md#benchmarks) |

## Verdict

In the README's cold-cache runs fclones found the duplicates among 1.46 million files on an NVMe SSD in 34.59 s against 5:46.19 for fdupes and 5:01.91 for jdupes (about 10x and 9x), and on a 7200 RPM disk in 19.45 s against 1:33.71 and 1:18.47 (about 4.8x and 4x). The runs are first-party and from 2021, with fclones 0.12 and 0.9; on the HDD rdfind was within 1.7x.

**Why tier B:** First-party runs with both machines, kernels, tool versions and file-set sizes stated; independently, yadf's author (a competitor) measured fclones 4.4x faster than jdupes with a cold cache and 2.3x warm on a stated NVMe machine, confirming the direction with a smaller gap. The file sets in both are private.

## Use it when

- Scanning large trees with many files on SSDs, where parallel hashing paid off most (about 10x fdupes)
- Spinning disks, where its read ordering kept it 4x ahead of fdupes and jdupes
- Scripted cleanup: it prints a report you can review and then feed to its remove, link or dedupe commands

## Skip it when

- You need byte-for-byte confirmation before deleting: fclones relies on 128-bit hashes and never compares contents directly
- Small directories, where any tool finishes in seconds

## How it is fast

Directory walking and hashing run on several threads, and it detects whether a device is an SSD or HDD to choose parallelism and access order, sorting reads by physical placement on spinning disks. Files are grouped by size, then by a hash of a small block at the start and at the end, so most non-duplicates are ruled out without reading them in full; only the survivors get a full 128-bit hash.

## What it costs

- No byte-by-byte comparison: a 128-bit hash collision, however unlikely, would be reported as a duplicate
- Slightly more memory than fdupes and jdupes on the small HDD set (18.1 MB vs 15.9 MB and 15.7 MB), though less than they used on the large SSD set

## Problems with the evidence

- First-party runs from 2021 with fclones 0.12.1 and 0.9.1; the current release is 0.35.0 and every competitor has also moved on (czkawka is now 12.x)
- The two tables use different machines, file sets and versions, so the SSD and HDD numbers are not comparable with each other
- The file sets are the author's own and the SSD command lines are not shown
- fdupes and jdupes run single-threaded, so on the SSD much of the gap is parallelism; on the HDD every tool, fclones included, ran on one thread
- Independently, the author of yadf (a competing Rust duplicate finder) benchmarked fclones 0.29.3 against jdupes 1.14.0 with hyperfine on a home directory of over 700k paths and 39 GB on an NVMe SSD (Intel i9-8950HK, Ubuntu 20.04), in the README shipped with yadf 1.3.0 in July 2024 (the run used yadf 1.1.0): 68.950 s vs 303.907 s with a cold cache (4.4x) and 7.435 s vs 16.787 s warm (2.3x, both derived from page data), a smaller cold-cache gap than fclones' own 8.7x; yadf itself was faster than fclones in both runs.

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-10</summary>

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

> [fdupes](https://github.com/adrianlopezroche/fdupes)   |  2.1.1    | C         |  5:46.19          | 342 MB [rdfind](https://github.com/pauldreik/rdfind)          |  1.4.1    | C++       |  5:53.07          | 496 MB
>
> — [github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef…](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md)

> - Model: Dell Precision M4600 - CPU: Intel(R) Core(TM) i7-2760QM CPU @ 2.40GHz - RAM: 24 GB - System: Mint Linux 19.3, kernel 5.4.0-70-generic - Storage: Seagate Momentus 7200 RPM SATA drive, EXT4 filesystem   - Task: 51370 paths, 2 GB data, 6811 (471 MB) duplicate files
>
> — [github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef…](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md)

> /usr/bin/time -v fclones -R <file set root>        /usr/bin/time -v jdupes -R -Q <file set root>       /usr/bin/time -v fdupes -R <file set root>
>
> — [github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef…](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md)

> fclones                                                |  0.9.1    | Rust     | 1       |   0:19.45       |  18.1 MB [rdfind](https://github.com/pauldreik/rdfind)          |  1.3.5    | C++      | 1       |   0:33.70       |  18.5 MB
>
> — [github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef…](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md)

> [jdupes](https://github.com/jbruchon/jdupes)           |  1.9      | C        | 1       |   1:18.47       |  15.7 MB [fdupes](https://github.com/adrianlopezroche/fdupes)   |  1.6.1    | C        | 1       |   1:33.71       |  15.9 MB
>
> — [github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef…](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md)

> Note that there is no byte-by-byte comparison of files anywhere. All available hash functions are at least  128-bit wide
>
> — [github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef…](https://github.com/pkolaczk/fclones/blob/a74f90d293e05856d19a4c0ac2b29b46ef16cf23/fclones/README.md)

> My home directory contains upwards of 700k paths and 39 GB of data
>
> — [docs.rs/crate/yadf/1.3.0/source/README.md](https://docs.rs/crate/yadf/1.3.0/source/README.md)

> | [`fclones`][0]                  |  0.29.3 | 68.950 ± 3.694 | 63.165 | 73.534 |
>
> — [docs.rs/crate/yadf/1.3.0/source/README.md](https://docs.rs/crate/yadf/1.3.0/source/README.md)

> | [`jdupes`][1]                   |  1.14.0 | 303.907 ± 11.578 | 277.618 | 314.226 |
>
> — [docs.rs/crate/yadf/1.3.0/source/README.md](https://docs.rs/crate/yadf/1.3.0/source/README.md)

> | [`fclones`][0]                  |  0.29.3 | 7.435 ± 1.609 | 4.622 | 9.317 |
>
> — [docs.rs/crate/yadf/1.3.0/source/README.md](https://docs.rs/crate/yadf/1.3.0/source/README.md)

> | [`jdupes`][1]                   |  1.14.0 | 16.787 ± 0.208 | 16.484 | 17.178 |
>
> — [docs.rs/crate/yadf/1.3.0/source/README.md](https://docs.rs/crate/yadf/1.3.0/source/README.md)

> CPU: Intel i9-8950HK (12) @ 4.800GHz
>
> — [docs.rs/crate/yadf/1.3.0/source/README.md](https://docs.rs/crate/yadf/1.3.0/source/README.md)

> I recommend `fclones` as it has more hardware heuristics.
>
> — [docs.rs/crate/yadf/1.3.0/source/README.md](https://docs.rs/crate/yadf/1.3.0/source/README.md)

</details>

# Cram (multi-format archiver with a deduplicating .cram format)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Archiver with a deduplicating native format: 6-11x faster than 7-Zip's default to create, smaller only when the data repeats.

| | |
|---|---|
| **Beats** | 7-Zip 26.01 at its default -mx=5 with all 24 threads (also RAR 7.12, xz, zstd, pigz, Info-ZIP) |
| **Claimed result** | Cram corpus (2.8 GB, 42,151 files, 15% duplicate), default vs default: cram 6.95 s and 1,989,536,373 bytes vs 7-Zip -mx=5 68.25 s and 2,297,095,363 bytes, 9.8× faster and 13.4% smaller; 7.7× faster than RAR -m3. Kernel tree: cram 7.64 s vs 7-Zip 50.06 s (6.6× faster) but 493,816,077 vs 452,190,211 bytes; zstd -3 1.90 s. Across Silesia, enwik9 and the kernel tree: 6.0–11.4× faster than 7-Zip's default and 9.2–19.2% larger. cram default on the kernel tree is 9.2% larger than 7-Zip default (derived from page data) |
| **Workload** | Creating an archive from four corpora (Silesia, enwik9, a 1.92 GB Linux kernel tree with symlinks removed, and the 2.8 GB Cram corpus of 42,151 files with 15% duplicate content), source read into page cache first, tool order rotated, every archive extracted and diffed |
| **Metric** | create wall time (median of 2 or 3 runs) and archive size in bytes |
| **Hardware** | AMD Ryzen 9 5900X, 24 threads, 23 GiB RAM, dedicated ext4 volume |
| **OS** | Ubuntu 24.04.4, kernel 6.8 |
| **Toolchain** | cram 1.1.0 commit a84d77d with features download,zstd-c,phash,mimalloc; 7-Zip 26.01, RAR 7.12, xz 5.4.5, zstd 1.5.5, each given 24 threads explicitly |
| **Measured** | 2026-08-16 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Windows, Linux and macOS (prebuilt releases) |
| **Install** | Release binaries, or cargo install cram-cli (a default-feature build without zstd-c, which the benchmark page says will not reproduce its tables) |
| **Links** | [repository](https://github.com/lukr54/cram) · [documentation](https://github.com/lukr54/cram#readme) · [benchmark](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/BENCHMARKS.md) |

## Verdict

The speed half of the headline holds on every corpus: cram's default creates archives 6.0-11.4x faster than 7-Zip's default. The size half does not generalise. The 9.8x faster and 13.4% smaller result is on the author's own corpus, built to be 15% duplicate content that .cram stores once; on Silesia, enwik9 and the Linux kernel tree cram's default writes 9.2-19.2% larger archives than 7-Zip's, so there it is a faster, lower-ratio setting rather than a better one. zstd -3's default is faster still (1.90 s against cram's 7.64 s on the kernel tree) with larger output. The benchmark document says all of this itself.

**Why tier A:** First-party, but the harness and every command are in the repository, the machine, OS, tool versions, cram commit and build features are stated, every archive was extracted and diffed, both default and maximum settings are reported for every tool, and losses are tabulated.

## Use it when

- You archive large trees with duplicated files (photo libraries, build outputs, copies of the same assets) where deduplication pays
- You want 7-Zip-class ratios at much lower create time and can accept a somewhat larger archive on non-repeating data
- You extract .zip files on a many-core machine

## Skip it when

- Smallest archive on text or source code matters: 7-Zip -mx=9 is smaller, and on the kernel tree it beats cram --small on both size and time
- Raw speed matters more than ratio: zstd -3 creates faster
- The recipient needs a standard format; .cram needs cram to open
- Memory is tight: cram's decode is heavier than tar-pipe tools by one to two orders of magnitude

## How it is fast

Its default mode compresses with zstd rather than LZMA, spreads packs across every core, and stores repeated content once in the .cram format. On .zip and .tar.gz it also extracts entries on several cores where 7-Zip and Info-ZIP use one.

## What it costs

- Speed comes partly from a lighter codec than 7-Zip's LZMA, so ratio is lower on non-repeating data
- Higher memory than streaming tar tools on decode

## Problems with the evidence

- One machine, one afternoon, Linux only, as the document says; the Windows build was not measured
- The 13.4% size win is on a corpus the author built to be 15% duplicate
- cargo install cram-cli builds without zstd-c and will not reproduce the tables
- Small inputs compress single-threaded inside a pack: 15.89 s against 7-Zip -mx=9's 4.55 s on a 20 MB input (measured in August)

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> Measured 16 August 2026 against 7-Zip 26.01, RAR 7.12, xz 5.4.5, zstd 1.5.5, pigz 2.8 and lbzip2 2.5 on one Linux machine, in one afternoon, on one binary: **cram 1.1.0, commit `a84d77d`**, features `download,zstd-c,phash,mimalloc`.
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/BENCHMARKS.md)

> | CPU | AMD Ryzen 9 5900X, 24 threads | | RAM | 23 GiB | | OS | Ubuntu 24.04.4, kernel 6.8 |
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/BENCHMARKS.md)

> | **cram** | `--auto` | **6.95 s** | 0.1% | 1,989,536,373 | 0.7104 | 2590 MB | | 7-Zip | `-mx=5` | 68.25 s | 0.5% | 2,297,095,363 | 0.8202 | 7084 MB |
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/BENCHMARKS.md)

> **9.8× faster than 7-Zip and 13.4% smaller.** Against RAR's own default, **7.7× faster and 16.3% smaller**.
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/BENCHMARKS.md)

> 15.0% of this corpus is duplicate content
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/BENCHMARKS.md)

> **On data that does not repeat, cram is faster and larger.** On Silesia, enwik9 and the kernel tree, cram's default is 6.0–11.4× faster than 7-Zip's default and writes a 9.2–19.2% larger archive.
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/BENCHMARKS.md)

> | 7-Zip | `-mx=5` (default) | 50.06 s | 0.2% | 452,190,211 | 0.2354 | 5963 MB |
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/BENCHMARKS.md)

> | **cram** | `--auto` (default) | **7.64 s** | 0.7% | 493,816,077 | 0.2571 | 2092 MB | | zstd | `-3` (default) | 1.90 s | 2.1% | 540,088,970 | 0.2812 | 272 MB |
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/BENCHMARKS.md)

> Default against default, cram is **6.6× faster than 7-Zip**
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/BENCHMARKS.md)

> On a 20 MB   input, cram at maximum took 15.89 s against 7-Zip `-mx=9`'s 4.55 s.
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/BENCHMARKS.md)

> `cargo install cram-cli` produces that default-feature build and will not reproduce these tables.
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/BENCHMARKS.md)

> Creating an archive from 2.8 GB and 42,151 files, on a 24-thread Ryzen 9 5900X, median of two runs.
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/README.md)

> This corpus is 15% duplicate content by construction
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/README.md)

> **9.8× faster than 7-Zip's default, writing 13.4% less.**
>
> — [github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d64…](https://github.com/lukr54/cram/blob/6159c6ee6a6c73a2f8993bd228afa41209c1d642/README.md)

</details>

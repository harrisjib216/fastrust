# memmap2 (memory-mapped file reading)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Memory-mapped files for Rust; in ripgrep's 2016 tests about 25-39% faster than buffered reads on one big file, 2.5-4.8x slower across thousands of small files.

| | |
|---|---|
| **Beats** | Reading the file with read(2) into a reused, fixed-size buffer (the std::fs::File plus BufReader pattern), as measured in ripgrep 0.1.17's no-mmap mode in 2016 against the memmap 0.2 crate that memmap2 was forked from |
| **Claimed result** | One large file (OpenSubtitles2016 sample, Sherlock Holmes literal): rg with memory maps 0.268 s vs rg (no mmap) 0.336 s in English and 0.325 s vs 0.452 s in Russian, 'about 25%' faster. Many small files (Linux kernel checkout, PM_RESUME): rg (ignore) 0.334 s vs rg (ignore) (mmap) 1.611 s on EC2, and 0.156 s vs 0.397 s on an i7-6900K desktop. Memory maps 1.25x and 1.39x faster on the single file and 4.8x and 2.5x slower on the kernel tree (derived from page data). |
| **Workload** | ripgrep searching (1) a single 1 GB English or larger Russian OpenSubtitles2016 file for a literal, and (2) a built Linux kernel checkout with .gitignore respected, once with an intermediate read buffer and once with a memory map per file; every other part of the search held fixed. |
| **Metric** | time |
| **Hardware** | EC2 c3.2xlarge (Xeon E5-2680 2.8 GHz, 16 GB, SSD); kernel-tree test repeated on an Intel i7-6900K 3.2 GHz, 64 GB, SSD |
| **OS** | Ubuntu 16.04 (EC2) |
| **Measured** | 2016-09-23 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Unix (mmap) and Windows (file mappings); MSRV 1.65 |
| **Install** | cargo add memmap2 |
| **Links** | [repository](https://github.com/RazrFalcon/memmap2-rs) · [documentation](https://docs.rs/memmap2) · [benchmark](https://burntsushi.net/ripgrep/) |

## Verdict

Memory maps were faster only for one large file: about 25% on a 1 GB English sample and 1.39x on the larger Russian one. Searching the Linux kernel's thousands of small files, mapping each file was 4.8x slower on EC2 and 2.5x slower on a desktop than reading into a buffer. The numbers are from 2016 and measure the memmap crate memmap2 was forked from, and memmap2 itself makes no speed claim.

**Why tier B:** Independent of memmap2's authors: ripgrep's author measured both strategies in one tool with a public benchmark script (benchsuite), with the EC2 instance, CPU, OS and a second desktop machine stated. No rustc version is stated, and the crate measured is memmap 0.2, not memmap2.

## Use it when

- Scanning or randomly accessing one or a few large files, the case where ripgrep still turns memory maps on (10 or fewer explicit file paths)
- Many lookups into a large, read-mostly file (indexes, lookup tables) that would otherwise need seek and read calls

## Skip it when

- Reading many small files, where ripgrep measured memory maps at 2.5x to 4.8x slower than a reused read buffer
- macOS: ripgrep disables memory maps there entirely
- Files that other processes may truncate or modify while mapped
- Streams, pipes and virtual files, which cannot be mapped

## How it is fast

Mapping a file makes the page cache directly addressable, so a scan of a large file skips the read(2) call per buffer and the copy from kernel pages into a user buffer. The cost moves to setting up and tearing down the mapping and to page faults, which the kernel's bookkeeping makes expensive when many small files are mapped and unmapped in quick succession.

## What it costs

- Creating a map is unsafe: if the file is truncated or changed underneath it, reads can SIGBUS or see changing data.
- I/O errors arrive as signals on page faults instead of as Result values.
- Address space and page-table cost per mapping.

## Problems with the evidence

- The numbers are from September 2016, ripgrep 0.1.17 with the memmap 0.2 crate; memmap2 is a later fork of memmap, and the kernel and hardware have changed since. The mapping is done by the OS, so the crate matters less than the technique, but no memmap2-specific measurement was found.
- The baseline is ripgrep's own incremental buffered reader, not std::fs::read of the whole file.
- The author notes that EC2 runs inside a VM, which may penalize memory maps; the desktop rerun narrowed the kernel-tree gap from 4.8x to 2.5x.
- No rustc version or build flags are stated in the post.

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-05</summary>

> Tools that search many files at once are generally slower if they use memory maps, not faster.
>
> — [burntsushi.net/ripgrep/](https://burntsushi.net/ripgrep/)

> rg (ignore)          0.334 +/- 0.053 (lines: 16) rg (ignore) (mmap)   1.611 +/- 0.009 (lines: 16)
>
> — [burntsushi.net/ripgrep/](https://burntsushi.net/ripgrep/)

> rg (ignore)          0.156 +/- 0.006 (lines: 16) rg (ignore) (mmap)   0.397 +/- 0.013 (lines: 16)
>
> — [burntsushi.net/ripgrep/](https://burntsushi.net/ripgrep/)

> rg             0.268 +/- 0.000 (lines: 629)*+ rg (no mmap)   0.336 +/- 0.001 (lines: 629)
>
> — [burntsushi.net/ripgrep/](https://burntsushi.net/ripgrep/)

> rg             0.325 +/- 0.001 (lines: 583)*+ rg (no mmap)   0.452 +/- 0.002 (lines: 583)
>
> — [burntsushi.net/ripgrep/](https://burntsushi.net/ripgrep/)

> beats out rg (no mmap) by about 25%.
>
> — [burntsushi.net/ripgrep/](https://burntsushi.net/ripgrep/)

> rapidly open, scan and close memory maps for thousands of small files.
>
> — [burntsushi.net/ripgrep/](https://burntsushi.net/ripgrep/)

> It ran Ubuntu 16.04, had a Xeon E5-2680
>
> — [burntsushi.net/ripgrep/](https://burntsushi.net/ripgrep/)

> OpenSubtitles2016 dataset.
>
> — [burntsushi.net/ripgrep/](https://burntsushi.net/ripgrep/)

> The English sample is around 1GB
>
> — [burntsushi.net/ripgrep/](https://burntsushi.net/ripgrep/)

> Intel i7-6900K 3.2 GHz, 16 CPUs, 64 GB memory
>
> — [burntsushi.net/ripgrep/](https://burntsushi.net/ripgrep/)

> memmap = "0.2"
>
> — [github.com/BurntSushi/ripgrep/blob/b33e9cba69df670449e79587a0411201…](https://github.com/BurntSushi/ripgrep/blob/b33e9cba69df670449e79587a0411201962ecc1b/Cargo.toml)

> This is a **fork** of the [memmap](https://github.com/danburkert/memmap-rs) crate.
>
> — [github.com/RazrFalcon/memmap2-rs/blob/9f87fbc7655d75345411dc662fedc…](https://github.com/RazrFalcon/memmap2-rs/blob/9f87fbc7655d75345411dc662fedc1ff0ae088cc/README.md)

> memmap = { package = "memmap2", version = "0.9.0" }
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/crates/searcher/Cargo.toml)

> if paths.paths.len() <= 10                         && paths.paths.iter().all(|p| p.is_file())                     {                         // If we're only searching a few paths and all of them                         // are files, then memory maps are probably faster.
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/crates/core/flags/hiargs.rs)

> // I guess memory maps on macOS aren't great.
>
> — [github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7…](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/crates/searcher/src/searcher/mmap.rs)

</details>

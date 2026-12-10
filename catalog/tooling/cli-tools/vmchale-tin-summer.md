# tin-summer (sn, a du replacement)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🔴 abandoned

> A du replacement whose parallel mode beat du -hacd2 by up to about 1.7x on large directories in its own table, while its default mode was slower on all four.

| | |
|---|---|
| **Beats** | GNU du (du -hacd2) |
| **Claimed result** | 600MB: sn p 60.74 ms, sn d 99.92 ms, du 88.28 ms; 4GB: 185.2, 271.9, 195.5 ms; 700MB: 91.05, 176.3, 153.8 ms; 7MB: 19.48, 12.72, 10.13 ms |
| **Workload** | Summarizing four directories of 7 MB to 4 GB to depth 2 with `sn p` (parallel), `sn d` and `du -hacd2`. |
| **Metric** | time |
| **Last commit** | 2021-02-24 |
| **Platforms** | Linux, macOS, Windows binaries |
| **Install** | cargo install tin-summer |
| **Links** | [repository](https://github.com/vmchale/tin-summer) · [benchmark](https://github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894039f4ecb/README.md) |

## Verdict

In its own table only the parallel `sn p` mode beats du, on three of four directories, by 1.06x to 1.69x (derived from page data); the default `sn d` is slower than du on all four, and on a 7 MB directory `sn p` takes 19.48 ms against du's 10.13 ms. It also measures file sizes rather than disk usage, so it does less work than du, and it has been unmaintained since 2021.

**Why tier B:** First-party table with no hardware, filesystem or cache state; independently, the diskus README (a competitor) timed `sn p` against du with hyperfine on a described 15 GB folder, cold and warm, and found it slightly slower than du in both.

## Use it when

- Finding build artifacts and large directories with colored, sorted output
- Large directory trees on fast storage, using the parallel `sn p` mode

## Skip it when

- You need disk usage (allocated blocks) rather than apparent sizes
- Small directories, where du was faster in the author's own table
- You want a maintained tool: dust, dua or ncdu-style tools are active

## How it is fast

`sn p` walks subdirectories on several threads and sums apparent file sizes (no block accounting); exclusions are compiled regexes, which the README says makes --exclude much faster than du's pattern matching.

## What it costs

- Parallel mode trades CPU for wall time
- Apparent sizes can differ a lot from disk usage for sparse or compressed files

## Problems with the evidence

- No hardware, filesystem, cache state or directory contents are given
- `sn` reports file sizes, du reports disk usage, so the two do different work
- Only `sn p`, which may use more threads than du, wins; `sn d` loses on every row
- Unmaintained since February 2021
- Independently, sharkdp's diskus README (a competing disk-usage tool) timed tin-summer with hyperfine on a 15 GB folder of 400k files in September 2019, with sn's thread count tuned by a parameter scan: `sn p -d0 -j8` took 18.094 s against 17.776 s for `du -sh` with a cold cache and 1122.2 ms against 1098.3 ms warm, so it was slightly slower than du in both, while diskus was about 10x and 2.2x faster than du.

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-10</summary>

> `sn` is also a replacement for `du`. It has nicer output, saner commands and defaults, and it even runs faster on big directories thanks to multithreading.
>
> — [github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894…](https://github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894039f4ecb/README.md)

> | 600MB | sn | `sn p` | 60.74 ms | | 600MB | sn | `sn d` | 99.92 ms | | 600MB | du | `du -hacd2` | 88.28 ms | | 4GB | sn | `sn p`| 185.2 ms | | 4GB | sn | `sn d` | 271.9 ms | | 4GB | du | `du -hacd2` | 195.5 ms | | 700MB | sn | `sn p` | 91.05 ms | | 700MB | sn | `sn d` | 176.3 ms | | 700MB | du | `du -hacd2` | 153.8 ms | | 7MB | sn | `sn p` | 19.48 ms | | 7MB | sn | `sn d` | 12.72 ms | | 7MB | du …
>
> — [github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894…](https://github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894039f4ecb/README.md)

> These commands are all essentially equivalent in function, except that `sn p` may use more threads than `sn a` or `du`. Results were obtained using Gabriel Gonzalez's [bench](https://github.com/Gabriel439/bench)
>
> — [github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894…](https://github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894039f4ecb/README.md)

> * Reads disk usage, not just file sizes   * Optionally dereferences symlinks   * Slightly faster on small directories
>
> — [github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894…](https://github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894039f4ecb/README.md)

> * Uses [regex](https://github.com/rust-lang/regex) for exclusions, making it     dramatically faster than `du` when used with the `--exclude` flag.
>
> — [github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894…](https://github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894039f4ecb/README.md)

> * Reads file sizes, not disk usage
>
> — [github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894…](https://github.com/vmchale/tin-summer/blob/4ad8a7e197af9baddb87f69c5cc1b894039f4ecb/README.md)

> a moderately large folder (15GB, 100k directories, 400k files)
>
> — [github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca6…](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md)

> The optimal number of threads for `sn` (`-j` option) was determined via `hyperfine --parameter-scan`.
>
> — [github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca6…](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md)

> | `du -sh` | 17.776 ± 0.549 | 17.139 | 18.413 | 10.18 |
>
> — [github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca6…](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md)

> | `sn p -d0 -j8` | 18.094 ± 0.566 | 17.482 | 18.579 | 10.36 |
>
> — [github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca6…](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md)

> | `du -sh` | 1098.3 ± 10.0 | 1087.8 | 1122.4 | 2.20 |
>
> — [github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca6…](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md)

> | `sn p -d0 -j8` | 1122.2 ± 18.2 | 1107.3 | 1170.1 | 2.24 |
>
> — [github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca6…](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md)

</details>

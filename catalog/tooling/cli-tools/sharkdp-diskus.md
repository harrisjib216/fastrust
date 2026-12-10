# diskus (parallel du -sh)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> Parallel directory-size tool; 10x faster than du -sh on a cold cache and 2.2x on a warm one in its README's 2019 hyperfine runs.

| | |
|---|---|
| **Beats** | GNU du -sh (tin-summer and an early dust alongside) |
| **Claimed result** | 15GB folder with 100k directories and 400k files, hyperfine mean: cold disk cache diskus 1.746 s vs du -sh 17.776 s (Relative 10.18), sn 18.094 s, dust 21.357 s; warm disk cache diskus 500.3 ms vs du -sh 1098.3 ms (Relative 2.20), sn 1122.2 ms, dust 3532.1 ms. The README text says about ten times faster cold and more than three times faster warm. |
| **Workload** | Total size of one directory tree (15 GB, 100k directories, 400k files), with caches dropped before each run for the cold case and 5 warmup runs for the warm case |
| **Metric** | time |
| **Hardware** | 8-core laptop (model not stated) |
| **OS** | Linux (distribution not stated) |
| **Measured** | 2019-09 |
| **Last commit** | 2026-02-14 |
| **Platforms** | Linux, macOS, Windows, Haiku and other Unix-likes; packaged by Debian, Arch, Homebrew, MacPorts and Nix |
| **Install** | cargo install diskus (or your package manager) |
| **Links** | [repository](https://github.com/sharkdp/diskus) · [benchmark](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md) |

## Verdict

The cold-cache claim holds in the README's hyperfine table (1.746 s vs 17.776 s, 10.18x), but its own warm-cache table shows 2.20x (500.3 ms vs 1098.3 ms), not the 'more than three times' in the text above it, which predates the 2019 re-run. Both runs are from 2019 on an unnamed 8-core laptop.

**Why tier B:** diskus's own hyperfine runs are first-party on an unnamed laptop and a private folder; an independent July 2025 warm-cache comparison against du -sh by the author of the competing dumac states the machine (Apple M1 Pro) and how the test tree was generated, though not the diskus version, and has no cold-cache run.

## Use it when

- Getting the total size of a large tree on SSD or network storage with a cold cache, where parallel stat calls pay off most

## Skip it when

- You need per-directory breakdowns or du's options; diskus prints one total
- Spinning disks, where parallel random metadata reads may not help (not measured)

## How it is fast

It walks the tree on a rayon pool of three times as many threads as cores (the core count capped at 64), so on a cold cache many metadata reads are in flight at once for the I/O scheduler to order, instead of du's one-at-a-time traversal; it only sums sizes and prints a total.

## What it costs

- Single total only; no tree, sorting or exclusions like du or dust
- Uses all cores, which can contend with other I/O-heavy work

## Problems with the evidence

- The text's 'more than three times faster with a warm disk cache' was written in 2018; the 2019 table below it shows 2.20x
- Benchmarks from 2019 on one unnamed laptop; dust has been rewritten since and is no longer comparable to the 2019 version
- v0.9 (2025-12) changed how directories are counted to match du; not re-benchmarked
- An independent hyperfine run by Andrew Healey, author of the competing macOS-only dumac (July 2025, Apple M1 Pro, warm disk cache, a generated tree of 4,095 directories and 409,500 small files, diskus version not stated), timed diskus at 1.342 s against 3.330 s for du -sh, about 2.5x (derived from page data): in line with the README's 2.20x warm-cache table rather than its 'more than three times'; no cold-cache run was published.

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-10</summary>

> On my 8-core laptop, it is about ten times faster than `du` with a cold disk cache and more than three times faster with a warm disk cache.
>
> — [github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca6…](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md)

> a moderately large folder (15GB, 100k directories, 400k files).
>
> — [github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca6…](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md)

> | `diskus` | 1.746 ± 0.017 | 1.728 | 1.770 | 1.00 | | `du -sh` | 17.776 ± 0.549 | 17.139 | 18.413 | 10.18 | | `sn p -d0 -j8` | 18.094 ± 0.566 | 17.482 | 18.579 | 10.36 | | `dust -d0` | 21.357 ± 0.328 | 20.974 | 21.759 | 12.23 |
>
> — [github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca6…](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md)

> | `diskus` | 500.3 ± 17.3 | 472.9 | 530.6 | 1.00 | | `du -sh` | 1098.3 ± 10.0 | 1087.8 | 1122.4 | 2.20 | | `sn p -d0 -j8` | 1122.2 ± 18.2 | 1107.3 | 1170.1 | 2.24 | | `dust -d0` | 3532.1 ± 26.4 | 3490.0 | 3563.1 | 7.06 |
>
> — [github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca6…](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md)

> hyperfine --prepare 'sync; echo 3 | sudo tee /proc/sys/vm/drop_caches' \     'diskus' 'du -sh' 'sn p -d0 -j8' 'dust -d0'
>
> — [github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca6…](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md)

> hyperfine --warmup 5 'diskus' 'du -sh' 'sn p -d0 -j8' 'dust -d0'
>
> — [github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca6…](https://github.com/sharkdp/diskus/blob/90196e950017d25b2940e8e0fda51a321ca66e1a/README.md)

> Maybe the Fastest Disk Usage Program on macOS Jul 2025
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> On a large benchmark, dumac is 6.4x faster than du and 2.58x faster than diskus with a warm disk cache.
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> My benchmark is a directory with 12 levels, 100 small files per level, with a branching factor of two — 4095 directories, 409500 files.
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> Benchmark 1: du -sh temp/deep Time (mean ± σ): 3.330 s ± 0.220 s
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> Benchmark 2: diskus temp/deep Time (mean ± σ): 1.342 s ± 0.068 s
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

> On my Apple M1 Pro, the CPU is not saturated
>
> — [healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos](https://healeycodes.com/maybe-the-fastest-disk-usage-program-on-macos)

</details>

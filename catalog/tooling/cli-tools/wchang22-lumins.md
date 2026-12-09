# LuminS (lms)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Parallel local file sync, copy and delete tool whose README shows 4x over rsync -r --delete and 2.4-4.2x over cp -r.

| | |
|---|---|
| **Beats** | rsync -r --delete, cp -r and rm -rf for local directories |
| **Claimed result** | 7262-file, 88 MB tree: lms sync 179.1 ms vs rsync -r --delete 717.8 ms; lms cp 117.3 ms vs cp -r 283.4 ms; lms rm 147.6 ms vs rm -rf 180.7 ms. 252-file, 105 MB tree: sync 101.2 ms vs 442.2 ms; cp 33.8 ms vs 143.5 ms; rm 10.0 ms vs 27.4 ms. Sync 4.0-4.4x, cp 2.4-4.2x and rm 1.2-2.7x faster (derived from page data) |
| **Workload** | hyperfine of syncing, copying and deleting two local directories (88 MB in 7262 files, 105 MB in 252 files) |
| **Metric** | time (mean wall clock) |
| **Hardware** | Intel Core i7-8550U |
| **Measured** | 2019-02 |
| **Last commit** | 2022-06-14 |
| **Platforms** | Linux and other Unix-like systems |
| **Install** | cargo install lms |
| **Links** | [repository](https://github.com/wchang22/LuminS) · [documentation](https://docs.rs/crate/lms) · [benchmark](https://github.com/wchang22/LuminS/blob/9efedd6f20c74aa75261e51ac1c95ee883f7e65b/README.md) |

## Verdict

The README reports lms sync at 179.1 ms against 717.8 ms for rsync -r --delete on 7262 files (4.0x, derived from page data), lms cp at 117.3 ms against 283.4 ms for cp -r, and lms rm at 147.6 ms against 180.7 ms for rm -rf. The rsync command has no -t or -a, so on repeated hyperfine runs rsync's size-and-mtime quick check fails and it rewrites every file, while lms hashes both trees and copies nothing that matches; the README doesn't say how the target was reset between runs. The parallel cp and rm gains are plausible on an SSD, but the project is unmaintained.

**Why tier C:** First-party hyperfine means with the CPU stated; the commands' reset steps, storage device and OS aren't given.

## Use it when

- You copy or delete large local trees with many small files on an SSD and want parallel I/O

## Skip it when

- You need rsync's delta transfer, remote sync, permissions or time preservation
- The trees are on a spinning disk, where parallel I/O can be slower

## How it is fast

It walks source and destination with rayon, compares files by hashing their contents (seahash, or BLAKE2 with --secure), and copies and deletes files in parallel across cores, where rsync, cp and rm handle one file at a time.

## What it costs

- Reads every file in full to hash it on sync, where rsync -a only checks size and mtime
- Local directories only

## Problems with the evidence

- rsync was run as -r without -t/-a, so repeated runs rewrite all files while lms compares hashes and copies nothing
- How hyperfine reset the target (or recreated the directory for rm) between runs isn't stated
- Storage device and OS not stated; the README warns the results depend heavily on CPU and I/O

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Using [hyperfine](https://github.com/sharkdp/hyperfine) on an Intel i7-8550U with the following 2 test folders,
>
> — [github.com/wchang22/LuminS/blob/9efedd6f20c74aa75261e51ac1c95ee883f…](https://github.com/wchang22/LuminS/blob/9efedd6f20c74aa75261e51ac1c95ee883f7e65b/README.md)

> | 1         | 88MB           | 7262            | | 2         | 105MB          | 252             |
>
> — [github.com/wchang22/LuminS/blob/9efedd6f20c74aa75261e51ac1c95ee883f…](https://github.com/wchang22/LuminS/blob/9efedd6f20c74aa75261e51ac1c95ee883f7e65b/README.md)

> | **lms sync**           | 1               | **179.1 ms** ± 5.1 ms         | | rsync -r --delete      | 1               | 717.8 ms ± 41.1 ms            | | **lms cp**             | 1               | **117.3 ms** ± 3.6 ms         | | cp -r                  | 1               | 283.4 ms ± 13.2 ms            | | **lms rm**             | 1               | **147.6 ms** ± 8.6 ms         | | rm -rf       …
>
> — [github.com/wchang22/LuminS/blob/9efedd6f20c74aa75261e51ac1c95ee883f…](https://github.com/wchang22/LuminS/blob/9efedd6f20c74aa75261e51ac1c95ee883f7e65b/README.md)

> | **lms sync**           | 2               | **101.2 ms** ± 24.8 ms        | | rsync -r --delete      | 2               | 442.2 ms ± 19.6 ms            | | **lms cp**             | 2               | **33.8 ms** ± 2.8 ms          | | cp -r                  | 2               | 143.5 ms ± 18.8 ms            | | **lms rm**             | 2               | **10.0 ms** ± 2.8 ms          | | rm -rf       …
>
> — [github.com/wchang22/LuminS/blob/9efedd6f20c74aa75261e51ac1c95ee883f…](https://github.com/wchang22/LuminS/blob/9efedd6f20c74aa75261e51ac1c95ee883f7e65b/README.md)

> Of course, these benchmarks can be highly dependent on CPU and IO devices.
>
> — [github.com/wchang22/LuminS/blob/9efedd6f20c74aa75261e51ac1c95ee883f…](https://github.com/wchang22/LuminS/blob/9efedd6f20c74aa75261e51ac1c95ee883f7e65b/README.md)

</details>

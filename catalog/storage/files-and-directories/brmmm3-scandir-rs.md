# scandir-rs (parallel directory walk for Rust and Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Parallel directory walker for Rust and Python; 1.5-1.7x faster than walkdir on Linux, 7-42x when every entry's metadata is read.

| | |
|---|---|
| **Beats** | The walkdir and scan_dir crates (single-threaded); Python's os.walk and os.scandir for the Python module |
| **Claimed result** | Linux, Ryzen 5 2400G, linux-5.9 tree: Walk.collect 0.056 s vs walkdir 0.082 s (~1.5 times faster), with extended metadata 0.055 s vs 0.462 s (~8.4 times); /usr: 0.405 s vs 0.671 s (~1.7 times), extended 0.404 s vs 2.829 s (~7.0 times). Windows 10, i7-11850H, linux-5.9: 0.100 s vs 0.456 s (~4.6 times), extended 0.103 s vs 4.343 s (~42.2 times). Python on Linux: Walk.iter 0.044 s vs os.walk 0.149 s (~3.3 times). |
| **Workload** | Walking the linux-5.9 source tree (4,711 directories, 69,973 files) and /usr (45,060 directories, 388,518 files) on NVMe, with and without reading extended metadata for every entry |
| **Metric** | wall time (s) |
| **Hardware** | AMD Ryzen 5 2400G (4 cores, 8 threads) with Samsung 960 EVO NVMe (EXT4); Windows laptop with Core i7-11850H (8 cores, 16 threads) and Samsung NVMe (NTFS) |
| **OS** | Linux and Windows 10 |
| **Toolchain** | Python 3.12.3 for the Python rows; rustc not stated |
| **Last commit** | 2026-11-30 |
| **Platforms** | Linux, macOS, Windows; Rust crate, Python module, C/C++/Go/Java/C# bindings |
| **Install** | cargo add scandir (Python: pip install scandir-rs) |
| **Links** | [repository](https://github.com/brmmm3/scandir-rs) · [documentation](https://docs.rs/scandir) · [benchmark](https://github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff115843e1ecc/scandir/doc/benchmarks.md) |

## Verdict

A plain walk on Linux is only 1.5-1.7x faster than walkdir; the big multiples appear when walkdir also stats every entry (7-8x) and on Windows (4.6x and 42x). The gain comes from parallel traversal on jwalk-meta and rayon against single-threaded crates. The C:\Windows table contradicts its own text (walkdir 15.512 s against 0.046 s, captioned ~5.0x), so that section is unreliable.

**Why tier C:** First-party, with benchmark code in the repository and machines named, but no toolchain, no date, no repeat counts, and one garbled table.

## Use it when

- You walk large trees and need metadata (size, hardlinks, file type) for each entry
- Python code using os.walk is the bottleneck

## Skip it when

- A plain listing on Linux, where walkdir is within 1.5-1.7x and has no thread pool
- You already use jwalk, which provides the same parallel walk

## How it is fast

Directory reads are spread over a rayon thread pool through jwalk-meta, and file metadata is collected on the worker threads during the walk; results stream to the caller over a channel, and the Python module releases the GIL while collecting.

## What it costs

- Uses a thread pool and a background thread per scan
- Ordering of results depends on the parallel walk unless sorting is requested

## Problems with the evidence

- Parallel walker compared against single-threaded walkdir and scan_dir
- The C:\Windows walk table's numbers contradict its captions
- Undated runs on a 2018 desktop CPU; no repeat counts
- jwalk, which it builds on, is the more direct comparison and isn't shown

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> objects containing file type and stat information. Directory iteration is **many** times faster than `os.walk()`, `os.scandir()`, `walkdir`, or `scan_dir` (see **benchmarks** for [Rust benchmarks](https://github.com/brmmm3/scandir-rs/blob/master/scandir/doc/benchmarks.md) and [Python benchmarks](https://github.com/brmmm3/scandir-rs/blob/master/pyscandir/doc/benchmarks.md)).
>
> — [github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff1158…](https://github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff115843e1ecc/README.md)

> The higher performance is achieved through parallelizing the file system access for reducing the  access delay because of the overhead each file access has.
>
> — [github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff1158…](https://github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff115843e1ecc/README.md)

> ## Linux with Tower Ryzen 5 2400G @ 3.6GHz (4/8 cores) and Samsung SSD 960 EVO 250GB (NVME, EXT4)
>
> — [github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff1158…](https://github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff115843e1ecc/scandir/doc/benchmarks.md)

> ### Directory linux-5.9 with  - 4711 directories - 69973 files
>
> — [github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff1158…](https://github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff115843e1ecc/scandir/doc/benchmarks.md)

> #### Walk linux-5.9  |   Time [s]    | Method                            | |---------------|-----------------------------------| |   0.082       | walkdir.WalkDir                   | |   0.056       | Walk.collect                      | |   0.462       | walkdir.WalkDir(Ext)              | |   0.055       | Walk.collect(Ext)                 |  Walk.collect **~1.5 times faster** than walkdir.WalkDi…
>
> — [github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff1158…](https://github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff115843e1ecc/scandir/doc/benchmarks.md)

> ### Directory /usr with  - 45060 directories - 388518 files
>
> — [github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff1158…](https://github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff115843e1ecc/scandir/doc/benchmarks.md)

> #### Walk /usr  |   Time [s] | Method                               | |------------|--------------------------------------| |   0.671    | walkdir.WalkDir                      | |   0.405    | Walk.collect                         | |   2.829    | walkdir.WalkDir(Ext)                 | |   0.404    | Walk.collect(Ext)                    |  Walk.collect **~1.7 times faster** than walkdir.WalkDir.   …
>
> — [github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff1158…](https://github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff115843e1ecc/scandir/doc/benchmarks.md)

> ## Windows 10, Laptop Core i7-11850H @ 2.5GHz (8/16 cores), Samsung MZVLB1T0HBLR-000H1 (NVME, NTFS)
>
> — [github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff1158…](https://github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff115843e1ecc/scandir/doc/benchmarks.md)

> #### Walk linux-5.9  |   Time [s]    | Method                            | |---------------|-----------------------------------| |   0.456       | walkdir.WalkDir                   | |   0.100       | Walk.collect                      | |   4.343       | walkdir.WalkDir(Ext)              | |   0.103       | Walk.collect(Ext)                 |  Walk.collect **~4.6 times faster** than walkdir.WalkDi…
>
> — [github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff1158…](https://github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff115843e1ecc/scandir/doc/benchmarks.md)

> #### Walk C:\Windows  |   Time [s]    | Method                            | |---------------|-----------------------------------| |  15.512       | walkdir.WalkDir                   | |   0.046       | Walk.collect                      | |   0.090       | walkdir.WalkDir(Ext)              | |   0.961       | Walk.collect(Ext)                 |  Walk.collect **~5.0 times faster** than walkdir.WalkD…
>
> — [github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff1158…](https://github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff115843e1ecc/scandir/doc/benchmarks.md)

> #### Walk  |   Time [s] | Method                         | |------------|--------------------------------| |   0.149    | os.walk (Python 3.12.3)        | |   0.044    | Walk.iter                      | |   0.066    | Walk.collect                   | |   0.531    | os.walk(Ext) (Python 3.12.3)   | |   0.047    | Walk(Ext).iter                 | |   0.065    | Walk(Ext).collect              |  Walk…
>
> — [github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff1158…](https://github.com/brmmm3/scandir-rs/blob/b935dbb202f10c77cfbd360c82aff115843e1ecc/pyscandir/doc/benchmarks.md)

</details>

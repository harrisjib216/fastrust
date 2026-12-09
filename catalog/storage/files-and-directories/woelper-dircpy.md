# dircpy (run_par parallel directory copy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Recursive directory copy for Rust with filters; its run_par mode beat cp -r 2.2x-3.9x on an NVMe SSD, while the default sequential run is no faster than cp -r.

| | |
|---|---|
| **Beats** | cp -r (coreutils on Linux) and dircpy's own sequential run(), which walks with walkdir and copies with std::fs |
| **Claimed result** | cargo bench, Ryzen 7 4800H with an NVMe SSD, copying to a new destination: 10000 files of 2 KiB, run 348 ms, run_par 146 ms, cp -r 321 ms; 500 files of 256 KiB, 76 ms, 32 ms and 76 ms; a source tree of 4525 files of 0.5 to 16 KiB in 780 directories, 167 ms, 40 ms and 156 ms. run_par is 2.2x, 2.4x and 3.9x faster than cp -r, and run is 1.08x and 1.07x slower than cp -r on the small-file and tree cases (derived from page data) |
| **Workload** | Generated directory trees copied to a fresh destination each iteration: 10,000 files of 2 KiB, 500 files of 256 KiB, and a 780-directory tree of 4,525 files of 0.5 to 16 KiB; cp -r is timed as a child process |
| **Metric** | time |
| **Hardware** | AMD Ryzen 7 4800H laptop CPU, NVMe SSD |
| **OS** | Linux |
| **Toolchain** | cargo bench with Criterion 0.5 (sample size 10); rustc version not stated |
| **Measured** | 2026-09 |
| **Last commit** | 2026-09-30 |
| **Platforms** | Linux, macOS and Windows (symlinks on Windows need developer mode or admin rights) |
| **Install** | cargo add dircpy |
| **Links** | [repository](https://github.com/woelper/dircpy) · [documentation](https://docs.rs/dircpy) · [benchmark](https://github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa27bc/README.md) |

## Verdict

Holds for run_par, which copies with up to four threads: 2.2x faster than cp -r on 10,000 small files, 2.4x on 500 files of 256 KiB and 3.9x on a source tree. The default sequential run() is no faster than cp -r (348 ms vs 321 ms and 167 ms vs 156 ms), so the speed comes only from opting into run_par, and the README itself says parallel copying can be slower on spinning disks.

**Why tier A:** First-party, but the Criterion benchmark that generates the data and times run, run_par and cp -r is in the repository, and the CPU and SSD are stated; the rustc version is not.

## Use it when

- Copying trees with many small files (caches, source trees, mail directories) to SSD or NVMe storage from a Rust program
- You need include/exclude filters or overwrite-if-newer/size-differs re-syncs, which only compare metadata (48 ms for the 10,000-file set)

## Skip it when

- Large files: copying is disk-bound and run_par had no advantage in the README's words, though it measured 2.4x on 256 KiB files
- Spinning disks, where the README says parallel copying can be slower
- You call run() and expect it to beat cp -r: it measured 7% to 8% slower on the small-file and tree cases

## How it is fast

run_par walks the source on the calling thread, creating directories and doing the include/exclude and overwrite checks, and hands file copies to up to four worker threads, so many small-file copies overlap on an SSD. Version 0.3.21 also cut the metadata lookups made per file.

## What it costs

- run_par uses up to four extra threads per copy

## Problems with the evidence

- First-party numbers from one laptop with a warm page cache; cp -r is timed as a separate process, which adds its spawn cost to every iteration
- Only four copy threads; no comparison with other parallel copiers (the bench runs lms only if installed, and no lms numbers are published)
- Results were published with the 0.3.21 rewrite in September 2026 (run_par without jwalk, fewer metadata lookups); older versions behave differently

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Copying to a new destination, measured with `cargo bench` on Linux with a Ryzen 7 4800H and an NVMe SSD:
>
> — [github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa…](https://github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa27bc/README.md)

> | 10000 files of 2 KiB | 348 ms | 146 ms | 321 ms | | 500 files of 256 KiB | 76 ms | 32 ms | 76 ms | | Source tree: 4525 files of 0.5 to 16 KiB in 780 directories | 167 ms | 40 ms | 156 ms |
>
> — [github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa…](https://github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa27bc/README.md)

> | Data | `run` | `run_par` | `cp -r` |
>
> — [github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa…](https://github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa27bc/README.md)

> For large files, copying is limited by the disk, and `run_par` has no advantage. On spinning disks, parallel copying can be slower.
>
> — [github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa…](https://github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa27bc/README.md)

> Copying again with `overwrite_if_newer` and `overwrite_if_size_differs` only compares metadata, and takes 48 ms for the 10000 files, with either method.
>
> — [github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa…](https://github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa27bc/README.md)

> //! Benchmarks `run` and `run_par` against `cp -r` (and `lms`, if installed) on generated data.
>
> — [github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa…](https://github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa27bc/benches/copy.rs)

> `run_par` copies files with up to 4 threads while walking the source, without jwalk. About 2x faster than `run` for many small files
>
> — [github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa…](https://github.com/woelper/dircpy/blob/b46769e12ea3b1313ecbcdd10b21acbc44aa27bc/Changelog.md)

</details>

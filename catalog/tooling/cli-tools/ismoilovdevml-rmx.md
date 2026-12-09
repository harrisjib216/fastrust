# rmx (ismoilovdevml; parallel rm -rf replacement)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Drop-in rm replacement that hands unlinks to up to 4 worker threads; 1.6x to 1.9x faster than rm on trees with many directories, even on flat directories, slower on large files on APFS.

| | |
|---|---|
| **Beats** | GNU coreutils rm (9.7 on Linux) and the system rm on macOS |
| **Claimed result** | Linux/XFS, rm vs rmx 0.8.0: node_modules (1,000 dirs x 20 files) 313 ms vs 168 ms (1.86x); deep 10k files 183 ms vs 109 ms (1.67x); flat 20,000 files 365 ms vs 344 ms (1.06x); flat 50,000 files 924 ms vs 884 ms (1.05x); 200 x 5 MB files 67 ms vs 69 ms (0.97x). macOS/APFS, rm vs rmx 0.9.0: node_modules 741 ms vs 476 ms (1.56x); deep 518 ms vs 283 ms (1.83x); 200 x 5 MB files 22 ms vs 41 ms (0.53x). |
| **Workload** | rm -rf of generated trees: node_modules-like (1,000 directories of 20 files), deep (200 x depth 10, 10k files), flat directories of 20,000 and 50,000 files, and 200 files of 5 MB |
| **Metric** | wall time, best of 7 (ms) |
| **Hardware** | Linux: 16-vCPU VM with XFS; macOS: GitHub macos-latest runner (Apple Silicon VM) |
| **OS** | Linux (XFS) and macOS (APFS) |
| **Last commit** | 2026-11-21 |
| **Platforms** | Linux, macOS (handle-relative engine), Windows (portable std engine); MSRV 1.88 |
| **Install** | cargo binstall --git https://github.com/ismoilovdevml/rmx rmx, Homebrew tap, or AUR rmx (the crates.io name rmx is an unrelated project) |
| **Links** | [repository](https://github.com/ismoilovdevml/rmx) · [documentation](https://github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a11607c1722c/README.md) · [benchmark](https://github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a11607c1722c/README.md) |

## Verdict

'A faster rm' holds for trees with many directories: 1.86x on a node_modules-shaped tree and 1.67x on a deep tree on Linux/XFS, 1.56x and 1.83x on macOS/APFS. On a single flat directory it is about even with rm on Linux (1.05x-1.06x), and on 200 large files it is even on Linux and 0.53x (slower) on APFS, which the README calls a known regression. Deletion is bound by kernel unlink work, so the gain is capped well under 2x.

**Why tier C:** First-party; the harness (scripts/bench.py) and a GitHub Actions macOS workflow are public, best of 7 with trees regenerated and synced per run on a stated 16-vCPU XFS VM, but no CPU model or toolchain is given and the Linux table was measured on 0.8.0.

## Use it when

- You delete node_modules, target/, .venv or monorepo trees with many directories often enough for a 1.5x-1.9x gain to matter

## Skip it when

- Your deletions are single flat directories (the kernel serializes unlinks in one directory, so rmx is on par with rm on Linux)
- You delete a few large files on APFS, where rmx 0.9.0 was 0.53x the speed of rm

## How it is fast

One walker thread opens directories with openat and lists them with readdir, packing names into shared batches of 128 that workers unlinkat relative to the open directory descriptor, so several directories are emptied at once without rebuilding paths; rm unlinks one file at a time.

## What it costs

- Parallel deletion contends inside the kernel on some filesystems (the README's APFS large-file regression)
- Implements only the common rm flags (-r -f -i -v -d plus a few safety options)

## Problems with the evidence

- Best-of-7 rather than median, on one VM per OS
- The Linux table was measured on 0.8.0; the README says 0.9.0 is within 1.5% on the same box
- No CPU model or compiler version stated

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | node_modules: 1,000 dirs × 20 files | 313 ms | 334 ms | **168 ms** | 1.86× | | deep: 200 × depth 10, 10k files | 183 ms | 192 ms | **109 ms** | 1.67× | | flat: 20,000 files | 365 ms | 409 ms | **344 ms** | 1.06× | | flat: 50,000 files | 924 ms | 1.02 s | **884 ms** | 1.05× | | 200 × 5 MB files | 67 ms | 68 ms | **69 ms** | 0.97× |
>
> — [github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a1160…](https://github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a11607c1722c/README.md)

> Linux, XFS on a 16-vCPU VM, GNU coreutils 9.7 `rm` (measured on 0.8.0; 0.9.0 is within ±1.5% in an interleaved A/B on the same box). Best of 7, tree regenerated and `sync`ed before every run
>
> — [github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a1160…](https://github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a11607c1722c/README.md)

> | node_modules: 1,000 dirs × 20 files | 741 ms | 823 ms | **476 ms** | 1.56× | | deep: 200 × depth 10, 10k files | 518 ms | 472 ms | **283 ms** | 1.83× |
>
> — [github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a1160…](https://github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a11607c1722c/README.md)

> | 200 × 5 MB files | **22 ms** | 23 ms | 41 ms | 0.53× |
>
> — [github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a1160…](https://github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a11607c1722c/README.md)

> A single flat directory is on par with `rm` on Linux: the kernel takes the parent directory's lock for every unlink
>
> — [github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a1160…](https://github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a11607c1722c/README.md)

> **At most 4 workers.**
>
> — [github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a1160…](https://github.com/ismoilovdevml/rmx/blob/3b0c303ea9bbcab0f1c294f7cee8a11607c1722c/README.md)

</details>

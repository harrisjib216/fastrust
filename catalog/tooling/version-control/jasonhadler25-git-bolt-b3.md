# git-bolt-b3 (BLAKE3 + zstd Git storage prototype)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0 OR TGPPL-1.0` · 🟢 active

> Experimental Git storage engine on BLAKE3 and zstd; 24x faster ingest and 23x faster fsck than Git on Linux, but slower status and 10x larger history.

| | |
|---|---|
| **Beats** | Stock Git 2.56.1 (SHA-1DC hashing, zlib, delta-compressed packs) |
| **Claimed result** | torvalds/linux (97,268 files): init + add + commit 43.89 s → 1.79 s (24.5×), fsck --full 7.55 s → 322.4 ms (23.4×), clone 11.83 s → 10.80 s (1.10×), status 175.0 → 516.2 ms (0.34×), .git 586.6 vs 318.2 MiB. git/git: init + add + commit 1.79 s → 104.8 ms (17.1×), status 0.54×. History of 4,975 commits: fsck 311.8 vs 144.3 ms (2.16× faster), .git 6.27 MiB vs 66.80 MiB (10.7× larger) |
| **Workload** | init + add + commit of a full working tree, fsck --full, edit + commit, local clone and status on ripgrep, git/git, CPython and Linux checkouts, plus conversion and verification of 4,975 commits of git/git history |
| **Metric** | wall time and .git size |
| **Hardware** | Apple M6, 12 cores, 16 GiB RAM (no CPU frequency pinning, warm filesystem cache) |
| **OS** | macOS (Darwin arm64 27.2.0), case-insensitive APFS |
| **Toolchain** | Rust stable (edition 2024); version and profile not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-28 |
| **Platforms** | macOS and Linux (benchmarked on macOS arm64) |
| **Install** | Build from the repository with cargo |
| **Links** | [repository](https://github.com/jasonhadler25/git-bolt-b3) · [benchmark](https://github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f20089c07272cb8d1914/README.md) |

## Verdict

Initial ingest and fsck --full are much faster (24.5x and 23.4x on the Linux tree) because multithreaded BLAKE3 replaces single-threaded SHA-1DC, but status is 0.34-0.55x on large trees, history without delta compression is 10.7x larger, and the prototype lacks merge, diff, branch and network remotes. The speed-ups describe a storage experiment, not a usable Git replacement.

**Why tier C:** First-party; benchmark scripts and full tables are in the repository and the machine is described, but no rustc version is given, runs are on a warm cache without frequency pinning, and the code is mostly AI-written and unaudited.

## Use it when

- Research into post-SHA-1 Git storage formats, or fast integrity checks of large snapshot imports

## Skip it when

- Any daily Git use: no merge, branch, diff, rebase, .gitignore or SSH/HTTPS remotes, and stock git cannot open converted repositories
- Long histories, where the lack of delta compression makes .git about 10x larger
- Workflows dominated by git status on large trees, where it is 2-3x slower

## How it is fast

Object IDs are 256-bit BLAKE3 hashes computed with a multithreaded implementation instead of Git's single-threaded collision-detecting SHA-1, objects are stored with zstd level 3 instead of zlib, and add, pack and fsck spread work across Rust worker threads.

## What it costs

- Drops SHA-1 compatibility entirely: converted repositories are unreadable by stock Git
- Per-object zstd without deltas trades disk for speed

## Problems with the evidence

- Status: experimental, version 0.5.0, unsupported, mostly written by AI agents with no security audit
- Warm-cache runs on one developer machine without frequency pinning
- Stock Git's fsck and add are single-threaded, which is most of the gap

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Status: experimental, version 0.5.0, unsupported. Written mostly by AI agents under the direction of Jason Hadler, with no human security audit yet.
>
> — [github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f2008…](https://github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f20089c07272cb8d1914/README.md)

> | `git/git` (4,872 files, 48.3 MiB) | 1.79 s → 104.8 ms (17.1×) | 146.6 → 23.0 ms (6.4×) | 18.7 → 8.9 ms (2.1×) | 544.3 → 513.4 ms (1.06×) | 11.3 → 21.0 ms (0.54×) | 13.70 vs. 14.91 MiB |
>
> — [github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f2008…](https://github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f20089c07272cb8d1914/README.md)

> | `torvalds/linux` (97,268 files, 1.6 GiB) | 43.89 s → 1.79 s (24.5×) | 7.55 s → 322.4 ms (23.4×) | 109.7 → 99.3 ms (1.1×) | 11.83 s → 10.80 s (1.10×) | 175.0 → 516.2 ms (0.34×) | 586.6 vs. 318.2 MiB |
>
> — [github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f2008…](https://github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f20089c07272cb8d1914/README.md)

> | `fsck --full` (`19,858` objects) | 311.8 ms | 144.3 ms | 2.16× faster |
>
> — [github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f2008…](https://github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f20089c07272cb8d1914/README.md)

> | `.git` disk size | 6.27 MiB | 66.80 MiB | 10.7× larger (no delta yet) |
>
> — [github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f2008…](https://github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f20089c07272cb8d1914/README.md)

> - Machine: Apple M6, macOS `Darwin arm64` (27.2.0), 12 cores, 16 GiB RAM, run on an idle developer machine with warm filesystem cache (no CPU frequency pinning).
>
> — [github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f2008…](https://github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f20089c07272cb8d1914/README.md)

> ## Headline comparison: `git-bolt-b3` (`BLAKE3` + `zstd -3`) vs. Stock Git (`2.56.1`)
>
> — [github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f2008…](https://github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f20089c07272cb8d1914/README.md)

> ### Multi-revision commit history (`git/git` `root..v1.4.0`: `4,975` commits, `19,858` objects, 1 signed tag)
>
> — [github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f2008…](https://github.com/jasonhadler25/git-bolt-b3/blob/5c3b4f7e0a6988ccce98f20089c07272cb8d1914/README.md)

</details>

# gitoxide (gix, pure-Rust Git: pack resolution, checkout, status)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust Git implementation whose parallel pack resolution and checkout beat Git by 1.6x to 3.3x on many cores in its own 2026 runs, at near parity on one thread.

| | |
|---|---|
| **Beats** | Git (the C implementation): git index-pack for pack resolution (version not stated), Apple Git 2.54.0 checkout-index for checkout, and git status / git ls-files in older reports |
| **Claimed result** | Pack resolution, Linux best-case pack (7.6M objects, 95.6 GB expanded): gix 137.48, 36.75, 19.81 and 13.16 s at 1, 4, 8 and 16 threads; Git 156.65, 60.48, 45.48 and 42.97 s; 1.14x to 3.27x. Pathological phpstan pack: Git 304.51 s at one thread, gix 1.07x, 1.37x, 1.80x and 2.31x faster at 1, 4, 8 and 16 threads. SHA-1 sibling pack: Git's default eight-thread run 125.11 s vs gix 30.60 s at eight threads (about 4.1x, derived from page data). Checkout of the Linux tree on an Apple M4 Max against Apple Git 2.54.0, median seconds: Git one worker 7.293862, gix one thread 6.875375, gix four workers 2.376388, Git four workers 3.745698 (1.06x single-threaded, 1.58x at four workers; ratios derived from page data). Older monthly reports: fetching the Linux kernel 1.5x faster than git on one core and 3x on all cores; gix status twice as fast as git on Linux and about 10% faster on macOS, later 1.44x on WebKit; gix index entries 1.5x to 2.5x faster than git ls-files. |
| **Workload** | Pack resolution (index-pack equivalent: decompress, apply deltas, hash every object) of three packs: a 7.6M-object Linux pack, SHA-1 and SHA-256 sibling packs of 10.9M objects, and a pathological 100.7k-object phpstan pack with one deep delta tree, at 1 to 16 threads. Initial checkout of a Linux tree from a prebuilt index into a fresh directory, gix through a probe with an already loaded index and Git with checkout-index --all --prefix, three rounds in rotated order. Older reports: full fetch of the Linux kernel, worktree status of WebKit (about 400k files), listing index entries. |
| **Metric** | time |
| **Hardware** | Apple M4 Max, 16 logical CPUs, native APFS (checkout); an ARMv8 Mac, model not stated (pack resolution) |
| **OS** | macOS |
| **Toolchain** | gix release builds (rustc version not stated for these runs); Apple Git 2.54.0 for checkout; pack-resolution Git version not stated, rebuilt with OpenSSL for the SHA-256 runs |
| **Measured** | 2026-11-22 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows (Windows is tested on CI) |
| **Install** | cargo add gix (library); cargo install gitoxide for the gix and ein binaries |
| **Links** | [repository](https://github.com/GitoxideLabs/gitoxide) · [documentation](https://docs.rs/gix) · [benchmark](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-pack/CHANGELOG.md) |

## Verdict

The project's own 2026 measurements back its speed claims where the work parallelises. Resolving the deltas of a 7.6M-object Linux pack took 13.16 s at 16 threads against Git's 42.97 s (3.27x), and checking out the Linux tree with four workers took 2.38 s against 3.75 s for Git with four workers. On one thread it is close to Git: 1.07x to 1.14x on pack resolution and 6.88 s vs 7.29 s on checkout. Not everything is faster: blame was up to 30% slower in February 2025, and status on macOS needed its threads capped to beat Git.

**Why tier C:** First-party measurements in the crates' changelogs, with the machine (Apple M4 Max for checkout), Git version for checkout, thread counts, raw times and the timing boundaries stated; the probes that took the timings are not published, the pack run names no machine or Git version, and both changelog sections are marked as agent-written.

## Use it when

- Rust programs that need Git operations in process without linking libgit2 or shelling out to git
- Cloning, fetching or indexing large packs on machines with many cores, where its delta resolution kept scaling to 16 threads while Git flattened out
- Checkouts of large trees, where four workers took 2.38 s against Git's 3.75 s

## Skip it when

- You need the full git command set: gitoxide's own goals exclude replicating git's commands, and push is still unchecked on its feature list
- Blame-heavy work: in February 2025 gix blame was typically up to 30% slower than Git with commit-graph caches
- Single-threaded use, where pack resolution and checkout were only 1.06x to 1.14x faster than Git

## How it is fast

Work that Git does serially or with a small default thread count is spread over all cores: delta trees in a pack are resolved by a lock-free work-stealing pool that hands out branches lazily, so one deep delta chain does not leave the other threads idle and memory stays bounded; checkout writes files from several workers; status runs the index-to-worktree check and the untracked-file walk in parallel. Packs are memory-mapped, and the object database can use faster pure-Rust DEFLATE (zlib-rs, and Sirocco since October 2026) and SHA-1 implementations.

## What it costs

- The gix API is still unstable (0.x) and changes between releases
- Large dependency tree and compile time compared with linking libgit2 through git2, though feature flags trim it
- Parallel paths use more CPU and memory than single-threaded Git for the same work; on macOS the automatic thread counts are capped because APFS contends

## Problems with the evidence

- All numbers are first-party; the pack and checkout results are in changelog entries marked as agent-written, and the probes that produced them are not published
- In the checkout comparison Git's timer includes process startup and index loading while gix timed only the checkout call with the index already loaded, which favours gix
- The pack-resolution run states neither the machine model nor the Git version; Git's SHA-256 comparison was first run with a slow portable SHA-256 backend and redone against an OpenSSL build
- The 2022 fetch figures predate April 2025, when gitoxide switched to collision-detecting SHA-1 and its hashing slowed by roughly 3x; SHA-1 got about 2.4x faster again in September 2026, after the pack benchmark
- Status figures are single anecdotes from 2023 and 2024 (one run on a contributor's Linux machine, no versions), and on macOS gix status was first half as fast as git until its thread count was capped
- All 2026 runs are on Apple Silicon Macs with APFS; there are no current Linux or Windows numbers

## Evidence

<details>
<summary>27 quotes from the sources, checked 2026-12-08</summary>

> be the best performing implementation
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/README.md)

> ## 0.74.0 (2026-08-22)
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-pack/CHANGELOG.md)

> The 7.6M-object fixture expands to 95.6 GB and guards the already-friendly   case.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-pack/CHANGELOG.md)

> The new implementation takes 137.48,   36.75, 19.81, and 13.16 seconds wall clock at 1, 4, 8, and 16 threads;
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-pack/CHANGELOG.md)

> Git takes 156.65, 60.48, 45.48, and 42.97 seconds at the same   thread counts, so gix's advantage grows from 1.14x to 3.27x.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-pack/CHANGELOG.md)

> Git takes 304.51, 168.06, 98.80, 65.41, and   52.79 seconds, for 5.77x one-to-sixteen-thread scaling. At equal thread   counts, gix is 1.07x, 1.37x, 1.80x, and 2.31x faster at 1, 4, 8, and   16 threads.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-pack/CHANGELOG.md)

> The pack contains 100.7k objects but expands to 174.6 GB because one root   ends in a deep, expensive delta tree.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-pack/CHANGELOG.md)

> The default eight-thread Git run takes 125.11 seconds, while gix takes   30.60 seconds at eight threads and 20.74 seconds at 16.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-pack/CHANGELOG.md)

> The Git SHA-256 comparison was initially unfair: the local Git build used   the portable SHA256_BLK backend while RustCrypto selected ARMv8 SHA-2   instructions.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-pack/CHANGELOG.md)

> Use lock-free local deques and a shared root injector so idle workers can   steal branches from the last expensive root without every worker hoarding   roots.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-pack/CHANGELOG.md)

> ## 0.38.0 (2026-11-22)
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-worktree-state/CHANGELOG.md)

> On an Apple M4 Max with 16 logical CPUs and native case-insensitive APFS,
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-worktree-state/CHANGELOG.md)

> checks the same collision-safe Linux tree against Apple Git 2.54.0.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-worktree-state/CHANGELOG.md)

> | Git, one worker | 7.293862 | 7.279254–7.394098 |   | `gix`, one thread | 6.875375 | 6.822443–6.958276 |   | `gix`, four workers | 2.376388 | 2.349792–2.493034 |
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-worktree-state/CHANGELOG.md)

> Its timer includes   process startup and index loading; `gix` times the checkout call with an   already loaded index.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-worktree-state/CHANGELOG.md)

> | 4 | 3.745698 | 3.611599–3.768478 |
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/gix-worktree-state/CHANGELOG.md)

> it makes **fetching the linux kernel** in full **1.5x** faster than `git` on a single core and **3x** faster than git when using all 8.5 cores
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/22-10.md)

> `gix` works best with 3 to 4 threads, which is when it is about 10% faster than `git`, at least on MacOS.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/23-09.md)

> On Linux, and my gratitude goes to Pascal Kuthe who tested it on his machine, `gix` ends up being twice as fast as `git` where `gix status` on WebKit takes only 150ms!!
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/23-09.md)

> I quickly added a `gix status` just to notice that on WebKit, it was about half as fast as `git`.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/23-09.md)

> In a first near apples-to-apples comparison of `git status` on the WebKit repository we already see very promising results of 1.44x speedup.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/24-02.md)

> The result of this is that `gix index entries` is 1.5x to 2.5x faster than `git`.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/23-08.md)

> `gix blame` *can* be a bit faster than Git, but it typically is still up to 30% slower when commitgraph caches are used.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/25-02.md)

> it reduces the SHA1 hashing speed by a factor of roughly 3x, a slowdown most noticeable when cloning repositories.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/25-04.md)

> we see a roughly **2.4x** speedup, yes, 140% faster (!!), in SHA-1 hashing
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/26-09.md)

> **replicate `git` command functionality perfectly**
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/README.md)

> * [ ] push
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/README.md)

</details>

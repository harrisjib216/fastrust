# fd (find replacement)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Parallel, gitignore-aware find replacement; one README run found the same 546 files 13x faster than find -iname and 23x faster than find -iregex.

| | |
|---|---|
| **Beats** | find (GNU findutils assumed; the version is not stated) with -iregex and -iname |
| **Claimed result** | Searching a home folder of ~750,000 directories and about 4 million files for names ending in [0-9].jpg, warm cache: find -iregex 19.922 s, find -iname 11.226 s, fd -u 854.8 ms; approximately 23 times faster than find -iregex and about 13 times faster than find -iname. An earlier run on a smaller tree (about 190 thousand directories): find -iregex 7.236 s, find -iname 3.914 s, fd -HI 811.6 ms. |
| **Workload** | Find files whose names end in a digit followed by .jpg under a home directory, with hidden and ignored paths included in fd (-u) so it walks the same tree as find; hyperfine, warm disk cache |
| **Metric** | time |
| **Measured** | 2023-12-19 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux, macOS and Windows binaries; packaged by most distributions (as fd-find on Debian and Ubuntu) |
| **Install** | cargo install fd-find (or a release binary, apt install fd-find, brew install fd) |
| **Links** | [repository](https://github.com/sharkdp/fd) · [documentation](https://github.com/sharkdp/fd/blob/master/README.md) · [benchmark](https://github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee/README.md#benchmark) |

## Verdict

In the README's hyperfine run fd -u took 854.8 ms against 19.922 s for find -iregex and 11.226 s for find -iname, finding the same 546 files: the stated 23x and 13x match the table. It is one warm-cache run on the author's unpublished home directory and unstated machine, and it compares fd's parallel walk with single-threaded find.

**Why tier B:** Beyond fd's own README run (author's home directory, machine and versions unstated), an independent hyperfine comparison of fd and GNU find on a ~7.6 million-file home directory was published by the author of the competing bfs in July 2023; it states no machine or fd version, and it measures traversal with a never-matching pattern rather than the README's name search.

## Use it when

- Interactive name searches over large trees (home directories, monorepos) on SSDs, where parallel directory reads help
- You want hidden and gitignored paths skipped by default, which makes typical searches faster still

## Skip it when

- Scripts that need POSIX find's predicates (-newer, -perm, -prune combinations) or must run where only findutils is installed
- Small trees, where both finish in milliseconds
- Spinning disks or network file systems, where parallel walking may not help (not measured)

## How it is fast

fd walks the tree on several threads with the ignore crate (the walker behind ripgrep) and matches names with the regex crate, so directory reads overlap and matching is cheap; find reads one directory at a time on one thread. By default fd also skips hidden and gitignored paths, which the benchmark turned off with -u.

## What it costs

- Different syntax and defaults from find: regex patterns, smart case, and hidden and ignored files skipped unless -H, -I or -u is passed
- Runs several threads, which competes with other work on the machine

## Problems with the evidence

- One benchmark on one machine, as the README says; the hardware, OS, storage and the fd and find versions are not given
- The tree is the author's home directory, which is not reproducible
- fd uses all cores and find one, so part of the lead is parallelism rather than per-file work
- Warm cache only in the README; it says cold-cache runs show the same trends but publishes no numbers
- An independent hyperfine run by Tavian Barnes, author of the competing bfs, published 2023-07-18 (his ~7.6 million-file home directory, machine and fd version not stated), found fd slower than GNU find on a full traversal: fd -u with a never-matching regex took 8.209 s against 7.021 s for find -false; when stopping at the first match of a file at depth 3, fd -1 took 2.783 s (±1.761 s) against 4.786 s for find -quit. That pure-traversal result does not reproduce the README's 13x lead over find -iname, but it comes from a competitor and measures traversal with no real matching, so the verdict is kept.

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-10</summary>

> Let's search my home folder for files that end in `[0-9].jpg`. It contains ~750,000 subdirectories and about a 4 million files.
>
> — [github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee…](https://github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee/README.md)

> The following benchmarks are performed with a "warm"/pre-filled disk-cache (results for a "cold" disk-cache show the same trends).
>
> — [github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee…](https://github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee/README.md)

> Benchmark 1: find ~ -iregex '.*[0-9]\.jpg$'   Time (mean ± σ):     19.922 s ±  0.109 s
>
> — [github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee…](https://github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee/README.md)

> Benchmark 2: find ~ -iname '*[0-9].jpg'   Time (mean ± σ):     11.226 s ±  0.104 s
>
> — [github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee…](https://github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee/README.md)

> Benchmark 3: fd -u '[0-9]\.jpg$' ~   Time (mean ± σ):     854.8 ms ±  10.0 ms
>
> — [github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee…](https://github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee/README.md)

> For this particular example, `fd` is approximately **23 times faster** than `find -iregex` and about **13 times faster** than `find -iname`. By the way, both tools found the exact same 546 files :smile:.
>
> — [github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee…](https://github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee/README.md)

> **Note**: This is *one particular* benchmark on *one particular* machine.
>
> — [github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee…](https://github.com/sharkdp/fd/blob/10f33263de173eb636121cc16827d29fbbef27ee/README.md)

> Benchmark 3: fd -u '[0-9]\.jpg$' ~   Time (mean ± σ):     854.8 ms ±  10.0 ms
>
> — [github.com/sharkdp/fd/blob/61ebd9be6a0c0e380028509be9553aac7931fe08…](https://github.com/sharkdp/fd/blob/61ebd9be6a0c0e380028509be9553aac7931fe08/README.md)

> It contains ~190.000 subdirectories and about a million files.
>
> — [github.com/sharkdp/fd/blob/194dbe20339c36879b5abb1058cdd8486b4824d9…](https://github.com/sharkdp/fd/blob/194dbe20339c36879b5abb1058cdd8486b4824d9/README.md)

> Benchmark #1: find ~ -iregex '.*[0-9]\.jpg$'    Time (mean ± σ):      7.236 s ±  0.090 s
>
> — [github.com/sharkdp/fd/blob/194dbe20339c36879b5abb1058cdd8486b4824d9…](https://github.com/sharkdp/fd/blob/194dbe20339c36879b5abb1058cdd8486b4824d9/README.md)

> Benchmark #2: find ~ -iname '*[0-9].jpg'    Time (mean ± σ):      3.914 s ±  0.027 s
>
> — [github.com/sharkdp/fd/blob/194dbe20339c36879b5abb1058cdd8486b4824d9…](https://github.com/sharkdp/fd/blob/194dbe20339c36879b5abb1058cdd8486b4824d9/README.md)

> Benchmark #3: fd -HI '.*[0-9]\.jpg$' ~    Time (mean ± σ):     811.6 ms ±  26.9 ms
>
> — [github.com/sharkdp/fd/blob/194dbe20339c36879b5abb1058cdd8486b4824d9…](https://github.com/sharkdp/fd/blob/194dbe20339c36879b5abb1058cdd8486b4824d9/README.md)

> COMMAND_FIND="find '$SEARCH_ROOT' -iregex '.*[0-9]\\.jpg$'" COMMAND_FIND2="find '$SEARCH_ROOT' -iname '*[0-9].jpg'"
>
> — [github.com/sharkdp/fd-benchmarks/blob/57389548465bbc580fbc5322690b1…](https://github.com/sharkdp/fd-benchmarks/blob/57389548465bbc580fbc5322690b1e5d81462ac4/warm-cache-simple-pattern.sh)

> bfs 3.0: the fastest find yet! 2023-07-18 Tavian Barnes
>
> — [tavianator.com/2023/bfs_3.0.html](https://tavianator.com/2023/bfs_3.0.html)

> For exploring my entire home directory (~7.6 million files), the new bfs is 2.2× faster than the previous release series, and almost 3× faster than GNU find. Surprisingly, fd was the slowest in this benchmark.
>
> — [tavianator.com/2023/bfs_3.0.html](https://tavianator.com/2023/bfs_3.0.html)

> Benchmark 1: fd -u '^$' ~ Time ( mean ± σ ): 8.209 s ± 0.023 s
>
> — [tavianator.com/2023/bfs_3.0.html](https://tavianator.com/2023/bfs_3.0.html)

> Benchmark 2: find ~ -false Time ( mean ± σ ): 7.021 s ± 0.045 s
>
> — [tavianator.com/2023/bfs_3.0.html](https://tavianator.com/2023/bfs_3.0.html)

> Similarly, for fd I used the regex ^$ which never matches a filename.
>
> — [tavianator.com/2023/bfs_3.0.html](https://tavianator.com/2023/bfs_3.0.html)

> Benchmark 1: fd -usg1 kd-forest.mkv ~ Time ( mean ± σ ): 2.783 s ± 1.761 s
>
> — [tavianator.com/2023/bfs_3.0.html](https://tavianator.com/2023/bfs_3.0.html)

> Benchmark 2: find ~ -name kd-forest.mkv -quit Time ( mean ± σ ): 4.786 s ± 0.023 s
>
> — [tavianator.com/2023/bfs_3.0.html](https://tavianator.com/2023/bfs_3.0.html)

</details>

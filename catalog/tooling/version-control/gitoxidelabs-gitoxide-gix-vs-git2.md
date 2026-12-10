# gix (gitoxide's library) as a replacement for git2/libgit2

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust Git library that sped up every tool ported to it from git2, typically by about 25%; the 40x-plus headline gains came from changing what the tools did, not from the swap alone.

| | |
|---|---|
| **Beats** | libgit2 through the git2 crate, in the projects that were ported: onefetch, gengo, GQL, cargo-binstall, GitButler and Cargo's cargo package |
| **Claimed result** | onefetch ~2.2x faster (April 2022 report; onefetch 2.13.0: more than twice as fast, from fewer allocations plus gitoxide); removing the remaining git2 status code: 3% faster on Linux, 11% on Git and 23% on WebKit. gengo 40x to 60x faster, with gix about 8 times faster than git2 for attribute queries on a single core; the author says speedups from the swap alone are typically in the 25% range. GQL 25% faster on average and 4 times faster showing diffs. cargo-binstall 9min with git2 to 17s with gitoxide, after also switching to shallow bare clones. GitButler branch listing 1.5x up to over 20x to 35x faster and branch details 2.6x. cargo package at least 25% faster from faster dirty-file checks. A large checkout cost 16s with git2 against 11s with Git. |
| **Workload** | Whole-program runs of downstream tools before and after porting from git2 to gix: onefetch on the Linux, Git and WebKit repositories, gengo's language classification (attribute lookups) on large repositories such as WebKit, GQL queries and diffs, cargo-binstall fetching a crate manifest from the crates.io index, GitButler listing branches, cargo package detecting changed files |
| **Metric** | time |
| **Measured** | 2023-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo add gix (pick features; default-features = false trims the build) |
| **Links** | [repository](https://github.com/GitoxideLabs/gitoxide) · [documentation](https://docs.rs/gix) · [benchmark](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/23-09.md) |

## Verdict

Swapping git2 for gix did speed up every project the gitoxide author reports on, but the like-for-like gains are modest: about 25% is described as typical, onefetch gained 3% to 23% when its last git2 code went, and GQL 25% on average. The big multiples (40x to 60x for gengo, 9 minutes to 17 seconds for cargo-binstall, 20x to 35x for GitButler's branch listing) came from also changing the work done, from multithreading, or from git2 APIs and defaults that are slow, not from the library swap alone.

**Why tier C:** First-party: one-line summaries in the gitoxide author's monthly reports, and a changelog note in onefetch (which he co-maintains), with no hardware, versions, inputs or benchmark code on the cited pages.

## Use it when

- A Rust tool spends its time in Git reads (attributes, status, tree and commit walks) through git2 and can use several threads
- You want to drop the C libgit2 dependency, or need shallow clones and Git-compatible configuration and credential handling

## Skip it when

- You want a simple, stable API: the author himself says git2 is fast enough by default with a simpler, more usable API, while gix needs API work for much functionality
- You need operations gix does not have yet, such as push
- A 25%-ish gain is not worth porting and testing code that already works

## How it is fast

gix leaves out work git2 does by default, such as verifying every object it reads, caches objects more aggressively, and is built to be used from many threads, so callers can parallelise attribute lookups, status checks and tree walks that git2 runs serially. Its status runs the index check and the directory walk at the same time, and it supports shallow and bare fetches, which let tools such as cargo-binstall avoid a full clone and checkout.

## What it costs

- The gix API is unstable (0.x releases) and lower level than git2 in many areas
- Push and some other write operations are not implemented
- More crates to compile, though default-features = false keeps the set small

## Problems with the evidence

- No machine, OS, versions, inputs or benchmark code accompany any of these numbers; they are summaries written by the gitoxide author
- The largest multiples are not like for like: cargo-binstall switched from a full clone with a working-tree checkout to a shallow bare clone, gengo also gained multithreading, and onefetch 2.13.0 also cut allocations
- GitButler configured git2 to stop verifying objects so the comparison would be fair, which says part of git2's gap is a default that can be switched off
- The reports date from April 2022 to July 2025; both libraries have changed since
- The 16s git2 and 11s Git checkout figures come from a September 2025 report that only projected a gix time, so they show git2 slower than Git, not a measured gix speedup
- The authors of weavatrix-git, a competing read-only Git library, timed gix 0.86.0 against git2 0.21.0 (vendored libgit2) on Windows with Rust 1.88 in July 2026, after checking both returned identical results: on a 2,000-commit fixture gix walked 1,000 commits in 0.884 ms against 1.552 ms (p50) and 3.940 against 10.483 ms when reopening the repository, read a 10,000-path index in 1.100 against 1.489 ms, and served 1,000 cached object reads in 0.068 against 5.640 ms, so 1.35x to 2.7x on most operations (derived from page data), in line with the modest like-for-like gains described here; these are synthetic fixtures, not the ported projects.

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-10</summary>

> `onefetch` is now ~2.2x faster in the repositories I tested and is more correct as well.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/22-04.md)

> `onefetch` is now typically more than twice as fast when executing. This was achieved by reducing allocations and switching to `gitoxide` for the most taxing tasks.
>
> — [github.com/o2sh/onefetch/blob/b621cd91709516223b97f162c29544dcd952f…](https://github.com/o2sh/onefetch/blob/b621cd91709516223b97f162c29544dcd952f627/CHANGELOG.md)

> ## 2.13.0 (2022-10-21)
>
> — [github.com/o2sh/onefetch/blob/b621cd91709516223b97f162c29544dcd952f…](https://github.com/o2sh/onefetch/blob/b621cd91709516223b97f162c29544dcd952f627/CHANGELOG.md)

> The performance difference is quite stark ranging from 3% faster when running `onefetch` in the Linux repository, 11% faster in the Git repository, and finally, 23% faster in the WebKit repository.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/24-03.md)

> ### `gengo` - now uses `gix` and is 40x to 60x faster!
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/23-09.md)

> Typically, speedups by this alone are in the 25% range, but in this case it turns out that the `git2` API for checking attributes is incredibly slow - so slow in fact that `gix` is about 8 times faster for attribute queries on a single core. Combine this with standard fearless multi-threading and one gets up to 60x the speed on huge repositories like WebKit.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/23-09.md)

> In average, it's now 25% faster, but it's also 4 times faster when showing diffs.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/23-09.md)

> ### `cargo-binstall` speedups: 9min with `git2` to 17s` with `gitoxide`
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/23-07.md)

> Previously it would use `git2` to perform a *temporary* clone of the entire crates-io index, along *with a whole* working tree checkout.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/23-07.md)

> I submitted a PR to use `gitoxide` instead, which now performs shallow, bare checkouts instead and extracts the manifest directly from git trees instead.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/23-07.md)

> First off, to compare apples to apples `git2` is now [configured](https://github.com/gitbutlerapp/gitbutler/blob/84b2db96857145a8bbf8650ab015cf9cd41e2592/crates/gitbutler-project/src/lib.rs#L13) to be more similar to `gix`, which also doesn't constantly verify objects.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/24-08.md)

> by a factor of *2.6x*, as a follow-up to [listing branches](https://github.com/gitbutlerapp/gitbutler/pull/4632) which got faster from 1.5x, up to over 20x to 35x.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/24-08.md)

> And even though `gix` typically ends up faster, `git2` offers great value nonetheless as it's fast-enough by default while sporting a pretty simple and usable API.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/24-08.md)

> at least 25% more performance thanks to faster dirty-files checking.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/25-07.md)

> this would mean that rather large checkouts that cost 16s with `git2` and 11s with Git could take as little as 2.2s with `gitoxide` with as little as 3 threads.
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/etc/reports/25-09.md)

> * [ ] push
>
> — [github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c40…](https://github.com/GitoxideLabs/gitoxide/blob/94a3ea52f21adffe8cf7d04dd8c409fc7f7396c7/README.md)

> The separate, non-published `tools/competitor-bench` crate pins [`gix` 0.86.0](https://docs.rs/gix/0.86.0) and [`git2` 0.21.0](https://docs.rs/git2/0.21.0).
>
> — [docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md](https://docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md)

> Windows, Rust 1.88 MSVC, release builds, 2026-07-27:
>
> — [docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md](https://docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md)

> | history warm, 1,000 | 0.355/0.635 ms | 0.884/1.444 ms | 1.552/2.184 ms |
>
> — [docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md](https://docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md)

> | history reopen, 1,000 | 2.521/3.443 ms | 3.940/5.212 ms | 10.483/12.165 ms |
>
> — [docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md](https://docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md)

> | cached object, 1,000 reads | 0.082/0.121 ms | 0.068/0.101 ms | 5.640/9.184 ms |
>
> — [docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md](https://docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md)

> | warm canonical paths | 1.160/1.778 ms | 1.100/1.702 ms | 1.489/2.150 ms |
>
> — [docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md](https://docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md)

> | reopen + canonical paths | 5.225/8.738 ms | 7.745/11.755 ms | 11.251/16.942 ms |
>
> — [docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md](https://docs.rs/crate/weavatrix-git/0.3.1/source/BENCHMARKS.md)

</details>

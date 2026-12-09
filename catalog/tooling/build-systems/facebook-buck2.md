# Buck2 (Meta's build system, rewritten in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Build systems and monorepo task runners](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (core); build rules in Starlark` · `MIT OR Apache-2.0` · 🟢 active

> Meta's Rust rewrite of Buck, 2x faster than Buck1 by Meta's internal measure; in the only public comparison with a tuned Bazel, about the same speed.

| | |
|---|---|
| **Beats** | Buck1 (Meta's earlier Java build system) for Meta's own claim; Bazel 6.2.0 in BuildBuddy's independent comparison |
| **Claimed result** | Meta: builds 2x as fast as Buck1 (README: up to 2x faster than Buck1 in practice). BuildBuddy, 2,002-target synthetic build, mean of 10 runs: local build Buck2 41.175 s vs Bazel 65.631 s as first configured, 42.580 s with the corrected setup and 40.455 s with build-event upload off; remote execution with a warm cache 7.937 s vs 9.798 s, 10.047 s and 6.208 s; remote execution without a cache 203.431 s vs 106.062 s, 73.009 s and 70.788 s. Anecdote from dtolnay: clean build of cxx 6.2 seconds with Buck2 vs 19.9 seconds with Bazel. Buck2 1.03x faster than corrected Bazel locally, 2.9x slower without a remote cache, 3.2x faster on cxx (derived from page data) |
| **Workload** | BuildBuddy: a generated graph of 2,002 genrule targets in four stages (1,000 x and 1,000 y files, 1,000 concatenations, one final concatenation and a test), each action sleeping a random 0-4 seconds, built and tested from clean with hyperfine (one warm-up, 10 runs) locally and on BuildBuddy remote execution with and without a remote cache. Meta: internal builds, unspecified. dtolnay: clean build of the cxx crate's Buck2 and Bazel rules on one machine. |
| **Metric** | wall time (mean of 10 runs, lower is better) |
| **Toolchain** | Bazel 6.2.0 with --strategy=local and --jobs=200 locally, --jobs=600 remotely; Buck2 built from source with nightly Rust (spring 2023, version not stated); BuildBuddy remote execution |
| **Measured** | 2023-06-15 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | Prebuilt binaries from the GitHub releases, or cargo +nightly install --git https://github.com/facebook/buck2.git buck2 |
| **Links** | [repository](https://github.com/facebook/buck2) · [documentation](https://buck2.build/) · [benchmark](https://www.buildbuddy.io/blog/buck2-review/) |

## Verdict

The 2x figure in the README and the launch post is Buck2 against Buck1 on Meta's internal builds, with no published method, and the README itself says appropriate comparisons with Bazel have not been made. The one public, reproducible comparison with Bazel (BuildBuddy, 2023) first had Buck2 1.6x faster on a local synthetic build, but after the Bazel team corrected the setup Bazel matched it locally (42.6 s and 40.5 s against Buck2's 41.2 s), was faster with a warm remote cache once build-event upload was off (6.2 s against 7.9 s), and was 2.9x faster under remote execution without a cache. Against Bazel, Buck2 is competitive rather than faster.

**Why tier B:** BuildBuddy, a Bazel remote-execution vendor independent of Meta, published the BUILD files, flags, Bazel version and hyperfine output and a benchmark repository; it gives no CPU or Buck2 version, and the workload is synthetic. Meta's Buck1 figure is first-party with no method or data.

## Use it when

- You run Buck1 or a large multi-language monorepo where Meta's own experience applies
- You want a Bazel-like build with Starlark rules that live outside the core and a daemon that keeps the graph warm

## Skip it when

- You are choosing it over a well-configured Bazel for speed alone: the public comparison found them on par locally, and Bazel ahead under remote execution
- You need a large open ecosystem of rules: Buck2's prelude covers fewer languages and third-party rules than Bazel's

## How it is fast

Buck2's core is a Rust daemon built on DICE, an incremental computation engine that keeps the whole build graph in memory and recomputes only what a change invalidates. Its loading, analysis and execution phases do not block one another, so actions can start while the graph is still being explored, and it speaks the same remote-execution API as Bazel. Meta also credits virtual file systems with Watchman-based change detection for its internal speed.

## What it costs

- Smaller ecosystem and community than Bazel; Meta builds from HEAD and recommends pinning a recent nightly or release yourself
- Hermetic builds are enforced only under remote execution; local builds are not sandboxed
- A resident daemon that holds the build graph in memory

## Problems with the evidence

- The 2x headline compares against Buck1 on Meta's internal builds; no method or data is published, and the README says appropriate comparisons with Bazel have yet to be performed
- BuildBuddy's first numbers favoured Buck2 1.6x locally; the Bazel team then pointed out that the Bazel rules used tools instead of srcs, which doubled its action count, and the corrected run removed the gap
- BuildBuddy's workload is synthetic: actions mostly sleep, so it measures scheduling and remote-execution overhead, not compilers
- The comparison is from 2023 (Bazel 6.2.0, an early open-source Buck2); both have changed since, and BuildBuddy sells Bazel remote execution
- The cxx figure is one developer's machine, could not be reproduced by a reply in the same thread, and that reply found Bazel's build of cxx fully serialized

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Buck2 is up to 2x faster than Buck1 _in   practice_[^perf-note].
>
> — [github.com/facebook/buck2/blob/83e2ea027c8136ade8af06d6bc7b4558530a…](https://github.com/facebook/buck2/blob/83e2ea027c8136ade8af06d6bc7b4558530abe2a/README.md)

> This number comes from internal usage of Buck1 versus Buck2 at Meta. Please     note that _appropriate_ comparisons with systems like Bazel have yet to be     performed; Buck1 is the baseline because it's simply what existed and what     had to be replaced.
>
> — [github.com/facebook/buck2/blob/83e2ea027c8136ade8af06d6bc7b4558530a…](https://github.com/facebook/buck2/blob/83e2ea027c8136ade8af06d6bc7b4558530abe2a/README.md)

> In our internal tests at Meta, we observed that Buck2 completed builds 2x as fast as Buck1.
>
> — [engineering.fb.com/2023/04/06/open-source/buck2-open-source-large-s…](https://engineering.fb.com/2023/04/06/open-source/buck2-open-source-large-scale-build-system/)

> with a total of 2002 user-defined targets and 4 stages, assuming perfect concurrency, it should result in a worst-case 16 seconds, average 8 seconds, sleep overhead. let's use bazel's latest release, 6.2.0, as our baseline and see how buck2 compares.
>
> — [buildbuddy.io/blog/buck2-review/](https://www.buildbuddy.io/blog/buck2-review/)

> the bazel team did reach out to me with some corrections to how the benchmark was setup. please find revised numbers at bottom of this blog.
>
> — [buildbuddy.io/blog/buck2-review/](https://www.buildbuddy.io/blog/buck2-review/)

> instead of using the tools attribute in bazel's genrule , i should have used srcs
>
> — [buildbuddy.io/blog/buck2-review/](https://www.buildbuddy.io/blog/buck2-review/)

> tools local build rbe (with remote cache) rbe (without remote cache) buck2 41.175 s ± 2.183 s 7.937 s ± 0.487 s 203.431 s ± 29.882 s bazel w. tools (old) 65.631 s ± 0.460 s 9.798 s ± 0.515 s 106.062 s
>
> — [buildbuddy.io/blog/buck2-review/](https://www.buildbuddy.io/blog/buck2-review/)

> bazel w. srcs 42.580 s ± 1.881 s 10.047 s ± 0.517 s 73.009 s
>
> — [buildbuddy.io/blog/buck2-review/](https://www.buildbuddy.io/blog/buck2-review/)

> bazel w. srcs , no bes 40.455 s ± 2.275 s 6.208 s ± 0.444 s 70.788 s
>
> — [buildbuddy.io/blog/buck2-review/](https://www.buildbuddy.io/blog/buck2-review/)

> this shows that when configured correctly, bazel's performance is very competitive with buck2's, and that buck2 still has some room for growth in areas such as remote build execution.
>
> — [buildbuddy.io/blog/buck2-review/](https://www.buildbuddy.io/blog/buck2-review/)

> on my machine `buck2 clean && time buck2 build :cxx` takes 6.2 seconds. `bazel clean && time bazel build :cxx` takes 19.9 seconds.
>
> — [news.ycombinator.com/item?id=35470371](https://news.ycombinator.com/item?id=35470371)

> when i build your cxx repo with bazel and load the invocation trace, the build was fully serialized.
>
> — [news.ycombinator.com/item?id=35470371](https://news.ycombinator.com/item?id=35470371)

</details>

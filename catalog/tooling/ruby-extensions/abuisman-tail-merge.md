# TailMerge (Ruby gem wrapping the tw_merge crate, against tailwind_merge)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (magnus extension for Ruby)` · `MIT` · 🟢 active

> Ruby Tailwind class merger backed by the tw_merge crate; the 132x gap is against building a new Ruby merger per call, and cached against cached it is about 1.5x.

| | |
|---|---|
| **Beats** | The pure-Ruby tailwind_merge gem (TailwindMerge::Merger) |
| **Claimed result** | 1000 passes over a fixed set of class lists: TailMerge.merge 0.391821 s vs TailwindMerge::Merger.new each time 51.883713 s; cached TailMerge 0.013560 s vs cached TailwindMerge 0.020051 s (about 132x and 1.5x, derived from page data) |
| **Workload** | benchmark.rb merges a fixed set of 38 Tailwind class strings and arrays 1,000 times with each strategy |
| **Metric** | real time (Ruby Benchmark.bm) |
| **Toolchain** | tw_merge 0.1.22 through magnus; Ruby and tailwind_merge versions not stated |
| **Last commit** | 2026-11-09 |
| **Platforms** | CRuby 3.2+ (native extension compiled on install) |
| **Install** | bundle add tail_merge |
| **Links** | [repository](https://github.com/abuisman/tail_merge) · [benchmark](https://github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b454285181981376dbef2e90/README.md) |

## Verdict

The 51.9 s vs 0.39 s gap (about 132x, derived from page data) comes from the Ruby side calling TailwindMerge::Merger.new for every merge, rebuilding the class-group configuration each time; tailwind_merge's README shows a merger kept in an instance variable and says its expensive computations happen up front. With both libraries reused and cached, the same run gives 13.6 ms vs 20.1 ms, about 1.5x (derived from page data), and both of those are mostly cache lookups. Uncached Rust against a reused, uncached Ruby merger was not measured.

**Why tier C:** First-party; benchmark/benchmark.rb is in the repository but no Ruby version, gem versions or hardware are given, and the output is a single Benchmark.bm run.

## Use it when

- Rails or ViewComponent apps that merge many distinct Tailwind class lists per request and already build native gems

## Skip it when

- You reuse one TailwindMerge::Merger already: its LRU cache makes repeated merges cheap
- You can't compile Rust extensions on deploy

## How it is fast

Class lists are passed to tw_merge's Rust implementation through magnus; an instance API adds a result cache so repeated class lists skip the merge entirely.

## What it costs

- Requires a Rust toolchain to install the gem

## Problems with the evidence

- Ruby baseline constructs a new Merger on every call
- Cached results measure hash lookups, not merging
- No Ruby, gem or hardware details; single run

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> TailMerge merges classes significantly faster than pure Ruby alternatives.
>
> — [github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b45428518198137…](https://github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b454285181981376dbef2e90/README.md)

> Rust: TailMerge.merge (all samples):          0.371744   0.019642   0.391386 (  0.391821) Rust: Cached TailMerge.merge (all samples):   0.012976   0.000580   0.013556 (  0.013560) Ruby: TailwindMerge each time (all samples): 51.488919   0.225130  51.714049 ( 51.883713) Ruby:Cached TailwindMerge (all samples):      0.019882   0.000166   0.020048 (  0.020051)
>
> — [github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b45428518198137…](https://github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b454285181981376dbef2e90/README.md)

> The benchmark loops through an array of strings and arrays and merges them 1000 times.
>
> — [github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b45428518198137…](https://github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b454285181981376dbef2e90/README.md)

> The difference between the cached runs, obviously, is much smaller as we are basically benchmarking the cache lookup and not the actual merge.
>
> — [github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b45428518198137…](https://github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b454285181981376dbef2e90/README.md)

> TailwindMerge::Merger.new.merge(classes)
>
> — [github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b45428518198137…](https://github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b454285181981376dbef2e90/benchmark/benchmark.rb)

> cached_merger = TailwindMerge::Merger.new
>
> — [github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b45428518198137…](https://github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b454285181981376dbef2e90/benchmark/benchmark.rb)

> tw_merge = "0.1.22"
>
> — [github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b45428518198137…](https://github.com/abuisman/tail_merge/blob/0416f8ca1edd27c6b454285181981376dbef2e90/ext/tail_merge/Cargo.toml)

> @merger = TailwindMerge::Merger.new
>
> — [github.com/gjtorikian/tailwind_merge/blob/3ade8c698125f1dd81a30a05a…](https://github.com/gjtorikian/tailwind_merge/blob/3ade8c698125f1dd81a30a05af4419aeb637ee0c/README.md)

> Expensive computations happen upfront so that `merge` calls without a cache hit stay fast.
>
> — [github.com/gjtorikian/tailwind_merge/blob/3ade8c698125f1dd81a30a05a…](https://github.com/gjtorikian/tailwind_merge/blob/3ade8c698125f1dd81a30a05af4419aeb637ee0c/README.md)

</details>

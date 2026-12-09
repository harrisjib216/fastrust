# rsonpath (rq, SIMD streaming JSONPath engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON querying (jq filters and JSONPath)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Streaming JSONPath engine that uses SIMD to skip irrelevant parts of a document; claims up to 40x over jq, but that figure has no published setup.

| | |
|---|---|
| **Beats** | jq for command-line filtering; the README chart compares only against the project's own no-SIMD reference engine |
| **Claimed result** | Project book: "up to 40x faster than jq" even on queries adversarial to rq, with jq taking over a second on a 20 MB file. Memory: jq can use upwards of 6.5x the document size in heap, peaking at 150 MB on a 22 MB file, where rq uses 12 KB on the same file and query. |
| **Workload** | Unspecified JSONPath filtering queries over 20 to 22 MB JSON files, run through the rq CLI and jq |
| **Metric** | time and peak heap memory |
| **Last commit** | 2026-08-21 |
| **Platforms** | Tier 1 Rust targets; SIMD on x86, x86_64 and aarch64, with a no-SIMD build elsewhere |
| **Install** | cargo install rsonpath (the rq CLI), or cargo add rsonpath-lib |
| **Links** | [repository](https://github.com/rsonquery/rsonpath) · [documentation](https://docs.rs/rsonpath-lib) · [benchmark](https://github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514923ba047/book/src/intro/about-rsonpath.md) |

## Verdict

The only number against the default is a footnote in the project's book: rq can be up to 40x faster than jq, which takes over a second on a 20 MB file, and uses 12 KB of heap where jq peaks at 150 MB on a 22 MB file. No query, file, hardware or versions are given. The README throughput chart compares SIMD rsonpath with its own no-SIMD engine, the ASPLOS '24 paper compares it with JSONSki and JsonSurfer, and the benchmark crate runs jsonpath-rust and serde_json_path without publishing any results.

**Why tier D:** First-party and directional: one footnote with no benchmark setup. The benchmark crate is public, but no results against jq or the Rust JSONPath crates are published.

## Use it when

- Filtering large or streamed JSON (files that don't fit in memory, or a socket) with JSONPath, where jq's memory use is the problem
- Extracting a few values from big documents in a Rust program without parsing the whole thing into serde_json::Value

## Skip it when

- You need to reshape or compute over JSON; rq only selects, like grep for JSON, while jq is a full transformation language
- The whole document will be parsed into a DOM anyway; the book itself recommends serde_json_path or a similar crate then
- Queries need filters, multi-selector segments or negative indices: only a subset of JSONPath (root, name, wildcard, index, forward slices; child and descendant segments) is supported
- Inputs use Unicode escape sequences in keys, which the book lists as a known gap

## How it is fast

rq never builds a DOM. A SIMD classifier tags quotes, brackets, colons and commas in blocks of input, and the query is compiled to a depth-stack automaton that consumes those structural events. Where the automaton doesn't care about a subtree it fast-forwards over it, and a query starting with a descendant selector (..key) becomes a SIMD search for the key, which the book says made one real query over ten times faster than its child-selector form.

## What it costs

- Supports only a subset of JSONPath; the book calls the query language support incomplete
- Performance depends heavily on query shape: wildcards and non-descendant first selectors are slower, and the book has a chapter on rewriting queries for speed

## Problems with the evidence

- The 40x and 150 MB vs 12 KB figures are a footnote with no query, input file, hardware or jq version
- The README chart (logarithmic MB/s) is against the project's own no-SIMD reference engine, not jq or another crate
- The ASPLOS '24 paper's measurements (rustc 1.67.1, Intel and AMD servers) compare against JSONSki (C++) and JsonSurfer (Java) only, and its numbers are in figures
- The benchmark crate depends on jsonpath-rust and serde_json_path, but no results for them are published

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> [^jq-speed-note]: Even on queries adversarial to `rq` it can be up to $40 \times$ faster than `jq`, which takes over a second to process a $20$ MB file.
>
> — [github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514…](https://github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514923ba047/book/src/intro/about-rsonpath.md)

> [^jq-memory-note]: `jq` can consume upwards of $6.5 \times$ the size of the JSON document in heap memory. On a $22$ MB file it reaches a peak of $150$ MB. On the same file and query `rq` uses $12$ KB -- a miniscule fraction of the file size.
>
> — [github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514…](https://github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514923ba047/book/src/intro/about-rsonpath.md)

> If one could describe `jq` as a "`sed` or `awk` for JSON", then `rq` would be a "`grep` for JSON".
>
> — [github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514…](https://github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514923ba047/book/src/intro/about-rsonpath.md)

> Performance gains of `rsonpath` are nullified then, since there is no benefit of a rapid, low memory query processor if the full document gets parsed later anyway.
>
> — [github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514…](https://github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514923ba047/book/src/intro/about-rsonpath.md)

> Benchmarks of `rsonpath` against a reference no-SIMD engine on the [Pison dataset](https://github.com/AutomataLab/Pison). **NOTE: Scale is logarithmic!**
>
> — [github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514…](https://github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514923ba047/README.md)

> The rewritten query is over ten times faster than the original, so an order of magnitude.
>
> — [github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514…](https://github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514923ba047/book/src/user/query-optimization.md)

> jsonpath-rust = "1.0.4"
>
> — [github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514…](https://github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514923ba047/crates/rsonpath-benchmarks/Cargo.toml)

> SIMD is available on x86 and ARM (64-bit) platforms.
>
> — [github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514…](https://github.com/rsonquery/rsonpath/blob/b96122e4800c45164d767b514a810514923ba047/README.md)

</details>

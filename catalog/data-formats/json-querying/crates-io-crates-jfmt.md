# jfmt (streaming JSON pretty-printer/compactor CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON querying (jq filters and JSONPath)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Streaming JSON formatter whose author's rough single runs have it 3.5x faster than jq '.' on 25 MB, because it formats tokens without building a document.

| | |
|---|---|
| **Beats** | jq '.' (C), Python's json.tool and Perl's json_pp used as formatters |
| **Claimed result** | ~25MB file: jfmt 355.21ms vs jq '.' 1,233.33ms (3.5x), json.tool 770.69ms (2.2x), json_pp 27,413.33ms (77x); small file: 137us vs jq 1,050us (7.7x); 'about 3-4 times faster than jq in the worst case' |
| **Workload** | Pretty-print a ~25 MB JSON file and a small compact JSON example read from stdin |
| **Metric** | Wall-clock time minus cat's time (single runs) |
| **Measured** | 2020-02 |
| **Platforms** | Any Rust target |
| **Install** | cargo install jfmt |
| **Links** | [documentation](https://docs.rs/crate/jfmt/1.2.1) · [benchmark](https://static.crates.io/readmes/jfmt/jfmt-1.2.1.html) |

## Verdict

The author's own heading says 'THESE ARE NOT REAL BENCHMARKS'. The numbers are single `time cat file | tool` runs with cat's time subtracted. On a ~25 MB file jfmt took 355.21 ms against 1,233.33 ms for jq '.' (3.5x) and 770.69 ms for json.tool (2.2x); on a tiny file 7.7x over jq is mostly process startup. jfmt transcodes the token stream with serde-transcode and never builds a document, while jq parses into its value tree, which is why the README says it is faster 'mostly because it simply does less'. The jq version is not given (2020-era jq 1.6), and no hardware is stated. The crate's repository no longer exists.

**Why tier D:** Single first-party `time` runs the author calls rough, no hardware or versions.

## Use it when

- You only reformat JSON (pretty or compact) in shell pipelines and jq's startup or parse cost shows

## Skip it when

- You need any filtering or transformation: use jq or jaq
- You want a maintained tool

## How it is fast

serde-transcode pipes serde_json's deserializer straight into a pretty or compact serializer, so tokens are re-emitted as they are parsed with no DOM, no number conversion and no query engine.

## What it costs

- No query language; formatting only

## Problems with the evidence

- Author explicitly says the comparisons are not real benchmarks
- Single runs, jq version and hardware not stated
- Small-file gaps are process startup

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> jfmt is also about 3-4 times faster than jq in the worst case, mostly because it simply does less.
>
> — [static.crates.io/readmes/jfmt/jfmt-1.2.1.html](https://static.crates.io/readmes/jfmt/jfmt-1.2.1.html)

> THESE ARE NOT REAL BENCHMARKS, I KNOW THESE AREN'T LEGITIMATE COMPARISONS.
>
> — [static.crates.io/readmes/jfmt/jfmt-1.2.1.html](https://static.crates.io/readmes/jfmt/jfmt-1.2.1.html)

> jfmt 371.88ms 355.21ms N/A json.tool 787.36ms 770.69ms 2.2x jq '.' 1,250ms 1,233.33ms 3.5x json_pp 27,430ms 27,413.33ms 77x
>
> — [static.crates.io/readmes/jfmt/jfmt-1.2.1.html](https://static.crates.io/readmes/jfmt/jfmt-1.2.1.html)

> jfmt 837us 137us N/A jq 1,750us 1,050us 7.7x
>
> — [static.crates.io/readmes/jfmt/jfmt-1.2.1.html](https://static.crates.io/readmes/jfmt/jfmt-1.2.1.html)

> serde-transcode = "1.1.1"
>
> — [docs.rs/crate/jfmt/1.2.1/source/Cargo.toml.orig](https://docs.rs/crate/jfmt/1.2.1/source/Cargo.toml.orig)

</details>

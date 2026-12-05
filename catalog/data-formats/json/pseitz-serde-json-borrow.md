# serde_json_borrow (borrowed JSON Value)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A serde_json::Value replacement that borrows strings from the input and stores objects as vectors, parsing NDJSON 1.16x-2.48x faster than serde_json::Value.

| | |
|---|---|
| **Beats** | serde_json::from_str into serde_json::Value with default features (BTreeMap objects, owned Strings) |
| **Claimed result** | Parse throughput, serde_json::Value vs serde_json_borrow::OwnedValue: simple_json 297.30 MB/s vs 552.02 MB/s; hdfs 688.77 MB/s vs 1.1158 GB/s; hdfs_with_array 468.18 MB/s vs 813.81 MB/s; wiki 1.3004 GB/s vs 1.5089 GB/s; gh-archive 451.29 MB/s vs 1.1181 GB/s; key access on a parsed value: 8.9616 vs 30.654 GB/s (simple_json) and 15.686 vs 35.535 GB/s (gh-archive). Ratios 1.16x (wiki) to 2.48x (gh-archive) for parsing (derived from page data) |
| **Workload** | Parse NDJSON files line by line into an untyped DOM (each line read into a String first, in both cases): flat objects of a few keys (simple_json, 88 KB), log records (hdfs, with and without arrays), records with a large text body (wiki), and nested GitHub archive events (gh-archive, 2.4 MB); optionally reading one to a dozen keys from each parsed value. simd-json 0.13's borrowed value is in the same table. |
| **Metric** | throughput |
| **Hardware** | AMD Ryzen 7 9800X3D |
| **OS** | Manjaro Linux, kernel 6.14.6 |
| **Toolchain** | cargo bench with the default bench profile (no LTO, no target-cpu flag), binggan 0.14 with cache and branch-predictor trashing between runs; rustc version not stated |
| **Measured** | 2025-06-15 |
| **Last commit** | 2026-02-21 |
| **Platforms** | Any Rust target (pure Rust on top of serde_json) |
| **Install** | cargo add serde_json_borrow |
| **Links** | [repository](https://github.com/PSeitz/serde_json_borrow) · [documentation](https://docs.rs/serde_json_borrow) · [benchmark](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md) |

## Verdict

The README's run parses five NDJSON files 1.16x to 2.48x faster than serde_json::Value (derived from page data), against serde_json with its default features, which is the fair baseline. The README's own 'up to 2x' undersells the GitHub-archive case. The win is confined to untyped parsing: it is the same serde_json parser writing into a cheaper tree, and it was not compared with deserializing into structs.

**Why tier A:** First-party, but the binggan benchmark and its input files are in the repository and run with cargo bench, and the README states the CPU and kernel; the rustc version is not stated.

## Use it when

- Processing NDJSON or log lines where the parsed value is short-lived and you read a few fields from each record
- Code that already works with serde_json::Value and can't define structs for the input
- Object-heavy, string-heavy documents such as GitHub events or log records, where the measured gap was largest

## Skip it when

- The schema is known: deserializing straight into structs with serde_json avoids building any tree, and there is no published comparison with that
- Large objects looked up by key many times: objects are vectors, so each lookup is a linear scan
- You need to mutate the parsed value or keep it beyond the input buffer: OwnedValue is immutable, and the borrowed Value must not outlive its input
- Documents dominated by long text with few keys, such as the wiki file, where the gain was 1.16x (derived from page data)

## How it is fast

It runs serde_json's own parser but deserializes into a Value<'ctx> whose strings borrow from the input (Cow<str>, allocating only when a string contains escapes) and whose objects are a Vec of key-value pairs instead of a BTreeMap. That removes an allocation per string and the tree inserts per key; OwnedValue keeps the input String alive alongside the value so no lifetime leaks out.

## What it costs

- Its own Value type: code written against serde_json::Value's API needs porting, or a conversion back to serde_json::Value
- Without the default cowkeys feature, object keys containing escape sequences aren't supported; with it, parsing is a little slower
- OwnedValue uses unsafe code to extend the borrowed value's lifetime to the String it owns

## Problems with the evidence

- First-party numbers on one machine; no independent benchmark includes the crate
- The table was produced with version 0.8.0 in June 2025; 0.9.0 and the February 2026 commits changed the Value API but the README numbers were not rerun
- No Cargo.lock is committed, so the serde_json version measured is whatever 1.0.x resolved on the run date
- Each iteration also reads the file through BufReader::lines, allocating a String per line on both sides, which narrows the measured gap compared with parsing from memory
- The simd-json column uses simd-json 0.13 from the dev-dependencies, so it says little about current simd-json

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-05</summary>

> Up to 2x faster JSON parsing for NDJSON (Newline Delimited JSON format) type use cases.
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> Benchmarks are done on a AMD Ryzen 7 9800X3D on 6.14.6-2-MANJARO.
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> simple_json serde_json                                           Avg: 297.30 MB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> serde_json_borrow::OwnedValue                        Avg: 552.02 MB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> hdfs serde_json                                           Avg: 688.77 MB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> serde_json_borrow::OwnedValue                        Avg: 1.1158 GB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> hdfs_with_array serde_json                                           Avg: 468.18 MB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> serde_json_borrow::OwnedValue                        Avg: 813.81 MB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> wiki serde_json                                           Avg: 1.3004 GB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> serde_json_borrow::OwnedValue                        Avg: 1.5089 GB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> gh-archive serde_json                                           Avg: 451.29 MB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> serde_json_borrow::OwnedValue                        Avg: 1.1181 GB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> serde_json access               Avg: 8.9616 GB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> serde_json_borrow access        Avg: 30.654 GB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> serde_json access               Avg: 15.686 GB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> serde_json_borrow access        Avg: 35.535 GB/s
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> Without the `cowkeys` feature flag `&str` is used, which does not allow any JSON escaping characters in keys.
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/README.md)

> let json: serde_json::Value = serde_json::from_str(&line).unwrap();
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/benches/bench.rs)

> let json: OwnedValue = OwnedValue::parse_from(line).unwrap();
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/benches/bench.rs)

> BufReader::new(File::open(file).unwrap())         .lines()
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/benches/bench.rs)

> let value: Value = serde_json::from_str(&json_str)?;
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/src/ownedvalue.rs)

> # Uses Cow<str> instead of &str. This enables support for escaped data in keys. # But it costs some deserialization performance. cowkeys = []
>
> — [github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aa…](https://github.com/PSeitz/serde_json_borrow/blob/95e24be7fdf845e397d5a4e8aaaee84fd462c948/Cargo.toml)

</details>

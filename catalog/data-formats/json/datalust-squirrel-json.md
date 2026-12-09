# squirrel-json (Seq's sparse vectorized JSON scanner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (AVX2 and Neon intrinsics)` · `MIT OR Apache-2.0` · 🟡 stale

> Seq's SIMD scanner for minified JSON maps that turns a document into a tape of offsets; doubled one query's throughput over serde_json in Seq's own engine.

| | |
|---|---|
| **Beats** | serde_json (with simd_json alongside) as the document deserializer in Seq's Flare query engine |
| **Claimed result** | Flare queries over a store of just over 1.3 million events (just shy of 500MB), i9 9900K, Windows: query 1 serde_json 173.54 MB/s, simd_json 247.51 MB/s, squirrel-json 349.86 MB/s; query 2 442.50, 530.57 and 602.64 MB/s. The post states 29% and 11% over simd_json and 51% and 26% over serde_json; in throughput that is about 2.0x and 1.36x over serde_json (ratios derived from page data) |
| **Workload** | Seq Flare queries (select Message from stream where Elapsed > 200, and a match() on Message) that deserialize each stored JSON event to evaluate predicates and project a column |
| **Metric** | query throughput (MB/s of documents evaluated) |
| **Hardware** | Intel Core i9-9900K |
| **OS** | Windows |
| **Toolchain** | Release, opt-level = 3, lto = "fat", target-cpu = native, mimalloc |
| **Measured** | 2020-09 |
| **Last commit** | 2024-07-24 |
| **Platforms** | x86 with AVX2 and ARM with Neon; a slower fallback parser elsewhere |
| **Install** | Git dependency only (not on crates.io; Cargo.toml version 0.0.0) |
| **Links** | [repository](https://github.com/datalust/squirrel-json) · [documentation](https://datalust.co/blog/deserializing-json-really-fast) · [benchmark](https://datalust.co/blog/deserializing-json-really-fast) |

## Verdict

Measured end to end in Flare, Seq's storage engine, squirrel-json raised query throughput from 173.54 to 349.86 MB/s on one query and from 442.50 to 602.64 MB/s on another over serde_json, and beat simd_json by 29% and 11%. The gain is real but narrow by design: the authors say it only applies to sparse reads of pre-validated, minified JSON maps and that it is not faster than simd_json in general. The query harness is Seq's own and not public, and the crate was never published to crates.io.

**Why tier C:** First-party; CPU, OS and build flags are stated, but the benchmark runs inside Seq's closed query engine, so it can't be reproduced.

## Use it when

- You store pre-validated, minified JSON objects and queries read only a few fields of each
- You can take a git dependency on code that leans heavily on unsafe and SIMD intrinsics

## Skip it when

- General JSON parsing, arbitrary documents or untrusted input you need validated: use serde_json or simd_json
- You need a published, versioned crate

## How it is fast

It does less work than a full parser: AVX2 (or Neon) shuffles classify structural characters 32 bytes at a time, and the scanner jumps between them to build a flat tape of offsets. Values are only fully parsed if a query asks for them, and it trusts its input to be valid, minified JSON maps instead of validating structure.

## What it costs

- No validation of JSON structure; only minified maps are supported
- A lot of unsafe code, fuzzed with AFL against serde_json

## Problems with the evidence

- Measured inside Seq's closed-source query engine; only two queries reported
- The authors say it is not faster than simd_json in general, only in Flare's sparse-read workload
- Results are only guaranteed sensible for valid JSON; it is UB-free on bad input but may return garbage
- The post's 51% and 26% are reductions in query time, not throughput gains

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> It's not a general-purpose JSON deserializer like serde_json or simd_json. The upside of those tradeoffs are that it improves our query throughput by about 20% compared to simd_json:
>
> — [datalust.co/blog/deserializing-json-really-fast](https://datalust.co/blog/deserializing-json-really-fast)

> Using target-cpu = native to target my i9 9900K CPU
>
> — [datalust.co/blog/deserializing-json-really-fast](https://datalust.co/blog/deserializing-json-really-fast)

> The store we're going to benchmark is on Windows, has just over 1.3 million events, and is just shy of 500MB on disk:
>
> — [datalust.co/blog/deserializing-json-really-fast](https://datalust.co/blog/deserializing-json-really-fast)

> As a baseline, with serde_json the query engine evaluates 173.54 MB/s for the first case, and 442.50 MB/s for the second.
>
> — [datalust.co/blog/deserializing-json-really-fast](https://datalust.co/blog/deserializing-json-really-fast)

> 247.51 MB/s
>
> — [datalust.co/blog/deserializing-json-really-fast](https://datalust.co/blog/deserializing-json-really-fast)

> 530.57 MB/s
>
> — [datalust.co/blog/deserializing-json-really-fast](https://datalust.co/blog/deserializing-json-really-fast)

> 349.86 MB/s
>
> — [datalust.co/blog/deserializing-json-really-fast](https://datalust.co/blog/deserializing-json-really-fast)

> 602.64 MB/s
>
> — [datalust.co/blog/deserializing-json-really-fast](https://datalust.co/blog/deserializing-json-really-fast)

> Replacing simd_json with squirrel-json improves the query engine throughput by 29% for the first case and 11% for the second. Compared to serde_json, that 51% for the first case and 26% for the second.
>
> — [datalust.co/blog/deserializing-json-really-fast](https://datalust.co/blog/deserializing-json-really-fast)

> we're not trying to suggest squirrel-json is faster than, say, simd_json in general
>
> — [datalust.co/blog/deserializing-json-really-fast](https://datalust.co/blog/deserializing-json-really-fast)

> This library is designed for parsing pre-validated, minified JSON maps. It guarantees UB freedom for any input (including when that input is invalid UTF8), but only guarantees sensical results for valid JSON.
>
> — [github.com/datalust/squirrel-json/blob/7170824d1c6edc5e4881df4ca24c…](https://github.com/datalust/squirrel-json/blob/7170824d1c6edc5e4881df4ca24c1df8a9b9cec4/README.md)

</details>

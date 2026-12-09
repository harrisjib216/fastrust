# scan_json and RJiter (streaming JSON transformation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Streaming JSON parser (RJiter) and callback transformer (scan_json); 2.5x less CPU than a serde_json converter and 14x less than boto3, but similar wall time on an I/O-bound run.

| | |
|---|---|
| **Beats** | The same DynamoDB-format conversion written in Rust with serde_json (preserve_order) into in-memory values; and a Python converter using boto3.dynamodb |
| **Claimed result** | Converting the Yelp review file (about 7 million records) to DynamoDB JSON, user CPU / elapsed: boto3 188.53 s / 196.11 s; serde_json Rust 37.66 s / 82.06 s; scan_json 11.87 s / 83.95 s. Back from DynamoDB JSON: serde_json 40.09 s / 86.1 s; scan_json 18.95 s / 75.93 s. Peak RSS 2784 KB (scan_json) vs 3084 KB (serde_json) vs 33116 KB (boto3). Over all five files user CPU totals 54.45 s (scan_json), 134.34 s (serde_json) and 748.69 s (boto3), with elapsed 275.64 s, 287.11 s and 774.41 s (derived from page data). The README says scan_json is 12 times faster than the Python boto version. |
| **Workload** | Round-trip conversion of the Yelp academic dataset (five JSON Lines files, 10,169,368 records) between plain JSON and DynamoDB's typed JSON format, reading and writing files |
| **Metric** | user CPU time, elapsed time (s) and peak RSS from GNU time, one run per file |
| **Hardware** | AWS c6i.large |
| **Toolchain** | cargo --release builds (rustc version not stated) |
| **Measured** | 2025-12 |
| **Last commit** | 2026-05-08 |
| **Platforms** | Any Rust target with std; the APIs are designed for no_std, but the jiter dependency still requires std |
| **Install** | cargo add scan_json (or cargo add rjiter) |
| **Links** | [repository](https://github.com/olpa/streaming_json) · [documentation](https://docs.rs/scan_json) · [benchmark](https://github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371e568920ac/benchmarks/dynamodb/README.md) |

## Verdict

The headline "12 times faster than the Python boto version" holds for CPU time, but against the serde_json Rust version the streaming converter used about 2.5x less user CPU while wall time was nearly identical, because the runs on a c6i.large were I/O-bound. It wins on CPU and memory, not on elapsed time, against the Rust default.

**Why tier C:** First-party. The benchmark scripts, the GNU time logs and the parsed statistics are committed, and the instance type and dataset are named, but there is one run per file and no rustc version.

## Use it when

- You transform very large JSON or JSON Lines files and CPU or memory is the constraint, not disk
- You need to process JSON that does not fit in memory, or start acting on it before it has fully arrived

## Skip it when

- Your job is I/O-bound, where the elapsed time matched a plain serde_json converter
- You need random access to the parsed document or typed deserialization; serde_json is simpler

## How it is fast

Parses through a small fixed buffer refilled from the reader and fires callbacks on matched keys as tokens stream past, so records are never materialized as serde_json::Value maps and memory stays constant; jiter underneath is a fast scanner.

## What it costs

- Callback-based, streaming code is more involved than deserializing into structs
- Built on jiter, so number and string handling follow jiter's rules

## Problems with the evidence

- The 12x headline compares with Python and boto3; against the Rust serde_json version the gain is CPU time, not elapsed time
- One run per file on a 2-vCPU instance whose disk dominated elapsed time (scan_json ran at 19-30% CPU on the review file)
- The serde_json converter enables preserve_order (IndexMap-backed objects), which may cost it some speed

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> `scan_json` is the fastest, 12 times faster than the Python boto version.
>
> — [github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371…](https://github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371e568920ac/README.md)

> - AWS instance type: `c6i.large`
>
> — [github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371…](https://github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371e568920ac/benchmarks/dynamodb/README.md)

> - `ddb_convert_rust`: reimplementation of the DynamoDB example in Rust using `json_serde`, mapping JSON records to memory dictionaries, and transforming dictionaries between formats
>
> — [github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371…](https://github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371e568920ac/benchmarks/dynamodb/README.md)

>     6990280 original-normal/yelp_academic_dataset_review.json
>
> — [github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371…](https://github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371e568920ac/benchmarks/dynamodb/README.md)

>   10169368 total
>
> — [github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371…](https://github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371e568920ac/benchmarks/dynamodb/README.md)

> { "id": { "tool": "py-boto", "file": "review.json", "mode": "to-ddb" },     "user": 188.53, "system": 4.88, "elapsed": 196.11, "cpu_percent": 98,     "maxresident_kb": 33116,
>
> — [github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371…](https://github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371e568920ac/benchmarks/dynamodb/transcript/stats.json)

> { "id": { "tool": "rust", "file": "review.json", "mode": "to-ddb" },     "user": 37.66, "system": 4.21, "elapsed": 82.06, "cpu_percent": 51,     "maxresident_kb": 3084,
>
> — [github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371…](https://github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371e568920ac/benchmarks/dynamodb/transcript/stats.json)

> { "id": { "tool": "rust", "file": "review.json", "mode": "from-ddb" },     "user": 40.09, "system": 4.33, "elapsed": 86.1,
>
> — [github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371…](https://github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371e568920ac/benchmarks/dynamodb/transcript/stats.json)

> { "id": { "tool": "scan-json", "file": "review.json", "mode": "to-ddb" },     "user": 11.87, "system": 4.08, "elapsed": 83.95, "cpu_percent": 19,     "maxresident_kb": 2784,
>
> — [github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371…](https://github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371e568920ac/benchmarks/dynamodb/transcript/stats.json)

> { "id": { "tool": "scan-json", "file": "review.json", "mode": "from-ddb" },     "user": 18.95, "system": 3.98, "elapsed": 75.93, "cpu_percent": 30,
>
> — [github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371…](https://github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371e568920ac/benchmarks/dynamodb/transcript/stats.json)

> serde_json = { version = "1.0", features = ["preserve_order"] }
>
> — [github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371…](https://github.com/olpa/streaming_json/blob/bb666e68d9b747ff184c2980b995371e568920ac/benchmarks/dynamodb/ddb_convert_rust/Cargo.toml)

</details>

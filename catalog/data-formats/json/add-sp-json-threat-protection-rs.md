# json-threat-protection (JSON limit validator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Checks a JSON payload against depth, length, size and duplicate-key limits without parsing it into a value; its README measures it 1.46x to 2.14x faster than serde_json::Value plus a tree walk.

| | |
|---|---|
| **Beats** | serde_json 1.0 parsing into serde_json::Value (with the arbitrary_precision feature) and then walking the tree to check depth, lengths, entry counts and duplicate keys |
| **Claimed result** | Validation time, serde_json + validation vs json-threat-protection: kernel_stargazers.json (1.2M) 12.996 ms vs 8.8530 ms, 1.46x; kernel_stargazers_small.json (568K) 5.8825 ms vs 3.7504 ms, 1.56x; kernel_commits.json (4.6M) 45.059 ms vs 29.682 ms, 1.51x; tokio_issues.json (5.1M) 61.935 ms vs 33.959 ms, 1.82x; tokio_forks.json (6.1M) 90.984 ms vs 45.686 ms, 1.99x; tokio_workflow_runs.json (15M) 221.89 ms vs 103.65 ms, 2.14x |
| **Workload** | benches/memory.rs reads one JSON file named by JSON_FILE and times, with Criterion, (a) serde_json::from_str into a serde_json::Value followed by a recursive walk that checks depth, duplicate keys (a new HashSet per object), string lengths and entry counts, against (b) json_threat_protection::from_str(...).validate(), which lexes the text once and checks the same limits without building a value. Six files: GitHub API responses for torvalds/linux stargazers and commits and tokio-rs/tokio issues, forks and workflow runs, 568 KB to 15 MB. |
| **Metric** | time |
| **Toolchain** | cargo bench (Criterion 0.5); rustc version not stated |
| **Measured** | 2024-07 |
| **Last commit** | 2024-07-22 |
| **Platforms** | Any target with std; the only dependency is thiserror |
| **Install** | cargo add json-threat-protection |
| **Links** | [repository](https://github.com/ADD-SP/json-threat-protection.rs) · [documentation](https://docs.rs/json-threat-protection) · [benchmark](https://github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf21161913e8f2e5580e92ab/README.md) |

## Verdict

The README's table has the validator 1.46x to 2.14x faster than serde_json plus a tree walk on six GitHub API dumps, and since it never builds a value a win is expected. But the baseline is not what a Rust service would write to only check limits: it builds a full serde_json::Value with arbitrary_precision on (numbers kept as strings), allocates a HashSet per object, and is not compared with streaming through serde without a tree (IgnoredAny or a custom visitor); the README itself says the comparison 'is not fair' and is 'just for reference'.

**Why tier C:** First-party; the Criterion bench is in the repository and runs on any JSON file, but the data files, CPU, OS and rustc version are not stated.

## Use it when

- A gateway or sidecar must reject oversized or deeply nested JSON before it reaches the service that parses it
- You want configurable limits (depth, string length, array and object entries, key length, duplicate keys) in one pass with no dependencies

## Skip it when

- You are going to deserialize the payload anyway: validating first adds a second pass over the bytes
- You only need a depth limit: serde_json already refuses nesting past 128 levels by default

## How it is fast

A hand-written lexer walks the bytes once and keeps only a depth counter, per-container entry counts and, when duplicates are disallowed, the keys of the current object; no Value tree, strings or numbers are allocated, so the cost that grows with document size in the baseline (allocating and freeing the tree) is gone.

## What it costs

- It only says yes or no; you get no parsed value, so a payload that passes is lexed again by your real parser
- Version 0.1.1, unchanged since 2024; fuzzed with cargo-fuzz, but with a small user base

## Problems with the evidence

- The baseline enables serde_json's arbitrary_precision feature, which keeps numbers as strings and slows parsing, and builds a full Value tree; deserializing to serde::de::IgnoredAny, the usual way to check syntax without a value, is not measured
- The README calls its own comparison not fair, 'just for reference', because serde_json is a parser and this crate is not
- No hardware, OS or rustc version is given, and the JSON files are excluded from the crate and not described beyond their source
- Numbers are from July 2024 against serde_json 1.0.120

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> | kernel_stargazers.json        | 1.2M | 12.996 ms               | 8.8530 ms              | 1.46x      |
>
> — [github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf…](https://github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf21161913e8f2e5580e92ab/README.md)

> | kernel_stargazers_small.json  | 568K | 5.8825 ms               | 3.7504 ms              | 1.56x      |
>
> — [github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf…](https://github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf21161913e8f2e5580e92ab/README.md)

> | kernel_commits.json           | 4.6M | 45.059 ms               | 29.682 ms              | 1.51x      |
>
> — [github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf…](https://github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf21161913e8f2e5580e92ab/README.md)

> | tokio_issues.json             | 5.1M | 61.935 ms               | 33.959 ms              | 1.82x      |
>
> — [github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf…](https://github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf21161913e8f2e5580e92ab/README.md)

> | tokio_forks.json              | 6.1M | 90.984 ms               | 45.686 ms              | 1.99x      |
>
> — [github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf…](https://github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf21161913e8f2e5580e92ab/README.md)

> | tokio_workflow_runs.json      | 15M  | 221.89 ms               | 103.65 ms              | 2.14x      |
>
> — [github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf…](https://github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf21161913e8f2e5580e92ab/README.md)

> *Note: Comparing with `serde_json + Validation` is not fair* *as the `serde_json` crate is a parser but the `json-threat-protection` crate is not.* *The comparison is just for reference.*
>
> — [github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf…](https://github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf21161913e8f2e5580e92ab/README.md)

> because it never store the deserialized JSON Value in memory, which reduce the cost on memory allocation and deallocation.
>
> — [github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf…](https://github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf21161913e8f2e5580e92ab/README.md)

> let v: serde_json::Value = serde_json::from_str(content).unwrap();
>
> — [github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf…](https://github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf21161913e8f2e5580e92ab/benches/memory.rs)

> let mut keys = std::collections::HashSet::with_capacity(8);
>
> — [github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf…](https://github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf21161913e8f2e5580e92ab/benches/memory.rs)

> serde_json = { version = "1.0.120", features = ["std", "arbitrary_precision"] }
>
> — [github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf…](https://github.com/ADD-SP/json-threat-protection.rs/blob/2f508d3a271f5033cf21161913e8f2e5580e92ab/Cargo.toml)

</details>

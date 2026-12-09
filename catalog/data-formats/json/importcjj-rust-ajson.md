# ajson (path queries over raw JSON text)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A Rust port of gjson that reads values by path straight from JSON text; 11x faster than serde_json in a benchmark that re-parses per lookup, about 2x otherwise.

| | |
|---|---|
| **Beats** | serde_json parsing into serde_json::Value (json-rust also measured) |
| **Claimed result** | Five path lookups on a 1 KB document: 2.0865 µs for ajson vs 23.076 µs for serde_json and 12.289 µs for json-rust, each of which re-parses the document per lookup. |
| **Workload** | Look up four scalar paths and one filtered array query (widget.menu.#(sub_item>7)#.title) in a small widget JSON document; the serde_json and json-rust versions parse the document into a DOM before each lookup. |
| **Metric** | time per iteration (criterion) |
| **Measured** | 2022-08 |
| **Last commit** | 2022-08-31 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add ajson |
| **Links** | [repository](https://github.com/importcjj/rust-ajson) · [documentation](https://docs.rs/ajson) · [benchmark](https://github.com/importcjj/rust-ajson/blob/9c60f2d195ea806cee15e336e666814e9ec3d563/README.md) |

## Verdict

The 11x over serde_json (2.0865 vs 23.076 µs) comes from a benchmark that re-parses the whole document into a serde_json::Value for each of its five lookups; parsing once and indexing five times would cost about a fifth of that, leaving ajson roughly 2x ahead (derived from page data). The numbers are from August 2022 and the crate has not been released since.

**Why tier C:** First-party criterion output with the benchmark code in the repository, but no hardware, OS or toolchain, and the numbers are four years old.

## Use it when

- Pulling a few fields out of large or many JSON documents that you would otherwise parse whole

## Skip it when

- You read most of the document or read it more than a few times: parse it once with serde_json or a typed serde struct
- You need a maintained dependency: the last release was in 2022

## How it is fast

It scans the raw bytes for the requested path and skips over values it doesn't need without building them, so a lookup touches only part of the document and allocates nothing for the rest.

## What it costs

- Each query rescans the input, so many queries on one document cost more than one parse
- A gjson-style path syntax instead of serde types

## Problems with the evidence

- The serde_json and json-rust benchmarks re-parse the document for each of five lookups
- No hardware, OS or Rust version given; numbers from 2022
- The typed serde-derive benchmark in the same file isn't reported in the README

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> ajson benchmark         time:   [2.0816 us 2.0865 us 2.0917 us]
>
> — [github.com/importcjj/rust-ajson/blob/9c60f2d195ea806cee15e336e66681…](https://github.com/importcjj/rust-ajson/blob/9c60f2d195ea806cee15e336e666814e9ec3d563/README.md)

> serde_json benchmark    time:   [23.033 us 23.076 us 23.119 us]
>
> — [github.com/importcjj/rust-ajson/blob/9c60f2d195ea806cee15e336e66681…](https://github.com/importcjj/rust-ajson/blob/9c60f2d195ea806cee15e336e666814e9ec3d563/README.md)

> json-rust benchmark     time:   [12.225 us 12.289 us 12.381 us]
>
> — [github.com/importcjj/rust-ajson/blob/9c60f2d195ea806cee15e336e66681…](https://github.com/importcjj/rust-ajson/blob/9c60f2d195ea806cee15e336e666814e9ec3d563/README.md)

> let a = &serde_json::from_str::<Value>(json).unwrap();     black_box(a["widget"]["window"]["name"].as_str().unwrap());     let b = &serde_json::from_str::<Value>(json).unwrap();
>
> — [github.com/importcjj/rust-ajson/blob/9c60f2d195ea806cee15e336e66681…](https://github.com/importcjj/rust-ajson/blob/9c60f2d195ea806cee15e336e666814e9ec3d563/benches/ajson_benchmark.rs)

> ajson::get(json, "widget.menu.#(sub_item>7)#.title")
>
> — [github.com/importcjj/rust-ajson/blob/9c60f2d195ea806cee15e336e66681…](https://github.com/importcjj/rust-ajson/blob/9c60f2d195ea806cee15e336e666814e9ec3d563/benches/ajson_benchmark.rs)

</details>

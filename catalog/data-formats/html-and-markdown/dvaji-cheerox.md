# cheerox (@dvaji/cheerox: Cheerio 0.22.0 API on html5ever/scraper via napi-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A Rust engine behind Cheerio 0.22.0's API: 2-2.8x faster parsing and 1.2-1.4x faster queries than that 2016 release; current Cheerio 1.x was not compared.

| | |
|---|---|
| **Beats** | cheerio 0.22.0 (the 2016 release of the jQuery-style server-side HTML library), not the current cheerio 1.x |
| **Claimed result** | vs cheerio 0.22.0: parse large (2,000 articles) 6.84 ms vs 13.81 ms (2.02x), parse small 2.83x, serialization 14.34 ms vs 34.18 ms (2.38x), parse + queries 1.36x, DOM mutations large 1.18x, warm re-require 1.06x |
| **Workload** | Parsing, querying, extracting text and attributes, mutating and serializing generated article pages and a real-world page |
| **Metric** | median of 5 runs after 3 warm-ups |
| **Hardware** | Windows x64 machine (CPU not stated) |
| **OS** | Windows |
| **Toolchain** | Node v24.18.0; html5ever 0.35 and scraper 0.24 (vendored) via napi-rs |
| **Measured** | 2026-11-08 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Prebuilt napi-rs binaries for macOS, Linux and Windows |
| **Install** | npm install @dvaji/cheerox |
| **Links** | [repository](https://github.com/dvaJi/cheerox) · [documentation](https://www.npmjs.com/package/@dvaji/cheerox) · [benchmark](https://github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0191/docs/BENCHMARK.md) |

## Verdict

The numbers are real: parsing is 2.0x to 2.8x faster, serialization 2.38x, and queries, text extraction and mutations 1.2x to 1.4x, all with output verified against the reference. But the baseline is cheerio 0.22.0, the legacy line cheerox deliberately reimplements. Most projects use cheerio 1.x, which has a different parser stack and was not measured, so the results say nothing about migrating from current Cheerio. Per-node work gains little, because each call still crosses into Rust.

**Why tier C:** First-party; harness committed (npm run bench:legacy) with median of 5 runs and output verification, Node v24.18.0 and date stated, but the CPU is only given as "Windows x64".

## Use it when

- You maintain code pinned to Cheerio 0.22.0 and want a faster drop-in

## Skip it when

- You use cheerio 1.x: this targets the legacy API and was not measured against it

## How it is fast

html5ever parses and scraper's selector engine matches in native code, and serialization renders the tree in Rust, so whole-tree walks no longer run in JS. Mutations are batched to limit per-node boundary crossings.

## What it costs

- A native addon per platform

## Problems with the evidence

- Baseline is a 2016 release
- CPU not stated
- Gains on per-node operations are small

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> `npm run bench:legacy` — cheerox's 0.22.0-compatible facade against the real `cheerio@0.22.0` (installed as `cheerio-legacy-reference`). Windows x64, Node v24.18.0, 2026-11-08. Median of 5 measured runs after 3 warmups
>
> — [github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0…](https://github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0191/docs/BENCHMARK.md)

> | Parse only (small, 20 articles) | 0.214 ms | 0.604 ms | **2.83x faster** | | Parse only (large, 2,000 articles) | 6.84 ms | 13.81 ms | **2.02x faster** | | Parse + queries (large) | 17.99 ms | 24.41 ms | **1.36x faster** |
>
> — [github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0…](https://github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0191/docs/BENCHMARK.md)

> | DOM mutations (large, 2,000 articles) | 52.43 ms | 61.99 ms | **1.18x faster** | | Serialization (large, html+xml+element) | 14.34 ms | 34.18 ms | **2.38x faster** | | Warm root re-require + parse + query | 0.30 ms | 0.32 ms | **1.06x faster** (parity/noise) |
>
> — [github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0…](https://github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0191/docs/BENCHMARK.md)

> cheerox is a nearly drop-in replacement for legacy **Cheerio 0.22.0**
>
> — [github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0…](https://github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0191/README.md)

> html5ever = "0.35"
>
> — [github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0…](https://github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0191/Cargo.toml)

> "license": "MIT"
>
> — [github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0…](https://github.com/dvaJi/cheerox/blob/08004cbb2c335cf4a0ea7b3053f6c50fa3ea0191/package.json)

</details>

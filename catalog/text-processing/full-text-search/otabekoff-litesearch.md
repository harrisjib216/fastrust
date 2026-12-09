# LiteSearch (WebAssembly full-text search, against MiniSearch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Full-text search](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust/WebAssembly port of MiniSearch with the same API and index format; 1.5x-5.5x faster on MiniSearch's own benchmarks, with a 3.3x-3.7x smaller index and a bigger bundle.

| | |
|---|---|
| **Beats** | MiniSearch 7.2.0, the in-memory JavaScript full-text search library behind VitePress local search |
| **Claimed result** | Operations per second in Node 24, MiniSearch vs LiteSearch: addAll of 14k lines 14 vs 50 (3.6×); search("virtute") 134.8k vs 229.1k (1.7×); prefix search("virtu") 33.4k vs 83.7k (2.5×); fuzzy 1 47.2k vs 69.1k (1.5×); AND query 5.0k vs 27.5k (5.5×); VitePress-like typing (10 searches) 351 vs 964 (2.7×) |
| **Workload** | MiniSearch's benchmark suite on the Divina Commedia (14,097 lines, 13,497 terms): indexing, exact, prefix, fuzzy, combined, AND, filtered, ranking and wildcard searches, autoSuggest, loadJSON and serialization; plus VitePress-style search on the Billboard dataset |
| **Metric** | operations per second (tinybench) |
| **Toolchain** | Node.js 24; WebAssembly module built with opt-level = "s" (the README says an opt-level 3 build is somewhat faster) |
| **Last commit** | 2026-12-05 |
| **Platforms** | npm package (WebAssembly, browsers and Node.js) and a Rust crate |
| **Install** | npm install @mohirlab/litesearch (or cargo add litesearch) |
| **Links** | [repository](https://github.com/otabekoff/litesearch) · [documentation](https://docs.rs/litesearch) · [benchmark](https://github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6c6a5c2e2c6/README.md) |

## Verdict

On MiniSearch's own benchmark corpus in Node 24, the Rust engine compiled to WebAssembly was faster at every operation MiniSearch benchmarks: 1.7x-1.8x for exact searches, 1.5x-2.3x for fuzzy ones, 2.5x-3.3x for prefix searches, 3.6x for indexing and 5.5x for multi-term AND, with indexes 3.3x-3.7x smaller in memory. The price is a gzipped bundle about 96 KB larger.

**Why tier C:** First-party tinybench script in the repository (packages/litesearch/bench) on MiniSearch's own corpus, but no CPU, OS or date is stated.

## Use it when

- Client-side or Node search over a few thousand documents where query latency or index memory matters
- VitePress local search, which it can replace through a Vite plugin while reading MiniSearch's index format

## Skip it when

- Bundle size matters more than search speed: 102.1 KB gzipped against MiniSearch's 5.7 KB
- Large sites where the whole index must be downloaded first; the README itself recommends a different design there

## How it is fast

Tokenizing, indexing, BM25+ scoring, prefix and fuzzy matching run in Rust compiled to WebAssembly; documents, queries (as a compact binary plan) and results (as typed arrays) cross through a shared buffer with almost no copying, and searches reuse their buffers. Exact terms go through a hash map, prefix and fuzzy search walk a radix tree with a bounded Levenshtein automaton, and field lengths are stored by column.

## What it costs

- About 96 KB more gzipped JavaScript to download than MiniSearch
- Fixes some MiniSearch bugs on purpose, so a few edge cases behave differently

## Problems with the evidence

- No hardware or date for the numbers
- First-party run of a new port (0.1/0.2, first published December 2026)
- The module is built for size; speed figures may differ with other build settings

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> These are operations per second on MiniSearch's own benchmark corpus (the *Divina Commedia*, 14,097 lines, 13,497 terms), with the npm package in Node 24.
>
> — [github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6…](https://github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6c6a5c2e2c6/README.md)

> | Indexing: `addAll` (14k lines) | 14 | 50 | **3.6×** | | Exact: `search("virtute")` | 134.8k | 229.1k | **1.7×** |
>
> — [github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6…](https://github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6c6a5c2e2c6/README.md)

> | Prefix: `search("virtu", { prefix })` | 33.4k | 83.7k | **2.5×** | | Prefix: `search("a", { prefix })` (huge result) | 219 | 728 | **3.3×** | | Fuzzy: `search("virtute", { fuzzy: 1 })` | 47.2k | 69.1k | **1.5×** |
>
> — [github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6…](https://github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6c6a5c2e2c6/README.md)

> | AND: `"nel mezzo del cammin"` | 5.0k | 27.5k | **5.5×** |
>
> — [github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6…](https://github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6c6a5c2e2c6/README.md)

> | VitePress-like: typing "michael jackson" (10 searches) | 351 | 964 | **2.7×** |
>
> — [github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6…](https://github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6c6a5c2e2c6/README.md)

> | MiniSearch 7.2.0 | 17.2 KB | 5.7 KB | 5.2 KB | | LiteSearch 0.1.0 | 147.4 KB | 102.1 KB | 99.5 KB |
>
> — [github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6…](https://github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6c6a5c2e2c6/README.md)

> Run the comparison yourself in `packages/litesearch`: `npm run bench` and `npm run bench:memory`.
>
> — [github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6…](https://github.com/otabekoff/litesearch/blob/6882ba66d9e8e9445eadf16a9cafd6c6a5c2e2c6/README.md)

</details>

# fuzzrank-wasm (fuzzy command-palette search, Rust fuzzrank crate compiled to 47 KB of WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String similarity and fuzzy matching](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A 47 KB WebAssembly fuzzy matcher for command palettes that its own script times at 94x faster than Fuse.js over 16,000 paths.

| | |
|---|---|
| **Beats** | Fuse.js 7.5.0, the most widely used JavaScript fuzzy-search library, configured with ignoreLocation and threshold 0.4 |
| **Claimed result** | Top-10 search over 16,000 file paths, 8 queries: 3.6 ms total vs Fuse.js 7.5.0 337 ms (94×; 29× to 875× per query) |
| **Workload** | Top-10 fuzzy search for 8 queries over 16,000 Rust source file paths, in Node |
| **Metric** | mean time per search (10 runs after one warm-up), summed over queries |
| **Toolchain** | Node 18+ (version not stated); Fuse.js 7.5.0 |
| **Last commit** | 2026-12-03 |
| **Platforms** | WebAssembly (browsers, Node 18+, Deno, Bun) |
| **Install** | npm install fuzzrank-wasm |
| **Links** | [repository](https://github.com/ashiemugwa1997/portfolio) · [documentation](https://www.npmjs.com/package/fuzzrank-wasm) · [benchmark](https://github.com/ashiemugwa1997/portfolio/blob/b80e8bce73cce2ea489cd6b00d4e12ff06132acd/npm/fuzzrank-wasm/README.md) |

## Verdict

The committed script times the two libraries as each one's docs suggest, over the same corpus and queries, and backs up the README's 3.6 ms against 337 ms in total (94x; 29x to 875x per query). The gap is mostly algorithmic, not language: Fuse.js runs Bitap approximate matching over every item, while fuzzrank requires every query word to match as a subsequence and can discard most items early. Treat it as a comparison of matchers, not of Rust against JavaScript, and note the two rank by different rules.

**Why tier C:** First-party; the comparison script is in the repository, but the README gives no hardware, Node version or run-to-run variance, and the default corpus is the author's local Cargo registry.

## Use it when

- You filter thousands of items per keystroke in a command palette or file picker
- You want word-order-independent matching with highlight positions

## Skip it when

- You need typo tolerance (transposed or wrong letters), which subsequence matching does not give
- Your lists are a few hundred items, where Fuse.js is already fast enough

## How it is fast

A subsequence matcher in Rust: every query word must appear as scattered letters, so most items are rejected after a few byte comparisons, and only survivors are scored. Fuse.js instead runs Bitap edit-distance matching against every item.

## What it costs

- Loading a wasm module and a CSP that allows wasm-unsafe-eval
- Fewer options than Fuse.js (weighted keys, object search)

## Problems with the evidence

- No hardware or Node version stated
- Different matching semantics from Fuse.js, so the ratio mixes algorithm and language
- One-author package inside a portfolio repository

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Top-10 search over 16,000 real file paths in Node, 8 queries: **fuzzrank-wasm 3.6 ms in total, Fuse.js 7.5.0 337 ms: 94× faster** (29× to 875× per query), with the same top results.
>
> — [github.com/ashiemugwa1997/portfolio/blob/b80e8bce73cce2ea489cd6b00d…](https://github.com/ashiemugwa1997/portfolio/blob/b80e8bce73cce2ea489cd6b00d4e12ff06132acd/npm/fuzzrank-wasm/README.md)

> const fuse = new Fuse(lines, { includeScore: true, ignoreLocation: true, threshold: 0.4 })
>
> — [github.com/ashiemugwa1997/portfolio/blob/b80e8bce73cce2ea489cd6b00d…](https://github.com/ashiemugwa1997/portfolio/blob/b80e8bce73cce2ea489cd6b00d4e12ff06132acd/benches/fuse-compare/bench.mjs)

> // Top-10 search with fuzzrank-wasm and Fuse.js over the same list, each used as its docs suggest.
>
> — [github.com/ashiemugwa1997/portfolio/blob/b80e8bce73cce2ea489cd6b00d…](https://github.com/ashiemugwa1997/portfolio/blob/b80e8bce73cce2ea489cd6b00d4e12ff06132acd/benches/fuse-compare/bench.mjs)

> "license": "MIT"
>
> — [github.com/ashiemugwa1997/portfolio/blob/b80e8bce73cce2ea489cd6b00d…](https://github.com/ashiemugwa1997/portfolio/blob/b80e8bce73cce2ea489cd6b00d4e12ff06132acd/npm/fuzzrank-wasm/package.json)

</details>

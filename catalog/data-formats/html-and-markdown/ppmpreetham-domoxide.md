# DOMOxide (HTML sanitizer in Rust/WebAssembly, against DOMPurify on jsdom)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (html5ever, compiled to WebAssembly with wasm-bindgen)` · `Apache-2.0` · 🟢 active

> Rust/html5ever HTML sanitizer in WebAssembly with a DOMPurify-compatible API; ~21-150x faster than DOMPurify, but only against DOMPurify running on jsdom in Node.

| | |
|---|---|
| **Beats** | DOMPurify (cure53), the standard JavaScript HTML sanitizer; benchmarked in Node on a jsdom window |
| **Claimed result** | DOMPurify (on jsdom) vs DOMOxide per sanitize: tiny-xss 61 B ~1.0-1.5 ms vs ~22-35 µs (~45x); rich-text 167 B ~2.8-3.5 ms vs ~20-22 µs (~150x); svg-filter 199 B ~2.0-3.9 ms vs ~37-50 µs (~40-105x); upstream fixture 1.3 KB ~4.9-7.2 ms vs ~34-85 µs (~85-145x); 12.6 KB of repeated HTML ~17.6-21.6 ms vs ~0.8-1.0 ms (~21x) |
| **Workload** | Sanitising five payloads (61 B to 12.6 KB) with default settings, 10-1,000 iterations each after 5 warm-up calls, in Node |
| **Metric** | time per sanitize call (lower is better) |
| **Toolchain** | Node with jsdom ^27.2.0 and DOMPurify from its GitHub main branch; html5ever 0.39 in the Rust core |
| **Last commit** | 2026-08-27 |
| **Platforms** | WebAssembly; Node.js, browsers and bundlers |
| **Install** | npm install domoxide |
| **Links** | [repository](https://github.com/ppmpreetham/domoxide) · [documentation](https://www.npmjs.com/package/domoxide) · [benchmark](https://github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c61d607f685c/README.md) |

## Verdict

The README's ~21x-150x over DOMPurify comes from a Node benchmark in which DOMPurify runs on jsdom, a JavaScript DOM that is far slower than the native DOM DOMPurify uses in browsers, where most sanitising happens. The numbers hold for server-side sanitising with DOMPurify plus jsdom, but say nothing about the browser case, and they are given as ranges with no hardware or versions.

**Why tier C:** First-party; the benchmark script and fixtures are in the repository, but no hardware, Node version or date is given and results are ranges read off charts and runs.

## Use it when

- You sanitise HTML on a server or in an edge runtime where DOMPurify would need jsdom
- You want a DOMPurify-shaped API without shipping jsdom

## Skip it when

- You sanitise in a browser, where DOMPurify uses the native DOM and this comparison does not apply
- You depend on DOMPurify hooks or behaviour outside its test suite

## How it is fast

It parses with html5ever and filters the tree inside WebAssembly, returning the cleaned string, so no DOM objects are created in JavaScript. DOMPurify parses into a DOM and walks it through the DOM API; under jsdom every node and attribute is a JavaScript object with its own bookkeeping.

## What it costs

- Needs the Wasm module loaded asynchronously before use
- A separate parser from the browser's, so parsing differentials against the page's own parser are possible in principle

## Problems with the evidence

- DOMPurify is benchmarked on a jsdom window, not a browser DOM
- No hardware, Node version or date is stated, and results are ranges
- 218 of 219 DOMPurify test cases match; the speed tables do not check output equality

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> DOMOxide is a high-performance Rust + WebAssembly HTML sanitizer that is **~70x faster than DOMPurify**.
>
> — [github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c6…](https://github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c61d607f685c/README.md)

> | tiny-xss              | 61 B       | ~1.0–1.5 ms/op   | ~22–35 μs/op   | **~45x**     |
>
> — [github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c6…](https://github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c61d607f685c/README.md)

> | rich-text             | 167 B      | ~2.8–3.5 ms/op   | ~20–22 μs/op   | **~150x**    |
>
> — [github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c6…](https://github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c61d607f685c/README.md)

> | svg-filter            | 199 B      | ~2.0–3.9 ms/op   | ~37–50 μs/op   | **~40-105x** |
>
> — [github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c6…](https://github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c61d607f685c/README.md)

> | upstream-fixture-long | 1.3 KB     | ~4.9-7.2 ms/op   | ~34-85 μs/op   | **~85-145x** |
>
> — [github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c6…](https://github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c61d607f685c/README.md)

> | large-repeated-html   | 12.6 KB    | ~17.6–21.6 ms/op | ~0.8–1.0 ms/op | **~21x**     |
>
> — [github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c6…](https://github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c61d607f685c/README.md)

> **218 of 219** test cases from DOMPurify's test suite pass identically.
>
> — [github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c6…](https://github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c61d607f685c/README.md)

> import { JSDOM } from 'jsdom'; import createDOMPurify from 'dompurify';
>
> — [github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c6…](https://github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c61d607f685c/benches/sanitize-bench.mjs)

> const window = new JSDOM('').window; const DOMPurify = createDOMPurify(window);
>
> — [github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c6…](https://github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c61d607f685c/benches/sanitize-bench.mjs)

> "jsdom": "^27.2.0"
>
> — [github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c6…](https://github.com/ppmpreetham/domoxide/blob/7db2ec9da156d3576af9f8bcb557c61d607f685c/package.json)

</details>

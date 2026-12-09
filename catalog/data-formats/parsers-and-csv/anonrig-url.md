# url-wasm (WHATWG URL parser in Rust for Node.js via WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust compiled to WebAssembly` · `MIT` · 🔴 abandoned

> Rust/WebAssembly WHATWG URL parser prototype for Node.js that measured 27-95% slower than Node's built-in URL classes and was abandoned.

| | |
|---|---|
| **Beats** | Node.js's built-in WHATWG URL and URLSearchParams (C++ in Node core, early 2022) |
| **Claimed result** | Slower, not faster: URL constructor '27% slower than the actual implementation'; URLSearchParams set and append '86% adnd 95% slower'; a hand-written JS layer instead of wasm-pack's glue narrowed the gap ('18% compared to 8% performance degregation') |
| **Workload** | new URL('https://www.google.com/path/to/something') and 100 URLSearchParams.set calls, Rust/WASM build vs Node's built-in classes |
| **Metric** | Operations per second (benchmarkify, minSamples 1000) |
| **Toolchain** | wasm-pack build with opt-level=3 and lto = true |
| **Measured** | 2022-02 |
| **Last commit** | 2022-05-31 |
| **Platforms** | Node.js (WebAssembly) |
| **Install** | Not published as a usable package; build from the repository with wasm-pack |
| **Links** | [repository](https://github.com/anonrig/url) · [documentation](https://www.yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/) · [benchmark](https://www.yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/) |

## Verdict

This 2022 attempt to replace Node's URL parser with Rust compiled to WebAssembly came out slower in its author's own benchmark: a URL constructor that only scanned the input once was 27% slower than Node's built-in, and URLSearchParams set and append were 86% and 95% slower. The author traced the cost to UTF-16/UTF-8 conversion across the JavaScript-WebAssembly boundary, abandoned the approach, and went on to write the parser in another language instead.

**Why tier C:** First-party write-up with the benchmarkify code shown, but no hardware, Node.js version or raw numbers beyond percentages.

## Skip it when

- Any use: Node's built-in URL is faster, and Node has since moved to a native C++ parser (Ada)
- Small, string-heavy operations called from JavaScript, where the WebAssembly boundary cost dominates

## How it is fast

It isn't: each call copies and transcodes the JavaScript string (UTF-16) into WebAssembly memory (UTF-8) and back, which costs more than the parsing it saves.

## What it costs

- String marshalling across the JS/WASM boundary on every call

## Problems with the evidence

- Prototype with an incomplete URL state machine at the time of the benchmark
- Percentages only; no absolute numbers or Node.js version

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> My Rust URL implementation , which didn’t really do anything expect iterating through the input 1 time, was 27% slower than the actual implementation.
>
> — [yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/](https://www.yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/)

> Which was really shocking for me is that my URLSearchParams implementation was 86% adnd 95% slower for set and append functions, which basically just manipulated a vector inside Rust.
>
> — [yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/](https://www.yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/)

> Upon researching and reading I’ve realized that UTF-16 to UTF-8 conversion between WebAssembly and Node.js using TextEncoder and TextDecoder was the primarily reason and the bottleneck.
>
> — [yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/](https://www.yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/)

> I’ve made the implementation faster. (18% compared to 8% performance degregation).
>
> — [yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/](https://www.yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/)

> After adding the 2 options, I saw 3-5% performance improvement compared to previous one. It was not enough.
>
> — [yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/](https://www.yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/)

> it was not the correct technology for small operations including high string encoding and decoding.
>
> — [yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/](https://www.yagiz.co/implementing-node-js-url-parser-in-webassembly-with-rust/)

> description = "WHATWG URL Parser written in Rust compiled to WebAssembly"
>
> — [github.com/anonrig/url/blob/04538c02743a19769fd7e3934f867a665706c79…](https://github.com/anonrig/url/blob/04538c02743a19769fd7e3934f867a665706c795/Cargo.toml)

</details>

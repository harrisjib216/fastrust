# sparkdown (CommonMark renderer in Rust, WebAssembly build against markdown-it and marked)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (compiled to WebAssembly through a raw C ABI, no wasm-bindgen)` · `MIT` · 🟢 active

> Zero-dependency CommonMark renderer in Rust whose SIMD WebAssembly build rendered the 198 KB CommonMark spec 5.0x faster than markdown-it and 5.7x faster than marked in Node.

| | |
|---|---|
| **Beats** | markdown-it and marked, the common pure-JavaScript Markdown-to-HTML renderers |
| **Claimed result** | Node, same 198 KB document (the CommonMark spec): sparkdown (wasm) 0.90 ms, markdown-it 4.52 ms (5.0×), marked 5.20 ms (5.7×). Native build on an Apple Mac Studio: 0.59 ms against pulldown-cmark's 0.68 ms; the wasm build there 0.93 ms |
| **Workload** | Markdown to HTML of the 200 KB CommonMark spec fixture (tests/fixtures/data.md), CommonMark only, with a warm reusable Wasm context |
| **Metric** | time per render (lower is better) |
| **Hardware** | Apple Mac Studio (chip not stated) |
| **Toolchain** | Rust with -C target-feature=+simd128,+bulk-memory for wasm32-unknown-unknown; Node (version not stated); markdown-it and marked versions not stated |
| **Last commit** | 2026-06-27 |
| **Platforms** | WebAssembly; Node, browsers, bundlers, Deno, Bun and edge runtimes; native Rust crate |
| **Install** | npm install @momiji-rs/sparkdown |
| **Links** | [repository](https://github.com/momiji-rs/sparkdown) · [documentation](https://www.npmjs.com/package/@momiji-rs/sparkdown) · [benchmark](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md) |

## Verdict

Rendering the 198 KB CommonMark spec in Node, the WebAssembly build took 0.90 ms against 4.52 ms for markdown-it (5.0x) and 5.20 ms for marked (5.7x), while passing all 652 CommonMark examples. The JavaScript comparison is one document with no library versions, machine details or published script for that table.

**Why tier C:** First-party; the native comparison against pulldown-cmark is reproducible with cargo bench and the machine is named (Apple Mac Studio), but the markdown-it/marked table has no script, versions or repetition count.

## Use it when

- You render large Markdown documents to HTML in Node, a browser or an edge runtime and only need CommonMark (or its opt-in GFM build)

## Skip it when

- You rely on markdown-it or marked plugins and extensions
- Your documents are small and the Wasm instantiation and copy dominate

## How it is fast

The parser borrows source text instead of copying it, keeps an intrusive first-child/next-sibling node tree and iterates lines on the fly; SIMD byte-set matchers skip plain text to the next significant byte and a fused SIMD escape_html writes 16 bytes per compare. The wasm build keeps the SIMD through v128 kernels and reuses its buffers across renders.

## What it costs

- The wasm module is base64-inlined, so the package is larger than a pure-JavaScript renderer
- Synchronous rendering on the browser main thread is limited by sync Wasm compile caps; use the async API

## Problems with the evidence

- One document, the CommonMark spec, which is unusually dense in edge cases
- No library versions, Node version or repetition count for the JavaScript table, and no script for it in the repository
- The wasm number is with a warm reusable context

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Against the popular JS markdown libraries, in Node on the same 198 KB document, sparkdown's **wasm** still wins comfortably:
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

> | **sparkdown (wasm)** | **0.90 ms** | 1.00× |
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

> | markdown-it      | 4.52 ms |    5.0× |
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

> | marked           | 5.20 ms |    5.7× |
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

> fixture `cmark` and rushdown benchmark on), default build, Apple Mac Studio, measured in process:
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

> | **sparkdown**                | **0.59 ms** |   1.00×  |
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

> | pulldown-cmark               |     0.68 ms |    1.16× |
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

> | **sparkdown (wasm)** ²       |     0.93 ms |    1.58× |
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

> ² WebAssembly (`+simd128 +bulk-memory`, warm reusable context), measured in Node;
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

> RUSTFLAGS="-C target-feature=+simd128,+bulk-memory" \   cargo build --release --features wasm --target wasm32-unknown-unknown
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

</details>

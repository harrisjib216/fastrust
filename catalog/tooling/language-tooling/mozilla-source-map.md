# source-map (Mozilla's source map library, Rust/WebAssembly mappings parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `JavaScript with a Rust (wasm-mappings, the source-map-mappings crate) parser compiled to WebAssembly` · `BSD-3-Clause` · 🟢 active

> Mozilla's source-map library parses mappings in Rust compiled to WebAssembly: up to 10.8x faster than its old JavaScript, but 0-15% faster than JavaScript using the same algorithms.

| | |
|---|---|
| **Beats** | The same library's original pure-JavaScript "mappings" parser (source-map 0.6/0.7 before the switch), as run in Chrome, Firefox and Safari |
| **Claimed result** | Mozilla (Jan 2018): "up to 5.89 times faster than the JavaScript implementation"; first breakpoint on the Scala.js map takes 0.65x the JS time in Chrome, 0.30x in Firefox and 0.37x in Safari. After algorithmic improvements suggested by Egorov: "5.3x faster than the original javascript in chrome, 10.8x faster in firefox, and 9.4x faster in safari" (the Hacks post's later note says up to 10.9x). Egorov's pure-JS fixes: one change cut the V8 benchmark mean 14% from 4774 ms to 4123 ms; against the updated Rust version, "wasm+rust version is now around 15% faster on spidermonkey and approximately the same speed on v8" |
| **Workload** | Parsing a source map's "mappings" string and querying it as a debugger would (first breakpoint, first exception pause, subsequent lookups, iterating all mappings) on real source maps up to the Scala.js runtime map, inflated to a 29,928,893-character mappings string |
| **Metric** | time (ms per operation, lower is better) |
| **Hardware** | MacBook Pro (mid 2014), 2.8 GHz Intel Core i7, 16 GB 1600 MHz DDR3 |
| **OS** | macOS |
| **Toolchain** | Chrome Canary 65.0.3322.0, Firefox Nightly 59.0a1 (2018-01-15), Safari 11.0.2; rustc version not stated |
| **Measured** | 2018-02 |
| **Last commit** | 2026-10-12 |
| **Platforms** | Node.js 18+ and browsers with WebAssembly (browsers must load lib/mappings.wasm via SourceMapConsumer.initialize) |
| **Install** | npm install source-map (0.7+ uses the WebAssembly parser and an async SourceMapConsumer API) |
| **Links** | [repository](https://github.com/mozilla/source-map) · [documentation](https://www.npmjs.com/package/source-map) · [benchmark](https://hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webassembly/) |

## Verdict

Mozilla's Rust-to-WebAssembly mappings parser was up to 5.89x faster than the JavaScript it replaced, and up to 10.8x after a follow-up. But V8 engineer Vyacheslav Egorov showed that much of the original gap was slow JavaScript and algorithms (an arity mismatch alone cost 14% on V8). After Fitzgerald ported Egorov's algorithmic fixes into the Rust version, it was about 15% faster than the optimized JavaScript on SpiderMonkey and about the same on V8. The win over the old JS is real; the win from the language is much smaller.

**Why tier B:** The original post names the laptop, browser builds, iteration counts and inputs, and the benchmark harness is in the repository; an independent V8 engineer re-ran the benchmarks and disputed the attribution. No rustc version is given, the measurements are from early 2018 browsers, and the rebuttal's final comparison is shown only in a chart.

## Use it when

- You consume large source maps in a debugger, error tracker or build tool and want predictable performance across JS engines (the WebAssembly version also had much tighter run-to-run variance)

## Skip it when

- You need a synchronous API or cannot ship a .wasm file to the browser; much of the ecosystem stayed on the pure-JS 0.6 line or its source-map-js fork for that reason
- You are choosing it for speed over a well-optimized JavaScript parser on V8, where Egorov measured parity

## How it is fast

The base64 VLQ "mappings" string is decoded in Rust into compact structs in WebAssembly linear memory, and sorted there, so JavaScript never allocates one object per mapping; the JS side only crosses into WebAssembly for queries. Most of the later 3x came from algorithmic changes (sorting only what each query needs, lazily) that apply equally to JavaScript.

## What it costs

- WebAssembly memory is manually managed: consumers must call destroy() to free parsed mappings
- The consumer API became asynchronous to load and compile the .wasm module

## Problems with the evidence

- Measured in 2018 browsers; JS engines and WebAssembly compilers have changed a lot since
- The headline speedups are against the unoptimized original JavaScript; Egorov's final comparison against the optimized JS is chart-only and he did not publish his complete changes
- Egorov notes the comparison is "slightly misleading" because the Rust version did not sort generated mappings the way his JS version did

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> The WebAssembly is up to 5.89 times faster than the JavaScript implementation on realistic benchmarks operating on real world source maps
>
> — [hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webas…](https://hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webassembly/)

> Further algorithmic improvements yielded additional speedups over what is described here, for total speedups of up to 10.9x faster than the original implementation
>
> — [hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webas…](https://hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webassembly/)

> For the Scala.JS source map, the WebAssembly implementation takes 0.65x the amount of time its JavaScript counterpart takes in Chrome, 0.30x in Firefox, and 0.37x in Safari
>
> — [hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webas…](https://hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webassembly/)

> All tests were performed on a MacBook Pro from mid 2014 with a 2.8 GHz Intel Core i7 processor and 16 GB 1600 MHz DDR3 memory
>
> — [hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webas…](https://hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webassembly/)

> The tests were performed in Chrome Canary 65.0.3322.0, Firefox Nightly 59.0a1 (2018-01-15), and Safari 11.0.2 (11604.4.7.1.6)
>
> — [hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webas…](https://hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webassembly/)

> This results in a "mappings" string of size 29,928,893
>
> — [hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webas…](https://hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webassembly/)

> the current version of the source-map library is now 5.3x faster than the original JavaScript in Chrome, 10.8x faster in Firefox, and 9.4x faster in Safari
>
> — [fitzgeraldnick.com/2018/02/26/speed-without-wizardry.html](https://fitzgeraldnick.com/2018/02/26/speed-without-wizardry.html)

> The opportunities for algorithmic improvements that he noticed helped speed up the Rust and WebAssembly implementation another 3x over what we had previously seen
>
> — [fitzgeraldnick.com/2018/02/26/speed-without-wizardry.html](https://fitzgeraldnick.com/2018/02/26/speed-without-wizardry.html)

> Just by fixing the arity mismatch we improved benchmark mean on V8 by 14% from 4774 ms to 4123 ms
>
> — [mrale.ph/blog/2018/02/03/maybe-you-dont-need-rust-to-speed-up-your-…](https://mrale.ph/blog/2018/02/03/maybe-you-dont-need-rust-to-speed-up-your-js.html)

> Note that the comparison is slightly misleading because Rust version does not optimize sorting of generatedMappings in the same way as my JS version does
>
> — [mrale.ph/blog/2018/02/03/maybe-you-dont-need-rust-to-speed-up-your-…](https://mrale.ph/blog/2018/02/03/maybe-you-dont-need-rust-to-speed-up-your-js.html)

> As you can see WASM+Rust version is now around 15% faster on SpiderMonkey and approximately the same speed on V8
>
> — [mrale.ph/blog/2018/02/03/maybe-you-dont-need-rust-to-speed-up-your-…](https://mrale.ph/blog/2018/02/03/maybe-you-dont-need-rust-to-speed-up-your-js.html)

> just reimplementing the same algorithms in a "faster" language does not solve the problem even though it might alleviate the symptoms
>
> — [mrale.ph/blog/2018/02/03/maybe-you-dont-need-rust-to-speed-up-your-…](https://mrale.ph/blog/2018/02/03/maybe-you-dont-need-rust-to-speed-up-your-js.html)

> needs to know from what URL to load `lib/mappings.wasm`. You must inform it by calling `initialize` before constructing any `SourceMapConsumer`s.
>
> — [github.com/mozilla/source-map/blob/8c668f3dd3916e96d06131dec97c78a3…](https://github.com/mozilla/source-map/blob/8c668f3dd3916e96d06131dec97c78a3e62bd0f3/README.md)

> `lib/mappings.wasm` is now built with wasm-pack
>
> — [github.com/mozilla/source-map/blob/8c668f3dd3916e96d06131dec97c78a3…](https://github.com/mozilla/source-map/blob/8c668f3dd3916e96d06131dec97c78a3e62bd0f3/CHANGELOG.md)

> name = "source-map-mappings"
>
> — [github.com/mozilla/source-map/blob/8c668f3dd3916e96d06131dec97c78a3…](https://github.com/mozilla/source-map/blob/8c668f3dd3916e96d06131dec97c78a3e62bd0f3/wasm-mappings/Cargo.toml)

</details>

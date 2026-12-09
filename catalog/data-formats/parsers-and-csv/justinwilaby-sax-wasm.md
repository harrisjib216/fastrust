# sax-wasm (streaming XML/HTML/JSX parser in WebAssembly, against sax-js and saxes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust SAX parser compiled to WebAssembly for XML, HTML and JSX; 4x faster than sax-js on a 3 MB file in its own benchmark, measured with no events subscribed.

| | |
|---|---|
| **Beats** | sax 1.x (sax-js, isaacs) and saxes 6, the common pure-JavaScript streaming XML parsers |
| **Claimed result** | Node v25.6.1 on macOS arm64, mean of 10 batches over a 3 MB XML file: sax-wasm 6.80 ms, saxes 11.00 ms, ltx 11.56 ms, sax-js 26.99 ms, node-xml 31.73 ms, node-expat 41.51 ms. That is 4.0x over sax-js and 1.6x over saxes (derived from page data) |
| **Workload** | Streaming the bundled src/js/__test__/xml.xml (about 3 MB) from memory in 64 KB chunks through each parser; sax-wasm is created with no event subscriptions |
| **Metric** | milliseconds per parse (lower is better) |
| **Hardware** | Apple Silicon Mac (model not stated) |
| **OS** | macOS (arm64) |
| **Toolchain** | Node v25.6.1; sax-wasm 3.x; sax ^1.2.4, saxes ^6.0.0, ltx ^3.0.0, node-xml ^1.0.2, node-expat ^2.4.1 |
| **Measured** | 2026-02-12 |
| **Last commit** | 2026-10-20 |
| **Platforms** | WebAssembly; Node.js 16.4+ (ESM and CJS) and modern browsers |
| **Install** | npm install sax-wasm |
| **Links** | [repository](https://github.com/justinwilaby/sax-wasm) · [documentation](https://www.npmjs.com/package/sax-wasm) · [benchmark](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/README.md) |

## Verdict

On a 3 MB XML file the Rust/Wasm parser took 6.80 ms against 26.99 ms for sax-js (4.0x) and 11.00 ms for saxes (1.6x). But the timed sax-wasm parser subscribes to no events, so no tags or text are decoded or handed to JavaScript, while the JavaScript parsers still tokenise into JavaScript strings. The README points to a separate script for comparisons with callbacks and publishes no numbers from it.

**Why tier C:** First-party run with the script and fixture in the repository, Node.js version and date stated, but only 'macOS arm64' for hardware and an uneven configuration between parsers.

## Use it when

- You parse large XML or HTML streams in Node.js or the browser and only need some event types
- You want one streaming parser that also handles JSX and HTML quirks in both runtimes

## Skip it when

- Your handler touches every tag and attribute: the published numbers don't include event decoding and callback costs
- Your documents are small; the Wasm setup and chunk copying matter more than parse speed

## How it is fast

The tokenizer is a byte-level state machine in Rust running in Wasm linear memory, and events are only materialised for the event types you subscribe to; text and attributes are exposed as lazily decoded views over Wasm memory rather than JavaScript strings. sax-js runs a character-by-character state machine in JavaScript and builds strings for every token.

## What it costs

- Needs the .wasm file loaded asynchronously before parsing
- Event data are views into Wasm memory that must be copied if kept beyond the callback

## Problems with the evidence

- The timed sax-wasm parser is constructed with no events (new SAXParser()), so it skips event decoding that a real handler would pay for; how much of the gap that accounts for is not published
- The README defers comparisons that include callbacks and full event decoding to a script it does not publish results for
- Hardware is only 'macOS arm64'

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Recorded with Node v25.6.1 on macOS arm64. Benchmarks last updated: 2026-02-12.
>
> — [github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab…](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/README.md)

> The benchmark script (`src/js/__test__/benchmark.mjs`) streams the bundled `src/js/__test__/xml.xml` (≈3 MB) from memory to minimize disk variance and reports the mean over 10 runs.
>
> — [github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab…](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/README.md)

> For comparisons that also measure callbacks, lazy field reads, and full event decoding, run `scripts/benchmark-performance.mjs` locally.
>
> — [github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab…](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/README.md)

> | [sax-wasm](https://github.com/justinwilaby/sax-wasm)                                       |                     6.80 |
>
> — [github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab…](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/README.md)

> | [saxes](https://github.com/lddubeau/saxes)                                                 |                    11.00 |
>
> — [github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab…](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/README.md)

> | [ltx(using Saxes as the parser)](https://github.com/xmppjs/ltx)                            |                    11.56 |
>
> — [github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab…](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/README.md)

> | [sax-js](https://github.com/isaacs/sax-js)                                                 |                    26.99 |
>
> — [github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab…](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/README.md)

> | [node-xml](https://github.com/dylang/node-xml)                                             |                    31.73 |
>
> — [github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab…](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/README.md)

> | [node-expat](https://github.com/xmppo/node-expat)                                          |                    41.51 |
>
> — [github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab…](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/README.md)

>   const parser = new SAXParser();   await parser.prepareWasm(saxWasm);
>
> — [github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab…](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/src/js/__test__/benchmark.mjs)

> constructor(events = 0) {
>
> — [github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab…](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/src/js/saxWasm.ts)

> "sax": "^1.2.4",
>
> — [github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab…](https://github.com/justinwilaby/sax-wasm/blob/15e4267a2f1a16eaeca9b9f0ee0ab15de4677931/package.json)

</details>

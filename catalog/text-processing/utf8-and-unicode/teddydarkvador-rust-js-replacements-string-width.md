# @rust-js-replacements/string-width (Rust drop-in for sindresorhus/string-width via napi-rs and wasm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A verified-identical Rust string-width that is 4-8x faster on CJK, emoji and mixed text on Node 24, and no faster on short coloured ASCII.

| | |
|---|---|
| **Beats** | string-width 9.0.0 (Sindre Sorhus's terminal column-width function, used by most Node CLI table and layout packages) |
| **Claimed result** | Node.js 24, native addon vs string-width 9.0.0: short Chinese sentence 3.97x, emoji/ZWJ text 6.68x, 10,000 code units of mixed text 5.39x, 1,000 mixed strings via stringWidthMany 7.73x, CLI table cells (80% ASCII) 1.90x, short ANSI-coloured ASCII 1.01x; Node.js 22 up to 20.89x |
| **Workload** | Measuring terminal column width of short and long strings (ASCII, ANSI-coloured, CJK, emoji, combining marks) and batches of 1,000 |
| **Metric** | throughput relative to the original in the same process |
| **Hardware** | AMD Ryzen 5 PRO 7640HS |
| **OS** | Linux x64 |
| **Toolchain** | Node.js 24.21.0 and 22.23.1; napi-rs; WebAssembly via wasm-bindgen 0.2.130 |
| **Measured** | 2026-11-16 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Prebuilt napi-rs binaries for Linux (glibc and musl), macOS and Windows on x64 and arm64, plus a WebAssembly browser build |
| **Install** | npm install @rust-js-replacements/string-width |
| **Links** | [repository](https://github.com/TeddyDARKVADOR/rust-js-replacements) · [documentation](https://www.npmjs.com/package/@rust-js-replacements/string-width) · [benchmark](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/string-width/README.md) |

## Verdict

A careful, self-critical README. Every code point and 200,000 random strings give results identical to the original. On Node 24 the native addon is 3.4x to 7.7x faster on non-ASCII and mixed text (5.39x on 10,000 mixed code units) and 1.9x on CLI table cells that are 80% ASCII. It is level with the original on short ANSI-coloured strings, which it deliberately leaves in JavaScript. Gains on Node 22 are larger (up to 20.89x) only because the original runs slower on V8 12.4.

**Why tier A:** Benchmark command and full results with margins of error are committed; CPU, OS, Node versions and date stated; conformance against the upstream test suite and exhaustive code-point checks. First-party.

## Use it when

- You lay out terminal tables or TUIs with CJK, emoji or long mixed strings
- You measure many strings at once (stringWidthMany)

## Skip it when

- Your strings are short ANSI-coloured ASCII, where it is on par
- Browser bundle size matters: the wasm build is about 7x the original's size

## How it is fast

Grapheme segmentation and East Asian Width lookups use compiled Rust tables instead of Intl.Segmenter and Unicode-property regular expressions. Printable ASCII and short coloured strings stay in JavaScript, where crossing into Rust would cost more than it saves.

## What it costs

- Native addon is about 26x larger than the original JS
- Browser build needs async init()

## Problems with the evidence

- First-party, one Linux machine
- Gains on Node 22 are inflated by the original being slower there
- Always uses Unicode 17.0 tables, whatever the runtime's Unicode version

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Compatible with **string-width 9.0.0**: same API, same options, same results
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/string-width/README.md)

> Measured with `pnpm run bench` on an AMD Ryzen 5 PRO 7640HS, Linux x64, on 2026-11-16.
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/string-width/README.md)

> | Short ASCII with ANSI colors (JavaScript path, see below) | 1.01x | 0.95x | 0.97x | 0.98x |
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/string-width/README.md)

> | Short Chinese sentence | 3.97x | 2.91x | 9.30x | 7.10x | | Short text with emoji, ZWJ sequence, flag, keycap | 6.68x | 5.47x | 9.19x | 7.44x |
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/string-width/README.md)

> | 10,000 code units of mixed text | 5.39x | 3.61x | 14.80x | 10.05x | | 10,000 code units of colored ASCII logs | 4.27x | 2.03x | 20.89x | 10.64x | | 1,000 mixed strings, `stringWidthMany` | 7.73x | 5.34x | 12.13x | 8.46x | | 1,000 CLI table cells (80% plain ASCII), `stringWidthMany` | 1.90x | 1.73x | 2.06x | 1.94x |
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/string-width/README.md)

> | Random strings | 200,000 seeded strings of mixed ANSI, emoji, marks, Hangul, controls, and lone surrogates, 4 option combinations | identical |
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/string-width/README.md)

> Verified on Node.js 24.21.0 (ICU 78.3) and Node.js 22.23.1 (ICU 78.2)
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/string-width/README.md)

> The original is 1.3 to 5 times slower on Node.js 22 (V8 12.4) than on Node.js 24 (V8 13.6)
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/string-width/README.md)

> MIT. The vendored upstream test suite
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/string-width/README.md)

</details>

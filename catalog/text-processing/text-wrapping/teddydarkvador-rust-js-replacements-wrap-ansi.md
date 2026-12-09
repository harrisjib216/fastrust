# @rust-js-replacements/wrap-ansi (Rust drop-in for chalk/wrap-ansi via napi-rs and wasm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Text wrapping](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A same-output Rust wrap-ansi that is 1.6-3.8x faster on ASCII and coloured CLI text and 7-16x on emoji and CJK.

| | |
|---|---|
| **Beats** | wrap-ansi 10.0.2 with string-width 8.3.0 (chalk's ANSI-aware word wrapper used by CLI help and table output) |
| **Claimed result** | Node.js 24, native addon vs wrap-ansi 10.0.2: plain ASCII help line 1.64x, coloured help line 3.15x, 10,000 characters of ASCII prose 2.63x, colored logs 3.78x, mixed colors/CJK/emoji 7.20x, emoji sentence 12.83x, Japanese hard wrap 16.44x |
| **Workload** | Word-wrapping CLI help lines, prose, logs and CJK/emoji text with ANSI escape codes |
| **Metric** | throughput relative to the original in the same process |
| **Hardware** | AMD Ryzen 5 PRO 7640HS |
| **OS** | Linux x64 |
| **Toolchain** | Node.js 24 and 22; napi-rs; WebAssembly build |
| **Measured** | 2026-11-18 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Prebuilt napi-rs binaries for Linux (glibc and musl), macOS and Windows on x64 and arm64, plus a WebAssembly browser build |
| **Install** | npm install @rust-js-replacements/wrap-ansi |
| **Links** | [repository](https://github.com/TeddyDARKVADOR/rust-js-replacements) · [documentation](https://www.npmjs.com/package/@rust-js-replacements/wrap-ansi) · [benchmark](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/wrap-ansi/README.md) |

## Verdict

Same output as the original and faster on every workload measured. On Node 24, plain ASCII is 1.6x to 2.6x faster and coloured CLI lines about 3x. The 12.8x to 16.4x gains appear only on emoji and Japanese text, which the original segments with Intl.Segmenter. The README flags that the Japanese case has a +/-15.4% margin of error.

**Why tier A:** Benchmark command and full results with margins of error are committed; CPU, OS, Node versions and date stated. First-party.

## Use it when

- You wrap large amounts of terminal text, especially CJK or emoji

## Skip it when

- You wrap a few short help lines once per process: the gain is microseconds and the addon is about 19x larger than the original

## How it is fast

Width measurement and grapheme segmentation use compiled Rust Unicode tables rather than Intl.Segmenter and regular expressions per cluster, and the whole wrap runs in one call across the boundary.

## What it costs

- Native addon 832 KB against 44 KB of JS
- Browser build needs initialization

## Problems with the evidence

- First-party, one Linux machine
- Japanese workload has a +/-15.4% margin of error

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Measured with `pnpm run bench` on an AMD Ryzen 5 PRO 7640HS, Linux x64, on 2026-11-18.
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/wrap-ansi/README.md)

> | CLI help line, plain ASCII (120 characters) | 1.64x | 1.18x | 1.67x | 1.18x | | CLI help line with ANSI colors | 3.15x | 2.16x | 3.17x | 2.00x |
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/wrap-ansi/README.md)

> | Short sentence with emoji, ZWJ sequence, flag | 12.83x | 8.59x | 19.14x | 12.39x | | Japanese text without spaces, hard wrap | 16.44x | 10.25x | 24.64x | 14.83x |
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/wrap-ansi/README.md)

> | 10,000 characters of plain ASCII prose | 2.63x | 1.64x | 3.10x | 1.89x | | 10,000 characters of colored log lines | 3.78x | 2.49x | 4.14x | 2.33x | | 10,000 characters of colors, CJK, emoji, and links | 7.20x | 5.21x | 11.94x | 7.94x |
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/wrap-ansi/README.md)

> The Japanese workload has a +/-15.4% margin of error for the native addon on Node.js 24
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/wrap-ansi/README.md)

> (wrap-ansi 10.0.2 with string-width 8.3.0)
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/wrap-ansi/README.md)

> "license": "MIT"
>
> — [github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089…](https://github.com/TeddyDARKVADOR/rust-js-replacements/blob/729028fa3b60089f9d3a280f20050739f1de4fed/packages/wrap-ansi/package.json)

</details>

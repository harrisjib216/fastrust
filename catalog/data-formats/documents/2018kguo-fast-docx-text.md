# fast-docx-text (DOCX to plain text in Rust/WebAssembly, against mammoth's extractRawText)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (compiled to WebAssembly, embedded as base64)` · `MIT AND BSD-2-Clause` · 🟢 active

> Byte-identical drop-in for mammoth's extractRawText in Rust/WebAssembly: 11-17x faster on text-heavy .docx files and a tenth of the memory.

| | |
|---|---|
| **Beats** | mammoth 1.13.0's extractRawText, the standard way to get text out of a .docx in JavaScript |
| **Claimed result** | Apple M5 Pro, Node 25, mammoth 1.13.0 vs fast-docx-text, ms per document (best of 3): generated 1,000 pages 169.5 vs 9.9 (17.1×); generated 100 pages 15.3 vs 1.0 (14.8×); poi bug65649.docx 807.0 vs 57.1 (14.1×); Docx4j_GettingStarted.docx 91.9 vs 6.8 (13.6×); stress010.docx 96.0 vs 7.8 (12.3×); stress008.docx 49.0 vs 4.5 (11.0×). Whole 1,610-file, 39 MB corpus 5.36 s vs 0.61 s (8.8×). Peak memory for 1,000 pages 249 MB vs 23 MB |
| **Workload** | extractRawText on generated 100- and 1,000-page documents and real files from the Apache POI and docx4j test suites, plus one pass over a 1,610-document public corpus |
| **Metric** | milliseconds per document (best of 3, warm) and peak RSS |
| **Hardware** | Apple M5 Pro |
| **Toolchain** | Node 25; mammoth 1.13.0; Rust 1.96.0 (rust-toolchain.toml), opt-level 3, wasm32-unknown-unknown |
| **Last commit** | 2026-11-17 |
| **Platforms** | WebAssembly; Node 20+, browsers, Deno, Bun and edge runtimes |
| **Install** | npm install @2018kguo/fast-docx-text |
| **Links** | [repository](https://github.com/2018kguo/fast-docx-text) · [documentation](https://www.npmjs.com/package/@2018kguo/fast-docx-text) · [benchmark](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md) |

## Verdict

A reimplementation of extractRawText in Rust compiled to WebAssembly returned the same string byte for byte on a 1,610-file public corpus and was 11.0-17.1x faster than mammoth on text-heavy documents and 8.8x over the whole corpus, with a tenth of the peak memory. It reproduces only the plain-text path; mammoth also converts to HTML and Markdown.

**Why tier A:** First-party, but the benchmark script, the public corpus and a pinned Rust toolchain are in the repository, with the machine, Node and mammoth versions stated.

## Use it when

- You index, chunk or hash text from user-uploaded .docx files with mammoth's extractRawText and need the same strings
- Large documents block your event loop or blow memory limits

## Skip it when

- You need HTML or Markdown output, styles or images: only extractRawText is reimplemented
- Your files are tiny and few: the first call pays about 10 ms to compile the module

## How it is fast

It unzips and scans the document XML in Rust inside WebAssembly and builds only the output string, where mammoth parses the XML into a JavaScript tree, converts it into its own document model and then walks that for text. Fewer intermediate objects also explain the memory gap (249 MB vs 23 MB for 1,000 pages).

## What it costs

- 314 KB of base64-embedded WebAssembly to ship
- WebAssembly memory never shrinks; the module drops its instance above 64 MiB to bound it

## Problems with the evidence

- First-party, single machine
- Warm numbers; the first read in a process takes about 75 ms on the largest test file
- mammoth's warning messages are not reproduced (messages is always empty)

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> It is 11–17× faster on text-heavy documents, uses a tenth of the memory, and has no dependencies.
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md)

> Measured with `npm run corpus && node bench/bench.mjs` (and `--memory`, `--size`) on an Apple M5 Pro, Node 25, mammoth 1.13.0.
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md)

> | generated, 1,000 pages | 336 KB | 801 K chars | 169.5 (162) | 9.9 (10) | 17.1× |
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md)

> | generated, 100 pages | 36 KB | 80 K chars | 15.3 (14) | 1.0 (1) | 14.8× |
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md)

> | poi `bug65649.docx` | 464 KB | 297 K chars | 807.0 (669) | 57.1 (57) | 14.1× |
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md)

> | docx4j `Docx4j_GettingStarted.docx` | 169 KB | 146 K chars | 91.9 (76) | 6.8 (7) | 13.6× |
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md)

> | poi `stress010.docx` | 257 KB | 226 K chars | 96.0 (88) | 7.8 (8) | 12.3× |
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md)

> | poi `stress008.docx` | 284 KB | 369 K chars | 49.0 (37) | 4.5 (4) | 11.0× |
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md)

> The whole corpus, 1,610 files and 39 MB, one read each: mammoth **5.36 s** (300 files/s), fast-docx-text **0.61 s** (2,628 files/s, 8.8×).
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md)

> | generated, 1,000 pages | 0.80 M chars | 249 MB | 23 MB |
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md)

> the first read of `bug65649.docx` takes about 75 ms.
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md)

> (though it also converts to HTML and Markdown, which this does not)
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/README.md)

> channel = "1.96.0"
>
> — [github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c20…](https://github.com/2018kguo/fast-docx-text/blob/122869dd7c010dbaf1836eb4c2091e814ad53b42/rust-toolchain.toml)

</details>

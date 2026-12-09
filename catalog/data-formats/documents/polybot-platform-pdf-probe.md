# pdf-probe (fail-closed Rust PDF page-count and page-size reader as WebAssembly and C ABI, against pdf.js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A tiny fail-closed Rust PDF reader for page counts and sizes, about 8x faster than pdf.js on its own test corpus with a fraction of the memory.

| | |
|---|---|
| **Beats** | pdf.js 6.4.299 (through unpdf), the usual JavaScript way to open a PDF and read its page count and page sizes |
| **Claimed result** | 966 pdf.js test PDFs (124 MB): warm pass ~68 ms against pdf.js's 546 ms (~8x); 20-file sample under Bun 1.4.4: 9–13 ms (Wasm) and 2.7–3.8 ms (bun:ffi native) against 21–22 ms, RSS after 20 checks +18.2 to +20.8 MB and +3.0 to +3.2 MB against +41 to +43 MB |
| **Workload** | Reading page count and effective page sizes from the pdf.js test-suite PDFs, warm and cold, plus a 20-file memory sample |
| **Metric** | wall time for the pass; RSS growth |
| **Hardware** | not stated |
| **Toolchain** | Bun 1.4.4 for the 20-file sample; pdf.js 6.4.299 via unpdf |
| **Measured** | 2026-11-10 |
| **Last commit** | 2026-11-21 |
| **Platforms** | WebAssembly for Node, Bun, browsers and workers; native C ABI library (bun:ffi); Rust crate |
| **Install** | npm install pdf-probe |
| **Links** | [repository](https://github.com/polybot-platform/pdf-probe) · [documentation](https://www.npmjs.com/package/pdf-probe) · [benchmark](https://github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d93ca6bf3cc6ef4c41/README.md) |

## Verdict

On the 966 pdf.js test PDFs both readers answer, a warm pass takes ~68 ms against pdf.js's 546 ms (~8x), and a 20-file sample under Bun takes 9-13 ms in WebAssembly and 2.7-3.8 ms natively against 21-22 ms, with much smaller memory growth. The comparison is fair for the job it does, but pdf-probe does far less than pdf.js: no rendering or text, only counts, sizes and flags.

**Why tier C:** First-party: the harness is in bench/ and the differential corpus is pdf.js's own test set, but the README states no hardware for the speed numbers and the timings are single figures or ranges.

## Use it when

- You validate untrusted uploaded PDFs (page cap, page sizes) on a server and pdf.js's load time or memory is the cost
- You want a reader that refuses damaged files instead of repairing them

## Skip it when

- You need rendering, text extraction or images: it does none of these
- You need to accept damaged or Brotli-compressed PDFs that pdf.js opens

## How it is fast

It parses only what it needs (cross-reference, page tree, MediaBox/CropBox, rotation) with a zero-dependency Rust parser compiled to WebAssembly or a native library, and refuses anything ambiguous, where pdf.js loads a full document model built for rendering.

## What it costs

- Refuses some files pdf.js reads (Brotli streams, damaged files) by design

## Problems with the evidence

- No hardware stated for the timings
- pdf-probe does a small fraction of pdf.js's work, so the speedup is for this narrow check only
- First-party benchmarks

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> A small, fail-closed reader for untrusted PDFs. Given the bytes of a PDF and a page cap, it returns:
>
> — [github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d9…](https://github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d93ca6bf3cc6ef4c41/README.md)

> It does not render, extract text, decode images, or edit anything.
>
> — [github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d9…](https://github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d93ca6bf3cc6ef4c41/README.md)

> Written in Rust with zero dependencies and `#![forbid(unsafe_code)]` in the parser, and shipped as WebAssembly and a native C ABI library.
>
> — [github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d9…](https://github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d93ca6bf3cc6ef4c41/README.md)

> Tested by differential comparison against **pdf.js 6.4.299**
>
> — [github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d9…](https://github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d93ca6bf3cc6ef4c41/README.md)

> On the 966 `pdf.js` test PDFs that both readers answer (124 MB total): - **Standalone warm pass (966 files):** `pdf.js` **546 ms** (696 ms cold) vs. `pdf-probe` **~68 ms** (~8x faster). - **20-file sample under Bun 1.4.4 (`tools/rss.ts`):**
>
> — [github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d9…](https://github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d93ca6bf3cc6ef4c41/README.md)

> | RSS delta after 20 checks | +41 to +43 MB | +18.2 to +20.8 MB | +3.0 to +3.2 MB |
>
> — [github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d9…](https://github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d93ca6bf3cc6ef4c41/README.md)

> | Time for the 20 checks | 21–22 ms | 9–13 ms | **2.7–3.8 ms** |
>
> — [github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d9…](https://github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d93ca6bf3cc6ef4c41/README.md)

> | 987 `pdf.js` test PDFs | 983 | 4 (all refusals: Brotli stream, unparseable page object, 2 damaged files) | **0** |
>
> — [github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d9…](https://github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d93ca6bf3cc6ef4c41/README.md)

> It installs the two **published** packages (`unpdf@2.1.0` as the service pins it, and `pdf-probe@0.1.0`)
>
> — [github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d9…](https://github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d93ca6bf3cc6ef4c41/bench/README.md)

> license = "MIT OR Apache-2.0"
>
> — [github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d9…](https://github.com/polybot-platform/pdf-probe/blob/3becc82907ccee2f51dd13d93ca6bf3cc6ef4c41/Cargo.toml)

</details>

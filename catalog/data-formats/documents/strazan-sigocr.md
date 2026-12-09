# sigocr

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> napi-rs wrapper over pdf_oxide for paragraph-level PDF text extraction: 4.3x faster than pdf.js-extract on a 200-page PDF.

| | |
|---|---|
| **Beats** | pdf.js-extract (pdf.js-based structured text extraction), pdf2json, pdf-parse and unpdf |
| **Claimed result** | Apple M3 Pro, Node.js v24, 200-page PDF: sigocr 16.5ms vs pdf.js-extract 71.0ms (4.3x) and pdf2json 280ms (17x); pdf-parse 51.6ms, unpdf 63.9ms. Batch of 100 x 3-page PDFs: sigocr.files 17.2ms, sigocr.pdf loop 97.3ms, pdf.js-extract loop 134.0ms |
| **Workload** | Text extraction with positions from a pdf-lib-generated 200-page US Letter document; batch of 100 generated 3-page PDFs |
| **Metric** | mean ms per document (vitest bench, 10 iterations, 2 warm-up) |
| **Hardware** | Apple M3 Pro |
| **OS** | macOS |
| **Toolchain** | Node.js v24; pdf_oxide 0.3, napi 3, rayon; pdf.js-extract ^0.2.1 |
| **Last commit** | 2026-03-03 |
| **Platforms** | Node.js native addon (napi-rs), about 1 MB |
| **Install** | npm install sigocr |
| **Links** | [repository](https://github.com/strazan/sigocr) · [documentation](https://www.npmjs.com/package/sigocr) · [benchmark](https://github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60fbed4/README.md) |

## Verdict

On a generated 200-page text PDF, structured extraction takes 16.5 ms against 71.0 ms for pdf.js-extract (4.3x) and 280 ms for pdf2json (17x), and beats the plain-text extractors pdf-parse (51.6 ms) and unpdf (63.9 ms). The 7.8x batch figure compares a Rayon-parallel batch with a sequential pdf.js-extract loop; single-threaded sigocr in the same loop is 1.4x faster than pdf.js-extract.

**Why tier C:** First-party vitest bench in the repository with CPU and Node.js major version; synthetic pdf-lib fixtures, 10 iterations, no date.

## Use it when

- You extract text with positions from many born-digital PDFs in Node.js
- You want paragraphs and bounding regions rather than raw text items

## Skip it when

- Your PDFs are scanned: it has no OCR and returns null
- You need pdf.js's rendering-level fidelity on unusual fonts and encodings

## How it is fast

Character extraction is done by the pure-Rust pdf_oxide parser and paragraphs are grouped natively, returning one structured object instead of pdf.js's per-glyph JavaScript objects; batches fan out across cores with Rayon.

## What it costs

- A native addon per platform

## Problems with the evidence

- Fixtures are generated with pdf-lib in a standard font, simpler than real-world PDFs
- The 7.8x batch ratio compares parallel sigocr with a sequential pdf.js-extract loop
- Speed comes from the pdf_oxide crate; this package is a thin binding

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Measured on Apple M3 Pro, Node.js v24.
>
> — [github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60f…](https://github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60fbed4/README.md)

> | **sigocr** (native) | 16.5ms | 0.08 | 1x | | pdf.js-extract (JS) | 71.0ms | 0.36 | **4.3x slower** | | pdf2json (JS) | 280ms | 1.40 | **17x slower** |
>
> — [github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60f…](https://github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60fbed4/README.md)

> | pdf-parse (JS) | 51.6ms | 0.26 | | unpdf (JS) | 63.9ms | 0.32 |
>
> — [github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60f…](https://github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60fbed4/README.md)

> | **sigocr.files** (native batch) | 17.2ms | 1x | | sigocr.pdf (sequential loop) | 97.3ms | **5.7x slower** | | pdf.js-extract (sequential loop) | 134.0ms | **7.8x slower** |
>
> — [github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60f…](https://github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60fbed4/README.md)

> ### Batch extraction - 100 x 3-page PDFs
>
> — [github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60f…](https://github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60fbed4/README.md)

> await generateDigitalPdf(200, "digital-200p.pdf");
>
> — [github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60f…](https://github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60fbed4/__test__/fixtures/generate.ts)

> pdf_oxide = "0.3"
>
> — [github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60f…](https://github.com/strazan/sigocr/blob/6697881094624e93d9c235adb5fb5181d60fbed4/Cargo.toml)

</details>

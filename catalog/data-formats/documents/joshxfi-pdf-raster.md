# pdf-raster (PDFium in a Rust napi-rs addon for PDF-to-image in Node.js and Bun, against pdfjs-dist)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (napi-rs) wrapping PDFium (C++)` · `MIT` · 🟢 active

> Node/Bun addon that rasterises PDFs with PDFium through a Rust napi-rs layer, 12.7-25.5x faster per page than pdfjs-dist with a canvas backend, a gain that comes from PDFium rather than Rust.

| | |
|---|---|
| **Beats** | pdfjs-dist 5.x (Mozilla pdf.js) rendering through @napi-rs/canvas or node-canvas, the usual JavaScript route to rasterise PDFs in Node |
| **Claimed result** | Apple M4, macOS 27, Bun 1.4.2, 300 DPI letter pages to PNG, one conversion at a time: text-20.pdf 10.08 ms/page vs 176.93 (pdfjs-dist + @napi-rs/canvas) and 256.88 (pdfjs-dist + node-canvas), 17.6x and 25.5x less total time; mixed-10.pdf 17.13 vs 218.30 and 299.05 ms/page, 12.7x and 17.5x. 0.2.0 vs 0.1.0 on text-20.pdf: PNG 28.3 to 97.4 pages/s, JPEG 14.1 to 59.7, WebP 36.8 to 96.1 |
| **Workload** | Rendering two generated PDFs (20 text pages; 10 pages alternating text and a 1200x900 image) at 300 DPI (2550x3300 pixels) to PNG |
| **Metric** | milliseconds per page and total conversion time (lower is better) |
| **Hardware** | Apple M4 (4 performance and 6 efficiency cores, 24 GB) |
| **OS** | macOS 27 |
| **Toolchain** | Bun 1.4.2; napi-rs 3, pdfium-render 0.8.37 with a bundled PDFium build |
| **Last commit** | 2026-10-07 |
| **Platforms** | Node.js 24+ and Bun on macOS, Linux (glibc and musl) and Windows, x64 and arm64; server only (no browsers or edge runtimes) |
| **Install** | npm install pdf-raster (published earlier as @omsimos/pdf-raster 0.1.x) |
| **Links** | [repository](https://github.com/joshxfi/pdf-raster) · [documentation](https://pdf-raster.omsimos.com) · [benchmark](https://github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329441107f5/README.md) |

## Verdict

The measured gap over pdf.js is large and reproducible from the repository (12.7-25.5x per page at 300 DPI), but the renderer doing the work is PDFium, Chromium's C++ engine; the Rust layer is a napi-rs wrapper that schedules pages and encodes images. Against this category's default (PDFium, MuPDF or Poppler used directly) it adds no rendering speed, and its PNGs are 2.5x larger than pdf.js's because of a faster compression setting.

**Why tier A:** First-party, with the benchmark harness and fixture generator in the repository and the machine, OS and runtime version stated.

## Use it when

- A Node or Bun server rasterises PDFs (thumbnails, previews, OCR input) with pdfjs-dist today

## Skip it when

- You render in the browser or an edge runtime: native addon only
- You already shell out to pdftoppm/MuPDF or use another PDFium binding; the renderer is the same class of engine
- Output size matters more than speed and you need PNG: use WebP, or recompress

## How it is fast

PDFium (C++) renders each page natively instead of pdf.js interpreting the PDF in JavaScript and drawing through a canvas shim. The Rust layer serialises access to PDFium (not thread-safe) and encodes pages to PNG, JPEG or WebP in parallel outside the PDFium lock with fast encoder settings.

## What it costs

- Ships a PDFium binary per platform
- PDFium is serialised behind a lock, so concurrent calls scale only through parallel encoding (97.4 to 105.8 pages/s with 4 calls)

## Problems with the evidence

- The speedup is PDFium vs pdf.js; the Rust code is binding and encoding glue
- PNG output is about 2.5x larger than pdf.js's (58.9 MB vs 23.4 MB for 20 pages), so encode work differs
- Measured under Bun; the package requires Node 24+ or Bun
- Single machine, first-party, synthetic fixtures

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> pdf-raster runs PDFium, the PDF engine from Chromium, inside a native addon written in Rust with napi-rs.
>
> — [github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329…](https://github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329441107f5/README.md)

> Measured on an Apple M4 (4 performance and 6 efficiency cores, 24 GB), macOS 27, Bun 1.4.2, rendering at 300 DPI (2550 × 3300 pixels per page) to PNG, one conversion at a time.
>
> — [github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329…](https://github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329441107f5/README.md)

> | pdf-raster                   | 10.08            | 17.13             |                          | | pdfjs-dist + @napi-rs/canvas | 176.93           | 218.30            | 17.6x / 12.7x slower     | | pdfjs-dist + node-canvas     | 256.88           | 299.05            | 25.5x / 17.5x slower     |
>
> — [github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329…](https://github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329441107f5/README.md)

> | PNG    | 97.4             | 105.8           |
>
> — [github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329…](https://github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329441107f5/README.md)

> > pdf-raster compresses PNGs with a fast setting, so its PNG files are about > 2.5 times larger than the ones pdfjs-dist writes (58.9 MB against 23.4 MB for > the 20 pages of `text-20.pdf`).
>
> — [github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329…](https://github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329441107f5/README.md)

> Compared with the published 0.1.0 on the same machine, 0.2.0 raised throughput on `text-20.pdf` from 28.3 to 97.4 pages per second for PNG, 14.1 to 59.7 for JPEG and 36.8 to 96.1 for WebP.
>
> — [github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329…](https://github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329441107f5/README.md)

> - Concurrent `convert()` calls are safe. PDFium is not thread-safe, so pages
>
> — [github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329…](https://github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329441107f5/README.md)

> pdfium-render = { version = "0.8.37", features = ["sync"] }
>
> — [github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329…](https://github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329441107f5/core/Cargo.toml)

> "pdfjs-dist": "^5.4.149"
>
> — [github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329…](https://github.com/joshxfi/pdf-raster/blob/710863321aad9bab2ff2641052f59329441107f5/benchmark/package.json)

</details>

# pdf-extract-rs (Python bindings to the pdf-extract/lopdf text extractor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3 over pdf-extract and lopdf)` · `MIT` · 🟢 active

> Alpha Rust PDF text extractor for Python, 5.5-8.8x faster than pypdf on six PDFs but no faster than PDFium on multi-page files.

| | |
|---|---|
| **Beats** | pypdf 7.3.1 (pypdfium2 5.15.2 also measured) |
| **Claimed result** | Median ms per PDF, pypdf / PDFium / Rust: PDF A (5 pages) 105.852 / 10.431 / 12.276 (8.62x vs pypdf); PDF C (2 pages) 18.415 / 2.559 / 3.327 (5.54x); PDF E (1 page) 3.542 / 2.135 / 0.401 (8.83x). README: 5.5–8.8x faster than pypdf; generated 3,000-page PDF 1,625 ms to 70 ms (23.1x) from the single-pass change |
| **Workload** | Full-text extraction of six real PDFs (15 pages total) from in-memory bytes |
| **Metric** | Median milliseconds per document over 20 runs |
| **Hardware** | Unnamed Apple Silicon Mac (macOS arm64) |
| **OS** | macOS |
| **Toolchain** | Python 3.11.10; pdf-extract 0.12.1 / lopdf 0.42.0 |
| **Measured** | 2026-12-09 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Wheels for Linux, macOS and Windows, Python 3.10+ |
| **Install** | pip install pdf-extract-rs |
| **Links** | [repository](https://github.com/a-agmon/pdf-extract-rs) · [documentation](https://pypi.org/project/pdf-extract-rs/) · [benchmark](https://github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015da11709cdccf/docs/findings.md) |

## Verdict

The 5.5-8.8x over pypdf holds on the published per-document medians (e.g. 105.852 vs 12.276 ms on a 5-page PDF), with fresh parsing of preloaded bytes on both sides and versions stated. Against PDFium, the usual fast default, there is no gain on multi-page files: PDFium was faster on the 5-, 4- and 2-page documents (10.431 vs 12.276 ms on the 5-page one) and the Rust engine won only on the two 1-page files. The corpus is six private PDFs totalling 15 pages, and the README warns that Hebrew text comes out reversed and that it measures speed, not text quality.

**Why tier C:** First-party with versions and the harness public, but the six PDFs are private and the machine is only 'macOS arm64'.

## Use it when

- You use pypdf for plain text extraction and want a drop-in speedup without a C dependency

## Skip it when

- You can use pypdfium2: it was as fast or faster on multi-page files
- Right-to-left text such as Hebrew, which comes out reversed
- You need OCR or table reconstruction

## How it is fast

Parsing and text extraction run in Rust (lopdf and pdf-extract) outside the GIL in a single pass over the page tree, instead of pypdf's pure-Python content-stream interpreter.

## What it costs

- Alpha status; password-protected PDFs unsupported

## Problems with the evidence

- Six private PDFs, 15 pages total
- Speed only; text quality differs between engines

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> The Rust prototype was **5.5–8.8x faster than pypdf** on this corpus. PDFium had similar aggregate latency.
>
> — [github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015…](https://github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015da11709cdccf/README.md)

> The current engine returns Hebrew words in reversed character order relative to pypdf on the benchmark corpus.
>
> — [github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015…](https://github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015da11709cdccf/README.md)

> a generated 3,000-page PDF improved from **1,625 ms to 70 ms (23.1x)** with identical output
>
> — [github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015…](https://github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015da11709cdccf/README.md)

> | PDF A | 5 | 105.852 | 10.431 | 12.276 | 8.62x |
>
> — [github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015…](https://github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015da11709cdccf/docs/findings.md)

> | PDF C | 2 | 18.415 | 2.559 | 3.327 | 5.54x |
>
> — [github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015…](https://github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015da11709cdccf/docs/findings.md)

> | PDF E | 1 | 3.542 | 2.135 | 0.401 | 8.83x |
>
> — [github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015…](https://github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015da11709cdccf/docs/findings.md)

> Python 3.11.10, macOS arm64, pypdf 7.3.1, pypdfium2 5.15.2, Rust pdf-extract 0.12.1 / lopdf 0.42.0.
>
> — [github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015…](https://github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015da11709cdccf/docs/findings.md)

> Measured locally on 9 December 2026
>
> — [github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015…](https://github.com/a-agmon/pdf-extract-rs/blob/7310e58f2240f559ee46bbda4015da11709cdccf/docs/findings.md)

</details>

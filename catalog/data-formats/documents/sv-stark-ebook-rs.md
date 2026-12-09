# ebook-rs (e-book conversion library and CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust with PyO3 and WASM bindings` · `MIT` · 🟢 active

> Rust e-book converter with Python bindings; 5-18x faster than Calibre ebook-convert per file in its own runs, which time single small books where Calibre's process startup weighs heavily.

| | |
|---|---|
| **Beats** | Calibre 9.18's ebook-convert (Python), plus the KFX Input/Output plugins and Kindle Previewer for KFX |
| **Claimed result** | DOCX to EPUB 0.16s vs 2.95s (18.1x); TXT to EPUB 0.11s vs 1.98s (17.8x); CBZ to EPUB (21 MB) 0.83s vs 12.87s (15.5x); MOBI to EPUB 0.27s vs 2.19s (8.0x); RTF to EPUB 0.58s vs 2.86s (4.9x); EPUB to PDF 0.26s vs 15.62s (60.3x); EPUB to KFX 0.31s vs 60.99s (~195x) |
| **Workload** | Converting one sample book (Alice in Wonderland in 15+ formats; a 21 MB CBZ comic) to and from EPUB 3 |
| **Metric** | Wall-clock conversion time, median of 3 runs |
| **Hardware** | AMD Ryzen 9 (model not stated), PCIe 4.0 NVMe |
| **OS** | Windows 11 |
| **Toolchain** | ebook-rs v0.19.0 --release; Calibre 9.18 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Rust crate and CLI; Python package; WASM |
| **Install** | cargo add ebook-rs (Python: pip install ebook-rs) |
| **Links** | [repository](https://github.com/sv-stark/ebook-rs) · [documentation](https://docs.rs/ebook-rs) · [benchmark](https://github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d3694fdd04b/README.md) |

## Verdict

Every row converts one small book (Alice in Wonderland, about 1 MB in each format; one 21 MB comic), three runs, on a loosely described Windows machine, and no benchmark script is in the repository. ebook-convert starts a full Calibre Python process per call, so on a one-second book much of its 1.25-3 s is likely fixed startup rather than conversion work, and the 60x EPUB-to-PDF and 195x EPUB-to-KFX rows compare against Calibre's Qt WebEngine layout and the Kindle Previewer toolchain. 'Fully Matched' parity is self-assessed. The README itself notes the comparison is a handful of samples on one machine.

**Why tier C:** First-party; versions of both tools and the OS are given, the CPU only as AMD Ryzen 9, and the measurement script is not published.

## Use it when

- Batch conversion of many books in a pipeline, where per-file process startup adds up

## Skip it when

- Conversions that depend on Calibre's layout fidelity, heuristics and plugins (PDF output through Qt WebEngine, KFX via Kindle Previewer)

## How it is fast

A single native binary parses and writes each format directly, with no Python interpreter or Qt startup per conversion and no HTML rendering engine in the pipeline.

## What it costs

- Narrower feature set than Calibre (no GUI, library management or plugin ecosystem)

## Problems with the evidence

- One sample book per format, three runs
- No benchmark script published
- Calibre timings include process startup
- Output parity is self-reported

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Empirically measured 3-run median conversion benchmark on **ebook-rs v0.19.0** (`--release`) vs **Calibre 9.18** (`ebook-convert` / `KFX Input 2.34.2` / `KFX Output` + Kindle Previewer) on Windows 11 / AMD Ryzen 9 / PCIe 4.0 NVMe:
>
> — [github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d369…](https://github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d3694fdd04b/README.md)

> | **DOCX → EPUB** | *Alice in Wonderland (DOCX)* | **0.16s** ⚡ | 2.95s | **18.1× Faster** |
>
> — [github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d369…](https://github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d3694fdd04b/README.md)

> | **TXT → EPUB** | *Alice in Wonderland (TXT)* | **0.11s** ⚡ | 1.98s | **17.8× Faster** |
>
> — [github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d369…](https://github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d3694fdd04b/README.md)

> | **CBZ → EPUB** | *Jumbo Comics 099 (21 MB CBZ)* | **0.83s** ⚡ | 12.87s | **15.5× Faster** |
>
> — [github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d369…](https://github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d3694fdd04b/README.md)

> | **MOBI → EPUB** | *Alice in Wonderland (MOBI)* | **0.27s** ⚡ | 2.19s | **8.0× Faster** |
>
> — [github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d369…](https://github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d3694fdd04b/README.md)

> | **RTF → EPUB** | *Alice in Wonderland (RTF)* | **0.58s** ⚡ | 2.86s | **4.9× Faster** |
>
> — [github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d369…](https://github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d3694fdd04b/README.md)

> | **EPUB → KFX** | *Alice in Wonderland (EPUB 3)* | **0.31s** ⚡ | 60.99s *(KFX Output + KP3)* | **~195× Faster** |
>
> — [github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d369…](https://github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d3694fdd04b/README.md)

> | **EPUB → PDF** | *Alice in Wonderland (EPUB 3)* | **0.26s** ⚡ | 15.62s *(Qt WebEngine)* | **60.3× Faster** |
>
> — [github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d369…](https://github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d3694fdd04b/README.md)

> | **TXTZ → EPUB** | *Alice in Wonderland (TXTZ)* | **0.14s** ⚡ | 1.25s | **9.1× Faster** |
>
> — [github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d369…](https://github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d3694fdd04b/README.md)

> The Calibre comparison covers a handful of samples on one machine and is not a general performance guarantee.
>
> — [github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d369…](https://github.com/sv-stark/ebook-rs/blob/db75e842606f00ec416396291e0e3d3694fdd04b/README.md)

</details>

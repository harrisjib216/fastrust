# BetterOffice (Rust-native DOCX, XLSX and PPTX engines)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (WebAssembly, npm and Python packages)` · `Apache-2.0` · 🟢 active

> Rust OOXML engines that render DOCX 2.3x and PPTX 7.3x faster than headless LibreOffice per file, startup included, on a 5,700-file corpus.

| | |
|---|---|
| **Beats** | LibreOffice 26.2.3.2 headless CLI (official Linux build): writer_png_Export, impress_png_Export and Calc recalculation |
| **Claimed result** | DOCX render (avg) 248 ms vs 575 ms; PPTX render 233 ms vs 1701 ms; XLSX recalc 274 ms vs 1103 ms (all including process startup) |
| **Workload** | Per document: start a fresh process, import the file, lay out and rasterize page or slide one to a 96 DPI PNG (DOCX, PPTX), or import, recalculate and export a workbook (XLSX); mean of per-document means over the documents every engine completed in every trial. |
| **Metric** | wall time per file (mean) |
| **Hardware** | GitHub-hosted runner |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | Rust release profile (opt-level=3, thin LTO); LibreOffice 26.2.3.2 |
| **Measured** | 2026 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS, Windows, browsers (WebAssembly) |
| **Install** | cargo add betteroffice-docx (or -xlsx, -pptx); npm and PyPI packages |
| **Links** | [repository](https://github.com/openooxml/betteroffice) · [documentation](https://docs.betteroffice.dev) · [benchmark](https://github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef934b1e6f8199ad/README.md) |

## Verdict

The CI-generated README table over a 1,776-DOCX, 656-PPTX and 3,297-XLSX corpus reports an average 248 ms vs 575 ms to render a DOCX's first page, 233 ms vs 1701 ms for a PPTX's first slide, and 274 ms vs 1103 ms to recalculate an XLSX, with BetterOffice also scoring higher SSIM against Microsoft Office renders. The harness is careful: a discarded warm-up, then timed fresh processes per engine and document in rotated order, isolated LibreOffice profiles, failed trials dropping the document from every engine's mean, and recalc timing only on workbooks every engine computes correctly. Both sides' times include process startup, which is a large share of LibreOffice's, so the gap applies to one-shot CLI conversion rather than to a resident LibreOffice server; the timed path is BetterOffice's native rasterizer at 96 DPI, not the browser renderer its fidelity scores come from; and runs are on GitHub-hosted runners.

**Why tier C:** First-party, though the harness, release profile (opt-level=3, thin LTO), pinned LibreOffice build and CI runs are public; the runner hardware is GitHub-hosted and not named, and the timed renderer differs from the one scored for fidelity.

## Use it when

- Server-side thumbnailing, previewing or PDF/PNG conversion of Office files without running LibreOffice
- Recalculating XLSX workbooks headlessly

## Skip it when

- You keep a resident LibreOffice (UNO) server warm: the measured gap includes LibreOffice's process startup

## How it is fast

A purpose-built Rust import, layout and rasterization pipeline for OOXML only, started as a small native executable, against LibreOffice's general-purpose office suite with its much heavier startup and import filters.

## What it costs

- OOXML only; no ODF or legacy binary Office formats

## Problems with the evidence

- Times include process startup for both engines
- Timed path is the native rasterizer at 96 DPI; fidelity scores come from the browser renderer

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> average time per file, lower is better: DOCX Render time (avg) 248 ms vs 575 ms, PPTX Render time (avg) 233 ms vs 1701 ms, XLSX Recalc time (avg) 274 ms vs 1103 ms.
>
> — [github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef93…](https://github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef934b1e6f8199ad/README.md)

> on a corpus of 1776 DOCX, 3297 XLSX and 656 PPTX files.
>
> — [github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef93…](https://github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef934b1e6f8199ad/README.md)

> LibreOffice (26.2.3.2)
>
> — [github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef93…](https://github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef934b1e6f8199ad/README.md)

> The driver discards one warmup per engine/document, then starts five fresh processes per engine, rotating execution order. Timings include process startup and file I/O
>
> — [github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef93…](https://github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef934b1e6f8199ad/scripts/office-quality/README.md)

> Both BetterOffice executables use the same `native/main.rs` host, compiled in release mode (`opt-level=3`, thin LTO)
>
> — [github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef93…](https://github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef934b1e6f8199ad/scripts/office-quality/README.md)

> LibreOffice uses the official prebuilt Linux 26.2.3.2 release, verified against its pinned SHA-256, on Ubuntu 24.04.
>
> — [github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef93…](https://github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef934b1e6f8199ad/scripts/office-quality/README.md)

> BetterOffice fidelity still measures the browser renderer at 150 DPI. Native timings exercise the Rust rasterizer at 96 DPI
>
> — [github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef93…](https://github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef934b1e6f8199ad/scripts/office-quality/README.md)

> The shard timing means cover the same workbooks for which every engine matches every reference result on every trial.
>
> — [github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef93…](https://github.com/openooxml/betteroffice/blob/1e67cb219bb8e42007be1c50ef934b1e6f8199ad/scripts/office-quality/README.md)

</details>

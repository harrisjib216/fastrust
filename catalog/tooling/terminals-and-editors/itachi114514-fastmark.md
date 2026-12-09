# Fastmark (native Markdown editor and viewer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (file I/O and Markdown parsing with pulldown-cmark) with a C++ Qt/KDE editor and preview` · `MIT` · 🟢 active

> Native Qt Markdown editor with a Rust parsing core; first rendered preview about 5x sooner than Typora and 6.5x to 11.6x sooner than VS Code in its Linux harness (derived from page data).

| | |
|---|---|
| **Beats** | Desktop Markdown editors on Linux: Typora 1.14.9, Obsidian, VS Code 1.149.0 and MarkText (Electron), plus ghostwriter, Apostrophe, Zettlr, ReText and Marker |
| **Claimed result** | Median launch to first rendered preview, 3 runs each: 4 KiB file Fastmark 156.5 ms vs Typora 800.4 ms, VS Code 1812.0 ms, Marker 475.7 ms; 2 MiB file Fastmark 737.2 ms vs Obsidian 1323.5 ms, VS Code 4792.1 ms (Typora showed no preview). README: 67.1%, 71.2%, 68.2% and 44.3% shorter than the next fastest editor at 4 KiB, 64 KiB, 512 KiB and 2 MiB; Fastmark first-page PSS 42.6 MiB vs 1483.8 MiB for VS Code at 4 KiB. |
| **Workload** | Opening Markdown documents of 4 KiB, 64 KiB, 512 KiB and 2 MiB (bilingual text, tables, code, images) in a fresh process under Xvfb until the first rendered page and the end of the document are visible |
| **Metric** | launch-to-preview time (ms, median of 3), jump-to-end time, process-tree PSS |
| **Hardware** | AMD Ryzen 9 9950X (16 cores) |
| **OS** | Arch Linux, kernel 7.3.6-zen1 |
| **Measured** | 2026-12-04 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | yay -S fastmark on Arch Linux, or build from source |
| **Links** | [repository](https://github.com/itachi114514/fastmark) · [documentation](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/benchmarks/markdown-preview.en.md) · [benchmark](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/README.en.md) |

## Verdict

The published medians back the claim: launch to first rendered preview took 156.5 ms against 475.7 ms for the next fastest (Marker), 800.4 ms for Typora and 1812.0 ms for VS Code on a 4 KiB file, and 737.2 ms against 1323.5 ms (Obsidian) and 4792.1 ms (VS Code) on 2 MiB, where Typora, MarkText and Marker never showed a preview. The lead comes mainly from a native Qt/C++ UI against Electron and web-view editors; the Rust part is file I/O and Markdown parsing.

**Why tier C:** First-party, but thorough: the harness (scripts/benchmarks/bench-editors.py), raw samples, editor versions, input hashes, CPU, kernel and OS are published; three runs per editor and size, and no Rust or Qt toolchain versions are given.

## Use it when

- You open large Markdown files that Electron editors render slowly or refuse (Typora reported the 2 MiB file as too large)
- You want a light editor with live preview and math on Linux

## Skip it when

- You depend on Obsidian's or VS Code's plugin ecosystems, or Typora's WYSIWYG editing
- Your documents are small and your editor already opens them in well under a second

## How it is fast

No browser engine: the Rust side reads the file and parses Markdown with pulldown-cmark, and the preview is drawn natively in Qt rather than in an Electron or web view, so start-up, layout of large documents and memory are those of a small native app.

## What it costs

- Fewer features and plugins than the established editors
- Raw HTML in Markdown is shown as text rather than rendered

## Problems with the evidence

- Three runs per editor and size on one machine
- The speed comes mostly from a native Qt/C++ UI, not from the Rust code
- The published baseline ran Fastmark in split view; current versions open in full-page preview
- Several editors failed to complete the larger inputs, so 'next fastest' compares against different editors at different sizes

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> For 4 KiB, 64 KiB, 512 KiB and 2 MiB files, Fastmark’s median time to first preview was 67.1%, 71.2%, 68.2% and 44.3% shorter, respectively, than the next fastest editor shown at each size.
>
> — [github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4…](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/README.en.md)

> | **Fastmark** | **3/3** | **91.8** | **156.5** | **9.9** | **42.6** | **42.6** | **99.8** | **120.0** |
>
> — [github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4…](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/README.en.md)

> | Typora | 3/3 | 305.4 | 800.4 | 367.7 | 596.1 | 618.8 | 1002.4 | 1200.0 |
>
> — [github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4…](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/README.en.md)

> | VS Code | 3/3 | 183.8 | 1812.0 | 180.5 | 1483.8 | 1625.9 | 2432.6 | 4700.0 |
>
> — [github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4…](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/README.en.md)

> | Marker | 3/3 | 203.8 | 475.7 | 26.6 | 373.1 | 372.8 | 593.6 | 550.0 |
>
> — [github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4…](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/README.en.md)

> | **Fastmark** | **3/3** | **91.7** | **737.2** | **10.2** | **141.6** | **141.6** | **198.6** | **710.0** |
>
> — [github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4…](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/README.en.md)

> | Obsidian | 0/3 | 270.2 | 1323.5 | — | 982.7 | — | 1334.1 | 3120.0 |
>
> — [github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4…](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/README.en.md)

> | VS Code | 3/3 | 183.6 | 4792.1 | 514.9 | 3426.3 | 3420.7 | 4388.9 | 10550.0 |
>
> — [github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4…](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/README.en.md)

> | Typora | 0/3 | 255.1 | — | — | — | — | — | — |
>
> — [github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4…](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/README.en.md)

> "cpu": "AMD Ryzen 9 9950X 16-Core Processor",   "os": "Arch Linux",
>
> — [github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4…](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/benchmarks/render-linux/environment.json)

> Typora displayed a message that the same file was too large to render.
>
> — [github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4…](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/benchmarks/markdown-preview.en.md)

> The Rust file I/O and Markdown parser are in src/. The Qt/KDE editor and preview are in native/.
>
> — [github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4…](https://github.com/itachi114514/fastmark/blob/9ad229b940cc72b77a3a7cd7883a4b4c1cf7007a/docs/README.en.md)

</details>

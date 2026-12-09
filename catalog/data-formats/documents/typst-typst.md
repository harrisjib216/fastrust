# Typst (typesetting system and compiler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Markup-based typesetting system with incremental compilation; independent users measured 27x faster than XeLaTeX on a small Pandoc document and 18 minutes cut to 1 on a 2000-page report.

| | |
|---|---|
| **Beats** | LaTeX: XeLaTeX through Pandoc in one test, pdflatex and lualatex in a production PDF pipeline |
| **Claimed result** | Pandoc, four-page toy document: Typst engine 356.5 ms vs XeLaTeX 9.653 s, 27.07 times faster. Zerodha's contract-note pipeline: 2 to 3 times faster than LaTeX on small files; a 2000-page contract note about 1 minute with Typst vs 18 minutes with lualatex |
| **Workload** | (1) pandoc input.md to PDF with --pdf-engine typst vs --pdf-engine xelatex, a Markdown document producing four PDF pages without citations, hyperfine --warmup 1, 10 runs each. (2) Generating per-client trade contract notes (mostly tables, up to thousands of pages) from templates in a batch pipeline that previously used pdflatex and then lualatex. |
| **Metric** | time (wall clock per compile) |
| **Toolchain** | Pandoc 3.0 or later (native Typst support); Typst, XeLaTeX and lualatex versions not stated |
| **Measured** | 2025-10-25 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS and Windows binaries; the compiler is also a library crate and runs in WebAssembly (the typst.app web editor) |
| **Install** | cargo install --locked typst-cli, or a package manager (brew install typst, winget install --id Typst.Typst) or release binary |
| **Links** | [repository](https://github.com/typst/typst) · [documentation](https://typst.app/docs/) · [benchmark](https://slhck.info/software/2025/10/25/typst-pdf-generation-xelatex-alternative.html) |

## Verdict

Two independent users who switched from LaTeX report Typst compiling far faster: a hyperfine run of Pandoc on a four-page Markdown document took 356.5 ms with Typst as the PDF engine against 9.653 s with XeLaTeX (27.07 times faster), and the engineering team of the broker Zerodha, whose batch pipeline produces 1.5+ million contract-note PDFs in about 25 minutes, measured 2 to 3 times faster compiles of small files and about 1 minute against 18 minutes with lualatex for a 2000-page table-heavy document. Typst's README claims only "fast compile times" and publishes no figures of its own.

**Why tier B:** Both measurements are by users independent of the Typst developers, and the Pandoc one gives the exact hyperfine command and output; neither states the hardware or the Typst and TeX versions, and the production figures are approximate with no published test files.

## Use it when

- Generating PDFs from data or Markdown in a pipeline (reports, invoices, statements), where LaTeX start-up and reruns dominate
- Very long, table-heavy documents that strain TeX's memory and run time
- Writing with a live preview, where incremental recompilation keeps refreshes short

## Skip it when

- A publisher or venue requires LaTeX sources or a specific LaTeX class
- You depend on specialised LaTeX packages that have no Typst equivalent yet

## How it is fast

Typst is a single native binary that typesets in one invocation: references, counters and the table of contents are resolved by re-running layout internally until it converges, instead of rerunning the whole TeX engine across .aux files as LaTeX toolchains do. Its compiler memoizes pure functions with the comemo crate, so in watch mode and in the web editor only the parts affected by an edit are laid out again.

## What it costs

- A different markup language: LaTeX documents and templates must be ported
- A smaller package ecosystem than CTAN

## Problems with the evidence

- Neither source states the hardware or the Typst and TeX versions; the production figures are approximate ("approximately 1 minute")
- The 27x figure is for a four-page toy document whose run is dominated by XeLaTeX start-up and font loading; pdfLaTeX usually starts faster than XeLaTeX, so the gap against it would be smaller
- Both comparisons port the document to Typst, so the two engines did not typeset identical layouts
- Typst's own developers publish no comparative figures in the repository; their incremental-compilation measurements are in theses published as PDFs

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> hyperfine --warmup 1 \ 'pandoc input.md --output output.pdf --pdf-engine typst' \ 'pandoc input.md --output output.pdf --pdf-engine xelatex'
>
> — [slhck.info/software/2025/10/25/typst-pdf-generation-xelatex-alterna…](https://slhck.info/software/2025/10/25/typst-pdf-generation-xelatex-alternative.html)

> Benchmark 1: pandoc ... --pdf-engine typst Time (mean ± σ): 356.5 ms ± 3.8 ms [User: 261.3 ms, System: 90.2 ms]
>
> — [slhck.info/software/2025/10/25/typst-pdf-generation-xelatex-alterna…](https://slhck.info/software/2025/10/25/typst-pdf-generation-xelatex-alternative.html)

> Benchmark 2: pandoc ... --pdf-engine xelatex Time (mean ± σ): 9.653 s ± 0.121 s [User: 9.146 s, System: 0.551 s]
>
> — [slhck.info/software/2025/10/25/typst-pdf-generation-xelatex-alterna…](https://slhck.info/software/2025/10/25/typst-pdf-generation-xelatex-alternative.html)

> pandoc ... --pdf-engine typst ran 27.07 ± 0.44 times faster than pandoc ... --pdf-engine xelatex
>
> — [slhck.info/software/2025/10/25/typst-pdf-generation-xelatex-alterna…](https://slhck.info/software/2025/10/25/typst-pdf-generation-xelatex-alternative.html)

> And all using a toy document outputting just four PDF pages without citations.
>
> — [slhck.info/software/2025/10/25/typst-pdf-generation-xelatex-alterna…](https://slhck.info/software/2025/10/25/typst-pdf-generation-xelatex-alternative.html)

> Performance : In our benchmarks, Typst performed be 2 to 3 times faster than LaTeX when compiling small files to PDF. For larger documents, such as those with tables extending over thousands of pages, Typst dramatically outperforms lualatex. A 2000-page contract note takes approximately 1 minute to compile with Typst, in stark contrast to lualatex’s 18 minutes.
>
> — [zerodha.tech/blog/1-5-million-pdfs-in-25-minutes](https://zerodha.tech/blog/1-5-million-pdfs-in-25-minutes)

> we had a breakthrough using LaTeX instead of HTML and generating PDFs using pdflatex .
>
> — [zerodha.tech/blog/1-5-million-pdfs-in-25-minutes](https://zerodha.tech/blog/1-5-million-pdfs-in-25-minutes)

> - Fast compile times thanks to incremental compilation
>
> — [github.com/typst/typst/blob/6415fd743fd4daa85c4edf07106a30aaebc944b…](https://github.com/typst/typst/blob/6415fd743fd4daa85c4edf07106a30aaebc944bf/README.md)

> Luckily we have [`comemo`], a system for incremental compilation which does   most of the hard work in the background.
>
> — [github.com/typst/typst/blob/6415fd743fd4daa85c4edf07106a30aaebc944b…](https://github.com/typst/typst/blob/6415fd743fd4daa85c4edf07106a30aaebc944bf/README.md)

> 1.5+ million PDFs in 25 minutes
>
> — [zerodha.tech/blog/1-5-million-pdfs-in-25-minutes](https://zerodha.tech/blog/1-5-million-pdfs-in-25-minutes)

</details>

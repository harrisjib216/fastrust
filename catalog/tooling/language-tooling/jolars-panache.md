# Panache (Markdown/Quarto/R Markdown formatter, linter and language server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust formatter, linter and LSP for Markdown, Quarto and R Markdown; about 20-30x faster than Prettier and Pandoc per file, largely from start-up time.

| | |
|---|---|
| **Beats** | Prettier (prettier --parser markdown), the usual Markdown formatter, and Pandoc's markdown-to-markdown round trip |
| **Claimed result** | Forum: medium document panache 5.8 ms vs Prettier 133.9 ms (23.0) and Pandoc 56.6 ms (9.7). Repository data, Pandoc manual (304665 bytes): 18.3264 ms vs Prettier 556.9698 ms vs Pandoc 375.1729 ms; Pandoc test-suite file (9207 bytes): 3.7183 ms vs 135.9196 ms vs 44.5670 ms |
| **Workload** | Format one Markdown or Quarto document per fresh process (panache format, prettier --parser markdown, pandoc -f markdown -t markdown) over six pinned documents from 9 KB to 304 KB, timed with hyperfine |
| **Metric** | mean wall time per document (hyperfine, includes process start-up) |
| **Hardware** | AMD Ryzen 7 8700G |
| **OS** | Linux x86_64 |
| **Toolchain** | panache 3.20.0 (release profile with thin LTO, codegen-units = 1), prettier 3.9.6, pandoc 3.14 |
| **Measured** | 2026-12-07 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS and Windows binaries; VS Code/Positron extension and a pre-commit hook |
| **Install** | cargo install --locked panache, brew install panache, or pipx install panache-cli |
| **Links** | [repository](https://github.com/jolars/panache) · [documentation](https://panache.bz/) · [benchmark](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/docs/guide/performance_data.json) |

## Verdict

The forum announcement's 23.0x over Prettier and 9.7x over Pandoc on a medium document holds up in the repository's current hyperfine data: on the 304 KB Pandoc manual Panache averages 18.3264 ms against Prettier's 556.9698 ms and Pandoc's 375.1729 ms (about 30x and 20x), and on a 9 KB file 3.7183 ms against 135.9196 ms and 44.5670 ms (derived from page data). Every run is a fresh process, so on small files most of the gap is Node.js and Pandoc start-up rather than formatting work.

**Why tier A:** First-party, but the comparison script, pinned document corpus and raw hyperfine results (with CPU, OS and every tool's version) are committed.

## Use it when

- You format or lint Quarto, R Markdown or Pandoc-flavoured Markdown in pre-commit hooks or CI, where per-file process start-up adds up
- You want format-on-save in the editor that understands fenced divs, Pandoc tables and citations

## Skip it when

- Your repository already runs Prettier for everything and its Markdown output style is what you want
- You need Pandoc's exact markdown writer output, which Panache does not reproduce

## How it is fast

A native binary starts in a few milliseconds where Prettier pays for Node.js start-up and Pandoc for its Haskell runtime; past that, Panache parses into a lossless syntax tree in one pass (rust-analyzer-style) and prints from it, and the gap still reaches about 20x on the 300 KB Pandoc manual, where start-up matters less.

## What it costs

- Opinionated output; a switch from Prettier will reformat existing files
- Code-block formatting delegates to external tools (air, ruff, prettier) that you install separately

## Problems with the evidence

- Every timing includes process start-up, which dominates for small files (Panache about 4 ms, Prettier over 130 ms even on 9 KB)
- The tools apply different formatting policies, so the work is not identical; Pandoc's markdown round trip is a converter, not a formatter
- First-party measurements on one machine

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> Panache is also fast by virtue of being written in Rust and formats 5000+ line files in around 10 milliseconds. Here is just one benchmark on a medium-sized document.
>
> — [forum.posit.co/t/announcing-panache-a-language-server-formatter-and…](https://forum.posit.co/t/announcing-panache-a-language-server-formatter-and-linter-for-quarto-pandoc-and-r-markdown/210706)

> panache 5.8 1.0 Prettier 133.9 23.0 Pandoc 56.6 9.7
>
> — [forum.posit.co/t/announcing-panache-a-language-server-formatter-and…](https://forum.posit.co/t/announcing-panache-a-language-server-formatter-and-linter-for-quarto-pandoc-and-r-markdown/210706)

> "host": {"os": "linux", "arch": "x86_64", "cpu": "AMD Ryzen 7 8700G w/ Radeon 780M Graphics"}
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/docs/guide/performance_data.json)

> {"id":"pandoc_manual","name":"Pandoc Manual (large reference doc)","file":"pandoc_manual.md","size_bytes":304665,"lines":8149,"iterations":3}
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/docs/guide/performance_data.json)

> {"document":"pandoc_manual","formatter":"panache","mean_ms":18.3264
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/docs/guide/performance_data.json)

> {"document":"pandoc_manual","formatter":"prettier","mean_ms":556.9698
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/docs/guide/performance_data.json)

> {"document":"pandoc_manual","formatter":"pandoc","mean_ms":375.1729
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/docs/guide/performance_data.json)

> {"id":"pandoc_testsuite","name":"Pandoc Testsuite Fixture (9 KB)","file":"pandoc_testsuite.md","size_bytes":9207
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/docs/guide/performance_data.json)

> {"document":"pandoc_testsuite","formatter":"panache","mean_ms":3.7183
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/docs/guide/performance_data.json)

> {"document":"pandoc_testsuite","formatter":"prettier","mean_ms":135.9196
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/docs/guide/performance_data.json)

> {"document":"pandoc_testsuite","formatter":"pandoc","mean_ms":44.5670
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/docs/guide/performance_data.json)

> "prettier": {"version": "3.9.6"},       "pandoc":   {"version": "3.14"},
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/docs/guide/performance_data.json)

> [prettier]="prettier --parser markdown $DOCS_DIR/$file"
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/benches/compare_all.sh)

> [pandoc]="pandoc $DOCS_DIR/$file -f markdown -t markdown"
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/benches/compare_all.sh)

> Each command formats one document in a fresh process, so the timings include startup overhead.
>
> — [github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba…](https://github.com/jolars/panache/blob/a2f0c42d0090f592331f74f6252d77e96dba1b67/docs/guide/performance.qmd)

</details>

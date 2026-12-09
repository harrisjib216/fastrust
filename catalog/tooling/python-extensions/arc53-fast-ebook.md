# fast-ebook (EPUB library for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 extension for Python), with a CLI` · `MIT` · 🟢 active

> An EPUB reader, writer and Markdown converter for Python with an ebooklib-compatible API; its own numbers put reads about 2x and writes 3.6x to 6.2x ahead of ebooklib, without published scripts.

| | |
|---|---|
| **Beats** | ebooklib 0.20 (pure Python on lxml), with html2text for the Markdown conversion |
| **Claimed result** | README: War and Peace (1.8 MB EPUB) to Markdown, ebooklib + html2text 375 ms vs fast-ebook 56 ms, 6.7x; read and extract every chapter 3x, get_item_with_id 78x. Benchmark page, ebooklib vs fast-ebook: read War and Peace (374 items) 26.6ms vs 14.5ms eager (1.8x) or 1.5ms lazy (17.9x); multi-chapter (7 items) 0.30ms vs 0.14ms (2.1x); write 5 chapters 1.39ms vs 0.39ms (3.6x), 100 chapters 20.28ms vs 3.27ms (6.2x); batch read of 100 EPUBs 25.06ms sequential vs 11.90ms (2.1x) or 6.20ms with 4 workers (4.0x); Markdown, Python regex (old) 233ms vs Rust to_markdown() 71ms (3.3x) |
| **Workload** | Reading, writing and converting EPUB files from Python: opening a 2-item, a 7-item and a 374-item book (War and Peace), writing books of 5 to 100 chapters, reading batches of 4 to 100 EPUBs, and converting War and Peace to a single Markdown document. |
| **Metric** | time |
| **Hardware** | Apple M-series (model not stated) |
| **OS** | macOS (implied by the hardware; not stated) |
| **Toolchain** | maturin develop --release; the crate's release profile sets lto = true and codegen-units = 1; rustc and Python versions not stated |
| **Measured** | 2026 |
| **Last commit** | 2026-04-12 |
| **Platforms** | CPython wheels from PyPI; a standalone CLI binary |
| **Install** | pip install fast-ebook |
| **Links** | [repository](https://github.com/arc53/fast-ebook) · [documentation](https://pypi.org/project/fast-ebook/) · [benchmark](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/docs/benchmarks.md) |

## Verdict

The benchmark page has fast-ebook reading EPUBs 1.8x to 2.1x faster and writing them 3.6x to 6.2x faster than ebooklib, which is plausible for a Rust core. But no benchmark script is published, the README's headline (375 ms vs 56 ms, 6.7x, against ebooklib + html2text) does not match the benchmark page, whose Markdown table compares against the project's own earlier Python regex converter (233 ms vs 71 ms), and the largest read figure (17.9x) is lazy mode, which skips extracting content until it is asked for.

**Why tier C:** First-party; the machine is given only as 'Apple M-series' with a release build, and the scripts behind the numbers are not in the repository.

## Use it when

- Batch-processing many EPUBs from Python, where parallel reads with the GIL released help
- Converting EPUBs to Markdown for indexing or LLM pipelines, without a separate HTML-to-text step
- Existing ebooklib code: the API mirrors it, so the import is often the only change

## Skip it when

- You need ebooklib's plugin hooks or lxml-level access to the documents
- Reading a handful of small books: the gap is fractions of a millisecond

## How it is fast

The ZIP container is read with the zip crate and the OPF, NCX and XHTML with roxmltree in Rust; output XML is written directly rather than through a DOM, batch reads run on rayon with the GIL released, and an optional lazy mode defers extracting item content until get_content() is called.

## What it costs

- A compiled extension: platforms without a wheel need a Rust toolchain to build it
- Parity with ebooklib is stated for the project's test fixtures; behaviour on malformed EPUBs may differ

## Problems with the evidence

- No benchmark script is in the repository, so the figures can't be rerun
- The README's Markdown headline (375 ms vs 56 ms, 6.7x, against ebooklib + html2text) and the benchmark page (233 ms vs 71 ms, 3.3x, against an earlier Python regex converter in this project) measure different baselines and disagree on fast-ebook's own time
- The 17.9x read figure is lazy mode, which leaves content extraction for later; the like-for-like eager read is 1.8x
- The README's 3x and 78x figures for chapter extraction and get_item_with_id do not appear on the benchmark page
- The memory row (99.7 KB vs 3.7 KB) is for a 7-item book, and how it was measured is not stated; Python-level tracers do not see memory the Rust core allocates

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Converting **War and Peace** (1.8 MB EPUB) to a single markdown document:
>
> — [github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8ce…](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/README.md)

> | ebooklib + html2text | 375 ms | baseline | | **fast-ebook `book.to_markdown()`** | **56 ms** | **6.7x faster** |
>
> — [github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8ce…](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/README.md)

> Other operations on the same book — read+extract every chapter is **3x** faster, `get_item_with_id` is **78x** faster.
>
> — [github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8ce…](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/README.md)

> All benchmarks run on Apple M-series, release build (`maturin develop --release`). Compared against ebooklib 0.20 (uses lxml C extension).
>
> — [github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8ce…](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/docs/benchmarks.md)

> | multi-chapter (7 items) | 0.30ms | 0.14ms (**2.1x**) | 0.08ms (**3.5x**) | | War and Peace (374 items) | 26.6ms | 14.5ms (**1.8x**) | 1.5ms (**17.9x**) |
>
> — [github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8ce…](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/docs/benchmarks.md)

> Lazy mode defers item content extraction until first `get_content()` call
>
> — [github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8ce…](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/docs/benchmarks.md)

> | 5 | 1.39ms | 0.39ms | **3.6x** |
>
> — [github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8ce…](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/docs/benchmarks.md)

> | 100 | 20.28ms | 3.27ms | **6.2x** |
>
> — [github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8ce…](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/docs/benchmarks.md)

> | 100 | 25.06ms | 11.90ms (2.1x) | 6.20ms (**4.0x**) |
>
> — [github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8ce…](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/docs/benchmarks.md)

> | Python regex (old) | 233ms | | Rust `to_markdown()` | **71ms** (3.3x) |
>
> — [github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8ce…](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/docs/benchmarks.md)

> | Peak (multi-chapter) | 99.7 KB | 3.7 KB (**96% less**) |
>
> — [github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8ce…](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/docs/benchmarks.md)

> [profile.release] lto = true strip = true codegen-units = 1
>
> — [github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8ce…](https://github.com/arc53/fast-ebook/blob/28464228302f66d441dffcf974f240c8cea3c0e7/Cargo.toml)

</details>

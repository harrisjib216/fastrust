# ferro-pdf (layout-aware PDF text extraction in Rust, pyferro-pdf)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (lopdf, rayon; PyO3 bindings)` · `MIT` · 🟢 active

> Rust PDF text extractor with reading-order reconstruction for Python; 32x faster than pdfminer.six on real papers in its own run, using all cores against single-threaded pdfminer.

| | |
|---|---|
| **Beats** | pdfminer.six (pure-Python PDF text extraction), with pypdfium2 (PDFium C++) also measured |
| **Claimed result** | Synthetic corpus (198 pages): pdfminer.six 2.68 s, pypdfium2 0.098 s (27.3×), ferro-pdf 0.019 s (138.6×). Real papers (213 pages): pdfminer.six 4.33 s, pypdfium2 0.224 s (19.4×), ferro-pdf 0.135 s (32.1×) at 98% word parity; per paper 19–43×. |
| **Workload** | Text extraction with reading order from 9 generated single- and two-column PDFs (198 pages) and 6 arXiv papers (213 pages), best of 5, warm cache |
| **Metric** | Wall-clock time (s), best of 5 |
| **Hardware** | Apple M4 Pro (14 cores) |
| **OS** | macOS 26.5 |
| **Measured** | 2026-06 |
| **Last commit** | 2026-06-23 |
| **Platforms** | CPython abi3 wheels; Rust crate |
| **Install** | pip install pyferro-pdf |
| **Links** | [repository](https://github.com/anshgoyalevil/ferro-pdf) · [documentation](https://pypi.org/project/pyferro-pdf/) · [benchmark](https://github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef30739b9ea15f6ec60/README.md) |

## Verdict

The 138.6x is on nine generated PDFs with standard fonts; on six real arXiv papers the README gives 32.1x at 98% word parity and itself says to quote that figure. Even that compares rayon page-parallel extraction on a 14-core M4 Pro with single-threaded pdfminer.six, and the bench.py and gen_corpus.py scripts the README says to run are not in the repository. Against pypdfium2, a compiled extractor, the margin is 1.7x on the papers.

**Why tier C:** First-party numbers with the machine and OS stated, but the benchmark scripts and corpus are not published and no Python or rustc versions are given.

## Use it when

- Bulk text extraction for RAG or search ingestion where pdfminer.six is the bottleneck
- Multi-column documents where content-stream order scrambles text

## Skip it when

- You need exact pdfminer.six output or its layout objects (LTTextBox and friends)
- Math-, figure- or table-heavy papers where word parity was 91-95% at measurement time
- You already use pypdfium2, which was within 1.7x

## How it is fast

lopdf parses and inflates the file in Rust, glyph extraction and the column/line layout engine run natively, and pages are laid out in parallel with rayon, whereas pdfminer.six interprets content streams in pure Python on one thread.

## What it costs

- Young project (0.1.0) with a single author
- Binary wheel dependency

## Problems with the evidence

- The 138.6x headline is on generated clean PDFs; real papers give 32.1x
- Parallel Rust on 14 cores against single-threaded pdfminer.six
- Benchmark scripts referenced in the README are not in the repository

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Machine: Apple M4 Pro (14 cores), macOS 26.5. Best-of-5, warm cache.
>
> — [github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef3073…](https://github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef30739b9ea15f6ec60/README.md)

> | pdfminer.six      |    2.68 |                1.0× |                        100% |
>
> — [github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef3073…](https://github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef30739b9ea15f6ec60/README.md)

> | pypdfium2 (C++)   |    0.098 |               27.3× |                        100% |
>
> — [github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef3073…](https://github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef30739b9ea15f6ec60/README.md)

> | **ferro-pdf**     |  **0.019** |          **138.6×** |                    **100%** |
>
> — [github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef3073…](https://github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef30739b9ea15f6ec60/README.md)

> | pdfminer.six      |    4.33 |                1.0× |                        100% |
>
> — [github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef3073…](https://github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef30739b9ea15f6ec60/README.md)

> | pypdfium2 (C++)   |    0.224 |               19.4× |                        100% |
>
> — [github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef3073…](https://github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef30739b9ea15f6ec60/README.md)

> | **ferro-pdf**     |  **0.135** |           **32.1×** |                     **98%** |
>
> — [github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef3073…](https://github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef30739b9ea15f6ec60/README.md)

> Per-paper: 19–43× faster, 91–100% word parity.
>
> — [github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef3073…](https://github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef30739b9ea15f6ec60/README.md)

> 9 generated PDFs, 198 pages, single- and two-column.
>
> — [github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef3073…](https://github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef30739b9ea15f6ec60/README.md)

> 6 papers (Attention, BERT, GPT-3, InstructGPT, LLaMA, ResNet), 213 pages total.
>
> — [github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef3073…](https://github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef30739b9ea15f6ec60/README.md)

> rayon                 lay out pages in parallel (pdfminer is single-threaded)
>
> — [github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef3073…](https://github.com/anshgoyalevil/ferro-pdf/blob/4e10c5d53157a5aebfa8bef30739b9ea15f6ec60/README.md)

</details>

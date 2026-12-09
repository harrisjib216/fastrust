# pptxboss (Rust PowerPoint .pptx/.ppt reader, writer and verifier for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT OR Apache-2.0` · 🟢 active

> A Rust PowerPoint reader for Python that extracts text about 16x faster than python-pptx on one thread, with paragraph-level agreement checked file by file.

| | |
|---|---|
| **Beats** | python-pptx 1.0.2 (plus markitdown and the Rust engines office-oxide, kreuzberg and undoc) |
| **Claimed result** | Text extraction over 631 decks: 7,942 files/s one thread and 9,868 all cores vs python-pptx 488, markitdown 71; next Rust engine office-oxide 3,163. Real 43-slide deck: 1.38 ms one thread vs office-oxide 4.89 ms |
| **Workload** | Text extraction from Python over 631 .pptx files from the LibreOffice, Apache POI, python-pptx, pandoc and Open XML SDK test suites; two real decks of 7 and 43 slides |
| **Metric** | files/s and slides/s, best of 3 per file after a warm-up pass (best of 40 for the real decks) |
| **Hardware** | Apple M3 Pro (12 CPUs) |
| **OS** | macOS 26.4 |
| **Toolchain** | Python 3.12.10; python-pptx 1.0.2, markitdown 0.1.7, office-oxide 0.1.10, kreuzberg 4.10.3, undoc 0.10.0; pptxboss 0.1.0 |
| **Last commit** | 2026-11-23 |
| **Platforms** | CPython 3.12+ wheels; also a CLI |
| **Install** | pip install pptxboss |
| **Links** | [repository](https://github.com/4thel00z/pptxboss) · [documentation](https://pypi.org/project/pptxboss/) · [benchmark](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/README.md#benchmarks) |

## Verdict

The committed benchmarks/results.json matches the README: 7,942 files/s on one thread and 9,868 on all cores, vs 488 for python-pptx, over the 631 public test-suite decks every engine handled. On one thread that is about 16x (derived from page data). The README treats the one-thread row as the like-for-like comparison, checks paragraph-level agreement with python-pptx on every included file, and lists every exclusion with its reason. pptxboss also extracts chart and SmartArt text, which costs it 13% and the other engines skip. The corpus is small files, so per-file overhead dominates. results.json records pptxboss 0.1.0, an earlier build than the 2.4.0 release.

**Why tier A:** Public harness and corpus-fetch script, committed raw results with engine versions, machine (macOS 26.4 arm64, 12 CPUs, Apple M3 Pro) and Python 3.12.10; first-party.

## Use it when

- You extract text or Markdown from many .pptx/.ppt files, e.g. for RAG ingestion
- You also need to verify or generate decks

## Skip it when

- You need python-pptx's full editing object model

## How it is fast

Streams the deck ZIP and parses slide XML in Rust, returning only the text; slides can be spread across cores.

## What it costs

- Chart and SmartArt text extraction costs 13% (can be disabled)

## Problems with the evidence

- Corpus is small test files, dominated by per-file cost
- Benchmarked build was 0.1.0
- Engine adapters are the author's own

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | pptxboss, all cores | 9,868 | 21,424 | | pptxboss, one thread (`threads=1`) | 7,942 | 17,243 | | office-oxide | 3,163 | 6,867 | | kreuzberg | 1,866 | 4,051 | | undoc | 1,831 | 3,975 | | python-pptx | 488 | 1,060 | | markitdown | 71 | 154 |
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/README.md)

> | 43 slides, wall | 4.89 ms | 1.38 ms | 0.44 ms |
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/README.md)

> the one-thread row is the like-for-like comparison, since the other Rust engines run one thread per file
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/README.md)

> on this corpus that costs pptxboss 13% of its one-thread time
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/README.md)

> best of 3 per file after a warm-up pass, aggregated over the 631 files every engine handled, Apple M3 Pro.
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/README.md)

> "python": "3.12.10"
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/benchmarks/results.json)

> "pptxboss": "0.1.0"
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/benchmarks/results.json)

> "python-pptx": "1.0.2"
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/benchmarks/results.json)

</details>

# docboss (Rust DOCX/DOC reader, renderer and writer for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT OR Apache-2.0` · 🟢 active

> A Rust Word-document engine for Python that extracts DOCX text about 4x faster than docx2txt and DOC text about 19x faster than antiword, with higher recall.

| | |
|---|---|
| **Beats** | docx2txt 0.9, python-docx 1.2.0, docx2python, mammoth and pandoc for DOCX; antiword and catdoc (C) for DOC |
| **Claimed result** | 80 DOCX: 3,304 files/s vs docx2txt 757, python-docx 725, mammoth 117, pandoc 7.4; 80 DOC: 3,130 vs catdoc 161, antiword 158; parallel 13,839 files/s vs docx2txt in processes 1,262; large DOC: catdoc 54 ms vs docboss 105 ms (slower) |
| **Workload** | Text extraction from 80 real-world DOCX and 80 DOC files from the LibreOffice, Apache POI and python-docx test suites, plus one 1,188-page document |
| **Metric** | files per second, best of 3 per file after a warm-up pass; word recall vs LibreOffice |
| **Hardware** | Apple M3 Pro, 12 cores |
| **OS** | macOS 26.4 |
| **Toolchain** | Python 3.12.10; docboss 0.1.0, python-docx 1.2.0, docx2python 3.7.1, mammoth 1.13.0, docx2txt 0.9, pandoc 3.9, antiword 0.37, catdoc 0.95 |
| **Measured** | 2026-09-30 |
| **Last commit** | 2026-11-20 |
| **Platforms** | CPython wheels; also a CLI |
| **Install** | pip install docboss |
| **Links** | [repository](https://github.com/4thel00z/docboss) · [documentation](https://pypi.org/project/docboss/) · [benchmark](https://github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41855418/benchmarks/README.md) |

## Verdict

The benchmark README publishes per-engine versions, method and word recall against LibreOffice's text export, and it lists where other engines win. On 80 DOCX files from public test suites, docboss extracts text at 3,304 files/s vs docx2txt 757 and python-docx 725, about 4.4x (derived from page data), with higher recall. On DOC it reaches 3,130 files/s vs catdoc 161 and antiword 158. That table is effectively single-threaded: docboss parses document parts on separate threads only when the main part exceeds 256 KB. The large-document result (85 ms vs docx2txt 808 ms) can use those threads. catdoc wins the large DOC case (54 ms vs 105 ms) and uses less memory on DOC. The parallel table compares docboss's thread pool with each engine's best process or thread pool. The measured build is docboss 0.1.0.

**Why tier A:** Public harness and corpus-fetch script, per-engine versions, machine (Apple M3 Pro, 12 cores, macOS 26.4, Python 3.12.10) and session date; first-party.

## Use it when

- You extract text, Markdown or HTML from many Word files for search or RAG
- You need to read damaged or legacy .doc files

## Skip it when

- You stream very large legacy DOC files with minimal memory (catdoc is faster and smaller there)

## How it is fast

Its own ZIP reader and zero-copy pull XML tokenizer feed a document model in Rust; only the requested output crosses into Python.

## What it costs

- Higher memory than antiword/catdoc on DOC

## Problems with the evidence

- Benchmarked build was 0.1.0
- Corpus is test-suite files, many small

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | **docboss** | **3,304** | **0.992** | **3,324** | **3,355** | | docx2txt | 757 | 0.974 | | | | python-docx | 725 | 0.848 | | | | docx2python | 127 | 0.974 | | | | mammoth | 117 | 0.956 | 109 | 111 | | pandoc | 7.4 | 0.894 | 7.6 | 7.5 |
>
> — [github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41…](https://github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41855418/README.md)

> Over 80 DOC files: docboss 3,130 files/s (recall 0.985), catdoc 161 (0.888), antiword 158 (0.948).
>
> — [github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41…](https://github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41855418/README.md)

> **catdoc wins the DOC version, 54 ms against docboss's 105 ms**
>
> — [github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41…](https://github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41855418/README.md)

> | **docboss** | **13,839** | `extract_texts`, 5.1× | **5,685** | `extract_texts`, 2.5× | | docx2txt | 1,262 | processes, 1.6× | | |
>
> — [github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41…](https://github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41855418/benchmarks/README.md)

> Versions: docboss 0.1.0 (release build of master), python-docx 1.2.0, docx2python 3.7.1, mammoth 1.13.0, docx2txt 0.9, pypandoc_binary 1.17 (pandoc 3.9), antiword 0.37, catdoc 0.95, LibreOffice 26.8.0.3. Machine: Apple M3 Pro, 12 cores, macOS 26.4, Python 3.12.10.
>
> — [github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41…](https://github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41855418/benchmarks/README.md)

>             parallel_threshold: 256 << 10,
>
> — [github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41…](https://github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41855418/crates/docboss-docx/src/lib.rs)

> docboss extracts the DOCX in 85 ms against docx2txt's 808 ms
>
> — [github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41…](https://github.com/4thel00z/docboss/blob/2bf47d5a96286e412424f4b2eb7d2eff41855418/README.md)

</details>

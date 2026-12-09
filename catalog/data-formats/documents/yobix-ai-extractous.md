# Extractous (document text extraction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (with Apache Tika compiled to a native library by GraalVM)` · `Apache-2.0` · 🟡 stale

> Text and metadata extraction through a Rust core and a GraalVM-compiled Apache Tika; about 18x faster than Python unstructured on ten PDFs, 1.7x to 4.3x faster than PyPDF2.

| | |
|---|---|
| **Beats** | unstructured 0.15.12 (Python, partition() with the FAST strategy), with PyPDF2 3.0.1 as a second reference |
| **Claimed result** | README: 25x faster than unstructured in the demo, ~18x faster on average on SEC 10-Q PDFs, and ~11x less memory. Raw timings: 2022_Q3_AAPL 0.4711 s vs 10.629 s for unstructured; 2022_Q3_MSFT 2.842 s vs 32.406 s; 2023_Q1_MSFT 3.133 s vs 31.632 s. Per file, Extractous was 10.1x to 22.6x faster than unstructured (mean 17.6x) and 1.7x to 4.3x faster than PyPDF2 (derived from page data). |
| **Workload** | Extracting text from ten SEC 10-Q PDF filings (Apple, Amazon, Intel, Microsoft, Nvidia; 2022 Q3 and 2023 Q1) with each library's Python API, one Python process per run, timed by hyperfine with 2 warm-ups |
| **Metric** | mean wall time per file (s), including Python start-up and imports |
| **Hardware** | Intel Core i7-8750H @ 2.20 GHz, 32 GB RAM |
| **OS** | Ubuntu 22.04, Linux 6.8.0-40 |
| **Toolchain** | Python with extractous 0.1.4, unstructured 0.15.12 and PyPDF2 3.0.1 (Poetry lockfile) |
| **Measured** | 2024-09-18 |
| **Last commit** | 2024-12-21 |
| **Platforms** | Linux, macOS and Windows; Rust crate and Python package; OCR needs Tesseract |
| **Install** | cargo add extractous, or pip install extractous |
| **Links** | [repository](https://github.com/yobix-ai/extractous) · [documentation](https://docs.rs/extractous) · [benchmark](https://github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fcf2ac13b1fba6a8cb3f6d/results/sec10-filings_18_09_2024/timings.csv) |

## Verdict

The published CSV backs the ~18x average over unstructured on ten SEC 10-Q PDFs (10x to 23x per file), but the 25x headline comes from a demo GIF, every timing is a whole Python process including imports, and the plain PyPDF2 library was only 1.7x to 4.3x slower than Extractous. PDF parsing is done by Apache Tika compiled to native code, not by Rust.

**Why tier A:** Public benchmark repository with scripts, the dataset, a Poetry lockfile pinning every package version, raw CSV results and the machine (CPU, RAM, kernel) recorded; first-party.

## Use it when

- You extract text from many PDFs or Office files in a Python or Rust pipeline (for example RAG ingestion) and unstructured is the bottleneck
- You want Tika's format coverage without running a Java server

## Skip it when

- You need unstructured's layout-aware element partitioning (titles, tables, list items) rather than a text stream
- You only handle simple PDFs from Python, where pypdf was within 1.7x to 4.3x and is far lighter to install

## How it is fast

Formats the Rust core doesn't handle go to Apache Tika compiled ahead of time into a native shared library with GraalVM, so there is no JVM or server; text is streamed out in buffers, while unstructured chains several heavyweight Python libraries and builds element objects.

## What it costs

- Ships a large native Tika library; builds need GraalVM or prebuilt binaries
- Output is plain text and metadata, without unstructured's document element types

## Problems with the evidence

- Each timing is a whole python process, so importing unstructured's dependency tree counts against it; the per-call gap in a long-running process is likely smaller
- The 25x figure is from a demo recording, not from the published CSV
- Ten documents of one kind (SEC filings), measured once in September 2024 on extractous 0.1.4; the project has had no commits since December 2024
- The PDF work is done by Tika/PDFBox compiled to native code, so the speed is not Rust's alone

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> is **25x faster** than the popular [unstructured-io](https://github.com/Unstructured-IO/unstructured) library
>
> — [github.com/yobix-ai/extractous/blob/818d94cdaf8aac27abc5fc63d9773d3…](https://github.com/yobix-ai/extractous/blob/818d94cdaf8aac27abc5fc63d9773d3127271a1b/README.md)

> Extractous is on average **~18x faster** than unstructured-io:
>
> — [github.com/yobix-ai/extractous/blob/818d94cdaf8aac27abc5fc63d9773d3…](https://github.com/yobix-ai/extractous/blob/818d94cdaf8aac27abc5fc63d9773d3127271a1b/README.md)

> Extractous allocates **~11x less memory** than unstructured-io:
>
> — [github.com/yobix-ai/extractous/blob/818d94cdaf8aac27abc5fc63d9773d3…](https://github.com/yobix-ai/extractous/blob/818d94cdaf8aac27abc5fc63d9773d3127271a1b/README.md)

> we compile the well-known [Apache Tika](https://tika.apache.org/) into native shared libraries using [GraalVM](https://www.graalvm.org/) ahead-of-time compilation technology.
>
> — [github.com/yobix-ai/extractous/blob/818d94cdaf8aac27abc5fc63d9773d3…](https://github.com/yobix-ai/extractous/blob/818d94cdaf8aac27abc5fc63d9773d3127271a1b/README.md)

> 2022_Q3_AAPL_pdf,run_extractous_stream,0.4711311869466666
>
> — [github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fc…](https://github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fcf2ac13b1fba6a8cb3f6d/results/sec10-filings_18_09_2024/timings.csv)

> 2022_Q3_MSFT_pdf,run_extractous_stream,2.84203530368
>
> — [github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fc…](https://github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fcf2ac13b1fba6a8cb3f6d/results/sec10-filings_18_09_2024/timings.csv)

> 2023_Q1_MSFT_pdf,run_extractous_stream,3.1337999165
>
> — [github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fc…](https://github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fcf2ac13b1fba6a8cb3f6d/results/sec10-filings_18_09_2024/timings.csv)

> 2022_Q3_AAPL_pdf,run_unstructured,10.629115655560001
>
> — [github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fc…](https://github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fcf2ac13b1fba6a8cb3f6d/results/sec10-filings_18_09_2024/timings.csv)

> 2022_Q3_MSFT_pdf,run_unstructured,32.40617552456
>
> — [github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fc…](https://github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fcf2ac13b1fba6a8cb3f6d/results/sec10-filings_18_09_2024/timings.csv)

> 2023_Q1_MSFT_pdf,run_unstructured,31.632111763
>
> — [github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fc…](https://github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fcf2ac13b1fba6a8cb3f6d/results/sec10-filings_18_09_2024/timings.csv)

> cpu_model: Intel(R) Core(TM) i7-8750H CPU @ 2.20GHz total_ram: 32 GB
>
> — [github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fc…](https://github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fcf2ac13b1fba6a8cb3f6d/results/sec10-filings_18_09_2024/info.txt)

> elements = partition(file_path, strategy=PartitionStrategy.FAST)
>
> — [github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fc…](https://github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fcf2ac13b1fba6a8cb3f6d/src/run_unstructured.py)

> hyperfine --warmup "$WARMUP_RUNS" --min-runs "$TIMED_RUNS" "python ${SCRIPTS_SRC_DIR}/${script} ${input_file} ${output_file}"
>
> — [github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fc…](https://github.com/yobix-ai/extractous-benchmarks/blob/3a77a7732669d75ab6fcf2ac13b1fba6a8cb3f6d/benchmark.sh)

</details>

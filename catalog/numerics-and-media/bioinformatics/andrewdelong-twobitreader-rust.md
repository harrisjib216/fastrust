# twobitreader (Rust crate, Python package and CLI for 2bit DNA files)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust, with PyO3 Python bindings` · `MIT OR Apache-2.0` · 🟢 active

> Memory-mapped 2bit genome reader for Rust, Python and the command line; extracts exons 11x faster than UCSC twoBitToFa and 2.2x faster than py2bit from Python with a warm page cache.

| | |
|---|---|
| **Beats** | UCSC twoBitToFa (C) on the command line, and py2bit 1.0.1 (the C extension used by deepTools) in Python |
| **Claimed result** | Exons, 1 thread, hot: twobitreader (rs) 90 ms, twobitreader-rs (py) 100, twobitreader-cli 150 vs py2bit 220 and twobitToFa 1,000; cold: 1,700 / 1,900 / 2,200 vs 2,800 and 4,500. Transcripts, hot: 140 / 180 / 250 vs py2bit 490 and twobitToFa 2,100. 16 threads, exons hot: 10 vs twobitToFa 340 |
| **Workload** | Extract 133,388 GENCODE v43 exon sequences, or assemble 29,211 spliced transcripts from 319,468 exons (reverse-complementing minus-strand ones), from the 850 MB hg38.p13.2bit file |
| **Metric** | wall time (ms, average of 10 runs, two significant digits) |
| **Hardware** | MacBook Pro, 2.3 GHz 8-core Intel i9, SSD |
| **OS** | macOS 26.7 |
| **Toolchain** | Rust 1.98; free-threaded CPython for the parallel Python runs; twoBitToFa from bioconda ucsc-twobittofa |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-09 |
| **Platforms** | Linux, macOS and Windows; PyPI and conda-forge (twobitreader-rs) |
| **Install** | cargo add twobitreader (or pip install twobitreader-rs) |
| **Links** | [repository](https://github.com/andrewdelong/twobitreader-rust) · [documentation](https://docs.rs/twobitreader) · [benchmark](https://github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba32249a371edb521930a42b0c/README.md) |

## Verdict

Extracting 133,388 human exons from hg38 with a hot page cache took 90 ms with the Rust crate, 100 ms with its Python wrapper and 150 ms with its CLI, against 220 ms for py2bit and 1,000 ms for twoBitToFa (11x for the crate, 6.7x for the CLI vs twoBitToFa, 2.2x for Python vs py2bit). Cold-cache runs, bound by the SSD, narrow to 1,700-2,200 ms vs 2,800 ms and 4,500 ms.

**Why tier A:** First-party, but the bench code and BED inputs are in the repository and BENCH.md states the machine, OS, Rust version, library versions, run counts and what is and is not timed.

## Use it when

- Pipelines that pull many intervals or spliced transcripts out of a 2bit genome
- Python code on free-threaded CPython that wants parallel sequence extraction

## Skip it when

- A few lookups per run, where opening the file and start-up dominate
- You need to write 2bit files, which this crate does not do

## How it is fast

The 2bit file is memory-mapped and decoded through a compile-time lookup table, the reader is shareable across threads, and an explicit prefetch call asks the OS to page in the needed ranges before a cold batch.

## What it costs

- Lowercase soft-masking was off in the benchmark; read-only access

## Problems with the evidence

- Author-run on one Intel Mac; cold runs used F_NOCACHE for twobitreader but sudo purge for the others
- twoBitToFa timings include reading the BED file and writing FASTA to /dev/null, unlike the library timings

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | **twobitreader** (rs)        | 90    | 1,700  | 180 | 10    | 190   | | **twobitreader-rs** (rs, py) | 100   | 1,900  | 190 | *27   | *210  | | **twobitreader-cli** (rs)    | 150   | 2,200  | 280 | 55    | 260   | | **py2bit** (c, py)           | 220   | 2,800  | n/a | n/a   | n/a   |
>
> — [github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba3224…](https://github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba32249a371edb521930a42b0c/README.md)

> | **twobitToFa** (c)           | 1,000 | 4,500  | n/a | 340   | 850   |
>
> — [github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba3224…](https://github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba32249a371edb521930a42b0c/README.md)

> | **twobitreader** (rs)        | 140    | 1,700  | 230 | 13    | 190   | | **twobitreader-rs** (rs, py) | 180    | 2,100  | 310 | *27   | *220  | | **twobitreader-cli** (rs)    | 250    | 2,300  | 340 | 75    | 300   | | **py2bit** (c, py)           | 490    | 3,600  | n/a | n/a   | n/a   |
>
> — [github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba3224…](https://github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba32249a371edb521930a42b0c/README.md)

> | **twobitToFa** (c)           | 2,100  | 6,900  | n/a | 840   | 1,200 |
>
> — [github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba3224…](https://github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba32249a371edb521930a42b0c/README.md)

> - **exons**: extract 133,388 distinct human exon sequences; - **transcripts**: concatenate 319,468 exons into 29,211 human spliced transcript sequences.
>
> — [github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba3224…](https://github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba32249a371edb521930a42b0c/README.md)

> * MacBook Pro running macOS 26.7 * 2.3 GHz 8-core Intel i9 * SSD hard drive * Rust 1.98
>
> — [github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba3224…](https://github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba32249a371edb521930a42b0c/BENCH.md)

> * Times are average of 10 runs, rounded to two digits.
>
> — [github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba3224…](https://github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba32249a371edb521930a42b0c/BENCH.md)

> * Time for reading the `.bed` file was not included, except for command-line `twobitToFa` (`bed.gz` was pre-unzipped).
>
> — [github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba3224…](https://github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba32249a371edb521930a42b0c/BENCH.md)

> * [`py2bit 1.0.1`](https://github.com/deeptools/py2bit) - Python package written in C
>
> — [github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba3224…](https://github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba32249a371edb521930a42b0c/BENCH.md)

> * All parallel experiments used 16 threads, except `twobitToFa` which was faster with 8.
>
> — [github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba3224…](https://github.com/andrewdelong/twobitreader-rust/blob/0f8f97d42d431dba32249a371edb521930a42b0c/BENCH.md)

</details>

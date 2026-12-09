# FastWARC (WARC parsing in Rust, with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (fastwarc crate) with PyO3 Python bindings` · `Apache-2.0` · 🟢 active

> Rust WARC reader with Python bindings from the ChatNoir/Resiliparse project; about 4-14x faster than warcio on uncompressed WARCs and about 4x on Gzip in its own single-core tables.

| | |
|---|---|
| **Beats** | warcio, the Webrecorder pure-Python WARC library (also FastWARC's own earlier Cython implementation) |
| **Claimed result** | Benchmark README: fastwarc-py over warcio 'between 4.5x and 13x (uncompressed) or 3.8x and 4x (Gzip-compressed)'. From SSD, single core: fastwarc-py 3.6 s / 1463.6 MiB/s vs warcio 15.7 s / 338.2 MiB/s uncompressed, 6.8 s / 783.1 MiB/s vs 25.9 s / 204.9 MiB/s Gzip. From RAM: 0.9 s / 5666.2 MiB/s vs 12.8 s / 414.3 MiB/s uncompressed, 6.0 s / 890.3 MiB/s vs 24.9 s / 212.4 MiB/s Gzip. The legacy Cython fastwarc-py read the Gzip file at 411.5 MiB/s and LZ4 at 1760.5 MiB/s (Rust: 1517.8 MiB/s); ratios 4.3x, 3.8x, 13.7x and 4.2x (derived from page data) |
| **Workload** | Iterating over every record of one Common Crawl WARC (CC-MAIN-20231005012006-20231005042006-00899, 114,274 records, 5,298.4 MiB uncompressed) with each parser's record iterator, uncompressed and Gzip/Zstd/LZ4-compressed, page cache dropped before each run; a second table reads the file from tmpfs. |
| **Metric** | time and throughput (MiB/s), single core |
| **Hardware** | AMD Ryzen Threadripper 2920X 12-core, Samsung 980 PRO NVMe SSD, 1 MiB read buffer |
| **Toolchain** | cargo build --release for the Rust parsers; fastwarc-py 2.x bindings (Rust and Python versions not stated) |
| **Measured** | 2026 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Python wheels on PyPI for Linux, macOS and Windows; also usable as the fastwarc Rust crate and a gRPC server |
| **Install** | pip install fastwarc (or cargo add fastwarc) |
| **Links** | [repository](https://github.com/chatnoir-eu/chatnoir-resiliparse) · [documentation](https://resiliparse.chatnoir.eu) · [benchmark](https://github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b06eb1a49a30b227e7fa894/benchmarks/warc/README.md) |

## Verdict

The benchmark README says fastwarc-py is 4.5x-13x faster than warcio on uncompressed WARCs and 3.8x-4x on Gzip, and its own tables bear that out: 4.3x reading an uncompressed 5.3 GiB Common Crawl WARC from an NVMe SSD and 13.7x from RAM, 3.8x and 4.2x on the Gzip file (derived from page data). The SSD uncompressed figure is a little under the stated 4.5x floor.

**Why tier A:** Every parser in the comparison has a Makefile and profile script in the repository, the CPU, SSD, read-buffer size and test file are named, and the Rust side is built with cargo build --release; the Rust and Python versions used are not stated. First-party.

## Use it when

- You iterate over large Common Crawl-style WARC files from Python and parsing, not the network, is the bottleneck
- Your WARCs are Gzip- or Zstd-compressed: the Rust decompression path is roughly twice the legacy Cython version's Gzip throughput in the same table

## Skip it when

- You read LZ4 WARCs: the old Cython build (1760.5 MiB/s) beat the Rust one (1517.8 MiB/s) from SSD
- You rely on warcio's writing and capture APIs (capture_http and friends); FastWARC is a different API

## How it is fast

Record headers are parsed and record bodies skipped or streamed in Rust over a large (1 MiB by default) read buffer, and Gzip, Zstd and LZ4 streams are decompressed natively, so Python only touches the records it asks for. warcio does the header parsing and stream handling in Python.

## What it costs

- Native wheels instead of a pure-Python package; unusual platforms need a Rust toolchain
- A different API from warcio, so switching means rewriting the reading loop

## Problems with the evidence

- First-party benchmark on one machine; the Rust compiler and Python versions are not given
- The uncompressed SSD ratio from the table (4.3x) is just below the README's stated 4.5x lower bound
- The project notes that real-world throughput is usually dominated by disk, network and decompression, not raw parser speed

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> The speedup of `fastwarc-py` over `warcio` lies between 4.5x and 13x (uncompressed) or 3.8x and 4x (Gzip-compressed).
>
> — [github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b…](https://github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b06eb1a49a30b227e7fa894/benchmarks/warc/README.md)

> These results were measured on an AMD Ryzen Threadripper 2920X 12-Core CPU with a Samsung 980PRO NVMe SSD (single-core performance, read buffer size: 1 MiB).
>
> — [github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b…](https://github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b06eb1a49a30b227e7fa894/benchmarks/warc/README.md)

> | `fastwarc-py`            |                3.6s |        6.8s |        5.4s |       3.5s |               1463.6 |        783.1 |        985.2 |      1517.8 |
>
> — [github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b…](https://github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b06eb1a49a30b227e7fa894/benchmarks/warc/README.md)

> | `fastwarc-py` *(legacy)* |                4.0s |       12.9s |           - |       3.0s |               1323.8 |        411.5 |            - |      1760.5 |
>
> — [github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b…](https://github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b06eb1a49a30b227e7fa894/benchmarks/warc/README.md)

> | `warcio`                 |               15.7s |       25.9s |           - |          - |                338.2 |        204.9 |            - |           - |
>
> — [github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b…](https://github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b06eb1a49a30b227e7fa894/benchmarks/warc/README.md)

> | `fastwarc-py`            |                0.9s |        6.0s |        4.6s |       2.6s |               5666.2 |        890.3 |       1142.4 |      2045.1 |
>
> — [github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b…](https://github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b06eb1a49a30b227e7fa894/benchmarks/warc/README.md)

> | `warcio`                 |               12.8s |       24.9s |           - |          - |                414.3 |        212.4 |            - |           - |
>
> — [github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b…](https://github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b06eb1a49a30b227e7fa894/benchmarks/warc/README.md)

> Summary: 3.4s, 33208 records/s, 1539.7 MiB/s, 47.5 KiB/rec (114274 total, 5298.4 MiB)
>
> — [github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b…](https://github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b06eb1a49a30b227e7fa894/benchmarks/warc/README.md)

> $ cd fastwarc $ make cargo build --release
>
> — [github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b…](https://github.com/chatnoir-eu/chatnoir-resiliparse/blob/f99e0d32124c602d4b06eb1a49a30b227e7fa894/benchmarks/warc/README.md)

</details>

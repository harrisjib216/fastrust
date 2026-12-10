# fastq (FASTQ parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Zero-copy FASTQ reader built around memchr; its 2016 table counts records at 1.9GB/s, about twice kseq.h, on one laptop.

| | |
|---|---|
| **Beats** | kseq.h (the C FASTQ reader behind seqtk); rust-bio's FASTQ reader, SeqAn 2.2.0 and wc -l in the same table |
| **Claimed result** | Counting records in a 2GB FASTQ file on an i7-4510U: from a ramdisk fastq 1.9GB/s vs kseq.h 980MB/s, rust-bio 730MB/s and seqan 150MB/s (wc -l 2.3GB/s); lz4-compressed on disk 1.9GB/s vs kseq.h 680MB/s and wc -l 1.2GB/s; lz4 with records sent to a second thread 1.6GB/s vs rust-bio 250MB/s; gzip 650MB/s vs wc -l 300MB/s. That is about 1.9x kseq.h and 2.6x rust-bio from a ramdisk, and 2.8x kseq.h on lz4 input (derived from page data). |
| **Workload** | Count the records of a 2GB FASTQ file read from a ramdisk, from lz4- or gzip-compressed files on disk with an empty page cache, and with records handed to another thread; parsers without native decompression read from zcat or lz4 -d through a pipe |
| **Metric** | throughput (GB/s, MB/s), best of three runs |
| **Hardware** | Intel Core i7-4510U @ 2GHz (laptop) |
| **Toolchain** | gcc 6.2.1 with -O3 -march=native for the C/C++ programs; Rust version not stated |
| **Measured** | 2016-11 |
| **Last commit** | 2022-09-20 |
| **Platforms** | Any platform Rust targets (std) |
| **Install** | cargo add fastq |
| **Links** | [repository](https://github.com/aseyboldt/fastq-rs) · [documentation](https://docs.rs/fastq) · [benchmark](https://github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb818cee39a2/README.md) |

## Verdict

The README's 2016 table has fastq counting records at 1.9GB/s, about twice kseq.h and 2.6x rust-bio from a ramdisk, and holding that speed on lz4 input. But it is one laptop, best of three runs, on a test file the README never describes, against 2016 versions of the other parsers, and the crate has had no release since 0.6.0 in 2018.

**Why tier B:** First-party; the example programs are in the repository and the CPU and gcc flags are stated, but not the Rust toolchain, the test file or the run data. A February 2025 run by the author of the competing paraseq crate repeats the record-counting comparison with rust-bio on synthetic files, with the CPU, crate versions, hyperfine CSVs and harness published, but not against kseq.h.

## Use it when

- You need a minimal, zero-copy FASTQ record iterator and can accept an unmaintained crate

## Skip it when

- You need FASTA too, or a maintained parser: needletail, seq_io and noodles cover both
- You need current numbers: nothing has been measured since 2016

## How it is fast

Records are parsed in place in a large buffer: line ends are found with memchr and only the '@' and '+' markers are checked, with no copying or UTF-8 validation. An internal queue overlaps decompression with parsing, and the parallel API hands records to worker threads in chunks (RecordSet) instead of one channel send per record.

## What it costs

- FASTQ only
- Borrowed records point into the reader's buffer; keeping them past the next read requires copying into owned records

## Problems with the evidence

- Numbers are from 2016 against rust-bio, SeqAn 2.2.0 and kseq.h as they were then
- The README never describes the test file ('TODO describe!')
- Best of three runs on one laptop; the Rust toolchain is not stated
- Independent run (February 2025, by the author of the competing paraseq crate; AMD Ryzen 7 7700X with an NVMe SSD, hyperfine mean of runs after 10 warmups, 10 million synthetic records of 30 to 300 bp, fastq 0.6.0 against bio 2.0.3 and seq_io 0.3.3): counting records took 0.52 s with fastq against 1.87 s with rust-bio at 300 bp and 0.20 against 0.87 s at 30 bp, 3.6x to 4.4x faster (derived from page data), level with seq_io's 0.50 s, while fastq's batched parallel reader took 0.74 s; kseq.h was not tested. seq_io's README, by another competing author, also reports fastq-rs performing similar to seq_io.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-10</summary>

> This library can process fastq files at about the speed of the coreutils `wc -l` (about 2GB/s on my laptop, `seqan` runs at about 150MB/s).
>
> — [github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb81…](https://github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb818cee39a2/README.md)

> All measurements are taken with a 2GB test file (TODO describe!) on a Haskwell i7-4510U @ 2GH. Each program is executed three times (clearing the os page cache where appropriate) and the best time is used.
>
> — [github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb81…](https://github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb818cee39a2/README.md)

> The C and C++ programs are compiled with gcc 6.2.1 with the fags `-O3 -march=native`.
>
> — [github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb81…](https://github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb818cee39a2/README.md)

> |           |   ramdisk  |   lz4     | lz4 + thread | gzip    | gzip + thread |
>
> — [github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb81…](https://github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb818cee39a2/README.md)

> | `wc -l`   | **2.3GB/s**|  1.2GB/s  |  NA          | 300MB/s |  NA           |
>
> — [github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb81…](https://github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb818cee39a2/README.md)

> | `fastq`   |   1.9GB/s  |**1.9GB/s**| **1.6GB/s**  |**650MB/s**|**620MB/s** |
>
> — [github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb81…](https://github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb818cee39a2/README.md)

> | `rust-bio`|   730MB/s  |     NA    |  250MB/s     |   NA    |    NA         |
>
> — [github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb81…](https://github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb818cee39a2/README.md)

> | `seqan`   |   150MB/s  |     NA    |    NA        |   NA    |    NA         |
>
> — [github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb81…](https://github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb818cee39a2/README.md)

> | `kseq.h`  |   980MB/s  |  680MB/s  |    NA        |   NA    |    NA         |
>
> — [github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb81…](https://github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb818cee39a2/README.md)

> `wc -l` and `fastq` spend most of the time in `memchr()`
>
> — [github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb81…](https://github.com/aseyboldt/fastq-rs/blob/4b510b22304cb804476e26deef9dfb818cee39a2/README.md)

> This benchmark was taken on my local computer using a AMD Ryzen 7 7700X and an NVMe SSD.
>
> — [raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e9…](https://raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e950681db156e18a9c2bdf9614aaf9a4/README.md)

> nucgen -fq -n {{NUM_RECORDS}} -l $size data/records_${size}.fastq
>
> — [raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e9…](https://raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e950681db156e18a9c2bdf9614aaf9a4/justfile)

> NUM_RECORDS := "10000000"
>
> — [raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e9…](https://raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e950681db156e18a9c2bdf9614aaf9a4/justfile)

> fastq = "0.6.0"
>
> — [raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e9…](https://raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e950681db156e18a9c2bdf9614aaf9a4/Cargo.toml)

> bio = "2.0.3"
>
> — [raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e9…](https://raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e950681db156e18a9c2bdf9614aaf9a4/Cargo.toml)

> psb -i data/records_300.fastq -l fastq-rs,0.5245696799000001
>
> — [raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e9…](https://raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e950681db156e18a9c2bdf9614aaf9a4/results/benchmark_300.csv)

> psb -i data/records_300.fastq -l bio,1.8695807885
>
> — [raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e9…](https://raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e950681db156e18a9c2bdf9614aaf9a4/results/benchmark_300.csv)

> psb -i data/records_300.fastq -l seq_io,0.5026753694
>
> — [raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e9…](https://raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e950681db156e18a9c2bdf9614aaf9a4/results/benchmark_300.csv)

> psb -i data/records_300.fastq -l fastq-rs_batch,0.7395369167
>
> — [raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e9…](https://raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e950681db156e18a9c2bdf9614aaf9a4/results/benchmark_300.csv)

> psb -i data/records_30.fastq -l fastq-rs,0.1987033681133334
>
> — [raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e9…](https://raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e950681db156e18a9c2bdf9614aaf9a4/results/benchmark_30.csv)

> psb -i data/records_30.fastq -l bio,0.8692805735800002
>
> — [raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e9…](https://raw.githubusercontent.com/noamteyssier/paraseq_benchmark/b3ddf246e950681db156e18a9c2bdf9614aaf9a4/results/benchmark_30.csv)

> The FASTQ reader from this crate performs similar to the [fastq-rs](https://github.com/aseyboldt/fastq-rs) reader.
>
> — [raw.githubusercontent.com/markschl/seq_io/81758bcba7c99e20cfc72e9f1…](https://raw.githubusercontent.com/markschl/seq_io/81758bcba7c99e20cfc72e9f19d449a3a1179603/README.md)

</details>

# fastq (FASTQ parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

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

**Why tier C:** First-party; the example programs are in the repository and the CPU and gcc flags are stated, but not the Rust toolchain, the test file or the run data.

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

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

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

</details>

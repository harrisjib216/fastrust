# quick-csv

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> 2015 CSV reader that beat csv 0.14 by about 1.7x; never compared with the csv 1.x rewrite and unmaintained since 2016.

| | |
|---|---|
| **Beats** | rust-csv 0.14.3 (the csv crate before its 1.0 rewrite on csv-core), with rustc-serialize decoding |
| **Claimed result** | cargo bench on the 1.4MB bench.csv: byte records 343 MB/s vs 207 MB/s for rust-csv's raw_records and 128 MB/s for its byte_records; decoding into Rust types 133 vs 73 MB/s. On the 3.6GB census file: 9 seconds vs 23 seconds for rust-csv and 187 seconds for a Go program |
| **Workload** | Iterating records of a 1.4 MB CSV file in memory (as byte slices, str slices and rustc-serialize-decoded structs), and reading the 3.6 GB 2010 ACS PUMS file ss10pusa.csv end to end |
| **Metric** | throughput (MB/s) and wall time |
| **Toolchain** | Nightly rustc of late 2015 (version not stated); the large-file program built with -C opt-level=3 -C lto |
| **Measured** | 2015-12 |
| **Last commit** | 2016-09-30 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add quick-csv (0.1.6, September 2016) |
| **Links** | [repository](https://github.com/tafia/quick-csv) · [documentation](https://docs.rs/quick-csv) · [benchmark](https://github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416ad670a/README.md) |

## Verdict

In December 2015 it read records 1.7x faster than csv 0.14.3 and decoded them 1.8x faster, and took 9 s against 23 s on a 3.6 GB file. The baseline was replaced: csv 1.0 (2018) rebuilt the reader on csv-core, and quick-csv was never compared with it. quick-csv has had no release since September 2016 and decodes through the deprecated rustc-serialize, so there is no current case for it.

**Why tier C:** First-party cargo bench output and a timed run on a public census file, with the benchmark code in the repository; no hardware, OS or rustc version.

## Skip it when

- Almost always: the csv crate (1.x, csv-core underneath) is maintained, uses serde and was rewritten for speed after this comparison.
- You need serde: quick-csv decodes through rustc-serialize.

## How it is fast

It reads the whole buffer and returns rows as slices into it, splitting on delimiters with byte scans and allocating only when a field has to be unescaped or decoded.

## What it costs

- Depends on rustc-serialize, which is deprecated.
- Works on an in-memory buffer rather than streaming from a reader of unbounded size.

## Problems with the evidence

- The comparison is with csv 0.14.3; csv 1.0 replaced its parser in 2018 and no newer comparison exists.
- No hardware, OS or compiler version recorded.
- The 3.6 GB timings are a single run each, as printed in the README.

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> I mainly benchmarked this to [rust-csv](https://github.com/BurntSushi/rust-csv), which is supposed to be already very fast.
>
> — [github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416a…](https://github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416ad670a/README.md)

> test bytes_records   ... bench:   3,955,041 ns/iter (+/- 95,122) = 343 MB/s test decoded_records ... bench:  10,133,448 ns/iter (+/- 151,735) = 133 MB/s
>
> — [github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416a…](https://github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416ad670a/README.md)

> rust-csv (0.14.3) test byte_records    ... bench:  10,528,780 ns/iter (+/- 2,080,735) = 128 MB/s test decoded_records ... bench:  18,458,365 ns/iter (+/- 2,415,059) = 73 MB/s test raw_records     ... bench:   6,555,447 ns/iter (+/- 830,423) = 207 MB/s
>
> — [github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416a…](https://github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416ad670a/README.md)

> With the 3.6GB file, as described in the bench large README:
>
> — [github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416a…](https://github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416ad670a/README.md)

> go:        187 seconds rust-csv:   23 seconds quick-csv:   9 seconds
>
> — [github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416a…](https://github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416ad670a/README.md)

> To run a micro benchmark using the 1.4MB `examples/data/bench.csv` data:
>
> — [github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416a…](https://github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416ad670a/bench_large/README.md)

> rustc -C opt-level=3 -C lto -L ../target/release/ -L ../target/release/deps/ huge.rs -o huge-rust
>
> — [github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416a…](https://github.com/tafia/quick-csv/blob/1120c513189b45aafb84fe44d0fecfd416ad670a/bench_large/README.md)

</details>

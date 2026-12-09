# csimdv (SIMD CSV tokenizer with carry-less-multiply quote masks, against csv and simd-csv)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · No open-source license · `Rust (NEON, AVX2 and AVX-512 intrinsics)` · 🟡 stale

> Experimental SIMD CSV splitter using simdjson's carry-less-multiply quote trick: about 2x simd-csv's zero-copy reader; the 5-7x over csv uses its allocating records() path.

| | |
|---|---|
| **Beats** | The csv crate 1.4 (Reader::records) and simd-csv 0.10.3 (ZeroCopyReader) |
| **Claimed result** | Apple M1 Max NEON: csv 645.82 MiB/s, simdcsv 1.88 GiB/s, csimdv 3.53 GiB/s (nfl.csv); customers-2000000.csv 588.49 MiB/s / 1.81 GiB/s / 3.28 GiB/s. Ryzen 7 9800X3D AVX-512: customers 563.29 MiB/s / 1.67 GiB/s / 3.86 GiB/s; nfl.csv 601.27 MiB/s / 1.95 GiB/s / 4.35 GiB/s. AVX-2 nfl.csv 604.34 MiB/s / 2.06 GiB/s / 4.33 GiB/s |
| **Workload** | Tokenising three real CSV files (nfl.csv, customers-2000000.csv, EDW.TEST_CAL_DT.csv) into records and fields without unescaping |
| **Metric** | throughput (Criterion, flat sampling, 50 s) |
| **Hardware** | Apple M1 Max (64 GB); AMD Ryzen 7 9800X3D (32 GB) |
| **Toolchain** | Release profile with LTO and codegen-units = 1; AVX2 run with RUSTFLAGS="-C target-cpu=native -C target-feature=-avx512f" |
| **Last commit** | 2026-11-21 |
| **Platforms** | aarch64 (NEON) and x86_64 (AVX2, AVX-512 with pclmulqdq); Unix for mmap |
| **Install** | git dependency: csimdv = { git = "https://github.com/juliusgeo/csimdv-rs" } |
| **Links** | [repository](https://github.com/juliusgeo/csimdv-rs) · [benchmark](https://github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab2074249e0957/README.md) |

## Verdict

Against the like-for-like zero-copy reader of simd-csv, csimdv reached 3.28-4.35 GiB/s versus 1.67-2.20 GiB/s, roughly 1.5-2.3x (derived from page data). The 5-7x over the csv crate is inflated: the csv baseline iterates rdr.records(), which allocates a new UTF-8-validated StringRecord per row, while csimdv memory-maps the file and only splits fields without validation or unescaping; csv's reused ByteRecord path was not measured.

**Why tier A:** Criterion harness and sample files are in the repository, CPUs are named, build flags for the AVX2 run are stated and the Cargo profile is pinned; first-party.

## Use it when

- Scanning large, trusted CSV files for field boundaries as fast as possible

## Skip it when

- You need validation, unescaping or serde deserialisation: use csv or simd-csv
- Targets without pclmulqdq or NEON, or non-Unix systems

## How it is fast

It classifies 64-byte blocks of quotes, delimiters and newlines with SIMD compares (a table lookup on NEON), uses carry-less multiplication to turn quote positions into an in-quotes mask without branching, and reads the input through an mmap with sequential read-ahead hints.

## What it costs

- No validation or escaping of quoted fields

## Problems with the evidence

- The csv crate baseline allocates a StringRecord per row
- csimdv mmaps the file while the others read through std::fs::File
- No license file (all rights reserved) and no crates.io release

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> To make the comparison as fair as possible, I use an API which is very similar to `simd-csv`'s `ZeroCopyReader`, which does not perform any validation or escaping of the raw CSV data.
>
> — [github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab207…](https://github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab2074249e0957/README.md)

> | Library | nfl.csv      | customers-2000000.csv | EDW.TEST_CAL_DT.csv |
>
> — [github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab207…](https://github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab2074249e0957/README.md)

> | csv     | 645.82 MiB/s | 588.49 MiB/s          | 805.70 MiB/s        | | simdcsv | 1.88 GiB/s   | 1.81 GiB/s            | 2.20 GiB/s          | | csimdv  | 3.53 GiB/s   | 3.28 GiB/s            | 3.27 GiB/s          |
>
> — [github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab207…](https://github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab2074249e0957/README.md)

> Ran on an Apple M1 Max with 64GB of RAM.
>
> — [github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab207…](https://github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab2074249e0957/README.md)

> | csv     | 563.29 MiB/s          | 774.34 MiB/s        | 601.27 MiB/s | | simdcsv | 1.67 GiB/s            | 2.06 GiB/s          | 1.95 GiB/s   | | csimdv  | 3.86 GiB/s            | 3.85 GiB/s          | 4.35 GiB/s   |
>
> — [github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab207…](https://github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab2074249e0957/README.md)

> | csv     | 584.94 MiB/s          | 951.76 MiB/s        | 604.34 MiB/s | | simdcsv | 1.69 GiB/s            | 2.06 GiB/s          | 2.06 GiB/s   | | csimdv  | 3.77 GiB/s            | 3.88 GiB/s          | 4.33 GiB/s   |
>
> — [github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab207…](https://github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab2074249e0957/README.md)

> Ran on an AMD Ryzen 7 9800x3d with 32GB of RAM, with `RUSTFLAGS="-C target-cpu=native -C target-feature=-avx512f"` for AVX2.
>
> — [github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab207…](https://github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab2074249e0957/README.md)

> let mut rdr = Reader::from_reader(file);     for result in rdr.records() {         let _ = result.unwrap();     }
>
> — [github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab207…](https://github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab2074249e0957/benches/common/mod.rs)

> ### `aarch64 NEON`
>
> — [github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab207…](https://github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab2074249e0957/README.md)

> ### `x86_64 AVX-512`
>
> — [github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab207…](https://github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab2074249e0957/README.md)

> ### `x86_64 AVX-2`
>
> — [github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab207…](https://github.com/juliusgeo/csimdv-rs/blob/a93db9e9229623ac1f2d21c795ab2074249e0957/README.md)

</details>

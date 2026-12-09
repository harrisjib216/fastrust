# parket (Parquet for Ruby on arrow-rs, against parquet-ruby)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Reads and writes Parquet from Ruby on arrow-rs; 3x to 7x faster than the parquet gem for rows and batches, and 15x to 25x for numeric columns returned as packed buffers.

| | |
|---|---|
| **Beats** | parquet-ruby (the parquet gem 0.9.0, precompiled), the most-downloaded Ruby Parquet reader, itself a Rust extension on arrow-rs |
| **Claimed result** | Apple M2 Max, Ruby 3.4.13 + YJIT, 2M rows x 5 columns, best of 15, ms: rows as hashes 258.5 vs 853.2 (3.30); rows as arrays 162.6 vs 717.4 (4.41); batches, all columns 76.77 vs 543.2 (7.08); batches, three numeric columns 8.79 vs 217.0 (24.70); one string column 66.82 vs 171.6 (2.57); typed buffer of one column 4.00 vs 61.41 (15.37); offset + limit 0.7999 vs 412.5 (516, pushdown); one row group of sixteen 17.88 vs 830.9 (46.47) |
| **Workload** | Reading synthetic 2,000,000-row Parquet files (int64, int32, float64, a unique string and a 5-value string; snappy, 26.7 MB) as rows, column batches, typed buffers and with limit/offset/row-group selection |
| **Metric** | milliseconds per call (best of 15 repetitions over 3 processes) |
| **Hardware** | Mac Studio, Apple M2 Max (8 performance + 4 efficiency cores), 32 GB; not idle (load average 3.4 to 4.8) |
| **OS** | macOS 26.6.2 (Darwin 25.6.0, arm64) |
| **Toolchain** | Ruby 3.4.13 with YJIT; rustc 1.99.1; parquet/arrow 60.2.0, magnus 0.9.4, rb-sys 0.9.130; parquet-ruby 0.9.0; Parket.default_threads 4 |
| **Measured** | 2026-11-28 |
| **Last commit** | 2026-12-04 |
| **Platforms** | CRuby 3.3+ via magnus and rb-sys |
| **Install** | bundle add parket |
| **Links** | [repository](https://github.com/momiji-rs/parket) · [documentation](https://rubygems.org/gems/parket) · [benchmark](https://github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179a7deba/README.md) |

## Verdict

In the quietest of four published runs, with every value read checked against the data, parket read two-million-row files 3.3x faster as hashes (258.5 vs 853.2 ms), 7.1x faster in batches and 15x to 25x faster for numeric columns handed back as packed buffers; the three other runs give ratios within about 20% of these. The largest numbers (516x for offset/limit, 46x for one row group) are pushdown parquet-ruby lacks, and the buffer cases return a different kind of object, both of which the README flags itself.

**Why tier A:** First-party, but the harness is in the repository with fresh processes, rotated order, value checks and a pure arrow-rs floor, and the machine, OS, Ruby, rustc and library versions and the machine's load are all stated.

## Use it when

- You read Parquet in Ruby and spend time in each_row or each_column on the parquet gem
- You can consume numeric columns as buffers (for Numo, statistics or export) or need offset, limit or row-group selection

## Skip it when

- You need mutable, independent String objects for every value: the native-shape rows overstate the gain for you
- You only open files or read a few rows: the limit case was 1.31x

## How it is fast

It decodes on its own threads with the GVL released, converts Arrow arrays straight into Ruby objects (frozen or shared Strings where it can), returns numeric columns as packed buffers with no object per value, and pushes column, row-group, offset and limit selection down into the reader instead of decoding and discarding rows.

## What it costs

- Strings may come back frozen or shared, and numeric columns as buffers rather than Arrays
- A schema must be declared for writing; it refuses values it would have to guess at

## Problems with the evidence

- First-party, one machine, synthetic data, and the machine was not idle (the authors say run-to-run differences are about 20%)
- The offset/limit and row-group ratios measure pushdown parquet-ruby lacks, not decoding speed
- Buffer and frozen-String results are cheaper objects by design, so those ratios are not like for like
- Both gems are Rust on arrow-rs; neither is compared with red-parquet (Arrow C++ GLib)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> - **parquet-ruby** (the `parquet` gem, 0.9.0, its precompiled build),
>
> — [github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179…](https://github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179a7deba/README.md)

> How it measures: one fresh process per implementation and case, YJIT on, three rounds of one warm-up and five repetitions with the order of the implementations rotated per round, a `GC.start` before each repetition. A separate untimed pass per case checks that every implementation read the same values (against a closed form of the data where there is one).
>
> — [github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179…](https://github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179a7deba/README.md)

> Four runs, made within an hour on 2026-11-28
>
> — [github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179…](https://github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179a7deba/README.md)

> - **Machine.** Mac Studio, Apple M2 Max (8 performance and 4 efficiency   cores), 32 GB, macOS 26.6.2 (Darwin 25.6.0, arm64). - **Software.** Ruby 3.4.13 with YJIT; rustc 1.99.1 (Homebrew); parquet and   arrow 60.2.0, magnus 0.9.4, rb-sys 0.9.130; parquet-ruby 0.9.0, its   precompiled arm64-darwin gem. `Parket.default_threads` was 4.
>
> — [github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179…](https://github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179a7deba/README.md)

> The tables below are run D, the quietest of the four. Times are the best of 15 repetitions (3 processes of 5) in milliseconds per call, as the report prints them. Each file holds two million rows of five columns
>
> — [github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179…](https://github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179a7deba/README.md)

> | R1 | rows as hashes: `each_row` | 258.5 | 853.2 | 15.63 | 3.30 | 16.54 | 2.99, 3.14, 3.37 | | R2 | rows as arrays: `each_row(as: :array)` | 162.6 | 717.4 | 15.63 | 4.41 | 10.40 | 4.17, 4.23, 4.27 | | B1 | batches, all five columns: `each_batch` | 76.77 | 543.2 | 15.63 | 7.08 | 4.91 | 6.13, 6.75, 5.99 | | B2 | batches, three numeric columns: `each_batch(columns: %w[id age score])` | 8.79 | 217.0 …
>
> — [github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179…](https://github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179a7deba/README.md)

> | L2 | offset and limit: `each_row(offset: 1_000_000, limit: 1000)` | 0.7999 | 412.5 | 0.6578 | 516 | 1.22 | 501, 525, 546 | | L3 | one row group of sixteen: `each_row(row_groups: 15)`, 125,000 rows | 17.88 | 830.9 | 3.17 | 46.47 | 5.64 | 47.65, 48.78, 47.19 |
>
> — [github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179…](https://github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179a7deba/README.md)

> | L1 | limit: `each_row(limit: 1000)` | 1.90 | 2.50 | 1.76 | 1.31 | 1.08 | 1.33, 1.34, 1.32 |
>
> — [github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179…](https://github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179a7deba/README.md)

> The L2 and L3 ratios are what pushdown is worth against having none, not a decoding speed.
>
> — [github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179…](https://github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179a7deba/README.md)

> - Ratios against parquet-ruby on `native` cases are real for a caller who   can use frozen, shared Strings or a buffer, and overstate the gain for   one who cannot.
>
> — [github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179…](https://github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179a7deba/README.md)

> - **Load. The machine was not idle in any of the runs.**
>
> — [github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179…](https://github.com/momiji-rs/parket/blob/c2082c9a1b0793ed9e88d9f30eb3e69179a7deba/README.md)

</details>

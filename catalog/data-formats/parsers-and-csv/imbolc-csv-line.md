# csv-line (deserialize one CSV line, against the csv and csv-core crates)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Deserializes a single CSV line into a serde type without building a csv::Reader; 73x faster only against creating a reader per line.

| | |
|---|---|
| **Beats** | The csv crate (a ReaderBuilder per line) and csv-core (a new Reader per line, then csv::ByteRecord::deserialize) |
| **Claimed result** | One line: csv_builder 13,190.73 ns/iter, csv_core 12,840.18 ns/iter, csv_line 176.50 ns/iter, serde_json (equivalent JSON object) 88.24 ns/iter |
| **Workload** | Deserialize the line "foo,bar",,1,true into a 4-field serde struct (String, Option<String>, i32, bool) |
| **Metric** | libtest ns/iter |
| **Toolchain** | nightly (#![feature(test)]) |
| **Last commit** | 2025-07-19 |
| **Platforms** | Any |
| **Install** | cargo add csv-line |
| **Links** | [repository](https://github.com/imbolc/csv-line) · [documentation](https://docs.rs/csv-line) · [benchmark](https://github.com/imbolc/csv-line/blob/3cb885ee898a2263e31810414f628d31c30976f7/README.md) |

## Verdict

csv-line parses one line in 176.50 ns against 13,190.73 ns for csv's ReaderBuilder and 12,840.18 ns for csv-core, about 73x (derived from page data), but both baselines build a new reader inside every iteration, and constructing a csv-core Reader (its DFA) and csv's buffered reader is most of that cost. Code that keeps one reader alive across lines, the normal csv pattern, wasn't measured. The gain is real only when lines arrive one at a time and you won't keep a reader around.

**Why tier C:** First-party libtest bench in the repo; no hardware or toolchain stated (nightly is required for #[bench]).

## Use it when

- Lines arrive one at a time from different sources (log lines, messages, CLI args) and you'd otherwise build a csv::Reader per line

## Skip it when

- Parsing a whole file or stream: one csv::Reader reused across records avoids the setup cost the benchmark measures

## How it is fast

A small hand-written line splitter fills a csv::StringRecord and deserializes it, skipping csv::Reader construction (buffer allocation and csv-core's DFA build) on every call.

## What it costs

- Single-line only; no headers, quoting edge cases follow the csv crate's decisions

## Problems with the evidence

- Baselines construct a reader inside the timed closure
- Hardware not stated

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> test csv_builder ... bench:      13,190.73 ns/iter (+/- 793.61) test csv_core    ... bench:      12,840.18 ns/iter (+/- 633.12) test csv_line    ... bench:         176.50 ns/iter (+/- 5.15) test serde_json  ... bench:          88.24 ns/iter (+/- 2.12
>
> — [github.com/imbolc/csv-line/blob/3cb885ee898a2263e31810414f628d31c30…](https://github.com/imbolc/csv-line/blob/3cb885ee898a2263e31810414f628d31c30976f7/README.md)

> fn csv_builder_decode<T: DeserializeOwned>(data: &str) -> T {     let mut rdr = csv::ReaderBuilder::new()         .has_headers(false)         .from_reader(data.as_bytes());
>
> — [github.com/imbolc/csv-line/blob/3cb885ee898a2263e31810414f628d31c30…](https://github.com/imbolc/csv-line/blob/3cb885ee898a2263e31810414f628d31c30976f7/benches/csv-line.rs)

> let mut rdr = Reader::new();     let (_result, _, _, num_ends) = rdr.read_record(input, &mut output, &mut ends);
>
> — [github.com/imbolc/csv-line/blob/3cb885ee898a2263e31810414f628d31c30…](https://github.com/imbolc/csv-line/blob/3cb885ee898a2263e31810414f628d31c30976f7/benches/csv-line.rs)

</details>

# lazycsv (lazy SIMD CSV parser, against the csv crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟡 stale

> Zero-copy, lazily-dequoting SIMD CSV parser: about 17% faster than the csv crate on unquoted data, 1.7-2.3x slower when cells are quoted.

| | |
|---|---|
| **Beats** | The csv crate 1.3 (BurntSushi/rust-csv) reading StringRecords |
| **Claimed result** | 100k x 30 cells, ns/iter: no quotes lazycsv 135423923 (raw 66575923) vs csv 159030575; always quoted 643141977 vs 279074548; randomly quoted 421599449 vs 241230458. README: 'around 20%' faster on unquoted input |
| **Workload** | Iterating every cell of generated CSV (100,000 rows x 30 columns of 3-100 random alphanumerics) held in memory, with no, all or half of the cells quoted |
| **Metric** | time per full parse (Criterion ns/iter) |
| **Hardware** | GitHub Actions runner (unspecified) |
| **Measured** | 2025-10-29 |
| **Last commit** | 2025-10-29 |
| **Platforms** | Any Rust target; no_std compatible |
| **Install** | cargo add lazycsv |
| **Links** | [repository](https://github.com/contentstech-com/crates) · [documentation](https://docs.rs/lazycsv) · [benchmark](https://lazycsv.contentstech.com) |

## Verdict

The README's modest claim holds on its CI benchmark: on a 100k-row, 30-column file with no quotes, reading every cell as a str took 135423923 ns against 159030575 ns for csv (about 17% faster, derived from page data), and 66575923 ns when cells are left undecoded. When every cell is quoted, lazycsv's dequote-on-access costs a second pass and it is 2.3x slower than csv (643141977 vs 279074548 ns); with half the cells quoted it is 1.7x slower (421599449 vs 241230458 ns). The README says to prefer csv for quoted input.

**Why tier C:** First-party Criterion bench (benches/single_thread.rs) run by github-action-benchmark in CI, with the results published as JSON; the runner hardware and toolchain are not recorded.

## Use it when

- Large unquoted or lightly quoted CSV already in memory
- Reading only a few columns of wide files, where undecoded cells are never touched
- no_std environments

## Skip it when

- Mostly quoted CSV: the csv crate is faster
- Streaming from a reader rather than a slice, or CSV beyond its RFC 4180 subset

## How it is fast

Finds separators, quotes and newlines with SIMD over the input slice and yields borrowed cells without copying or allocating; quoted cells are only unescaped when the caller asks for their contents.

## What it costs

- Restricted RFC 4180 subset (no whitespace padding, quotes only at cell start)

## Problems with the evidence

- CI runner hardware unknown
- Synthetic random data only

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> In such cases, it can outperform [BurntSushi/rust-csv] by around 20% in terms of performance.
>
> — [github.com/contentstech-com/crates/blob/91045821c91b63a10254929c513…](https://github.com/contentstech-com/crates/blob/91045821c91b63a10254929c51361ccecd6583c5/crates/lazycsv/README.md)

> If dequotation is performed later, this effectively results in scanning the input twice, which leads to a performance penalty.
>
> — [github.com/contentstech-com/crates/blob/91045821c91b63a10254929c513…](https://github.com/contentstech-com/crates/blob/91045821c91b63a10254929c51361ccecd6583c5/crates/lazycsv/README.md)

> "name": "No quotes/lazy_csv",             "value": 135423923,
>
> — [lazycsv.contentstech.com/data.js](https://lazycsv.contentstech.com/data.js)

> "name": "No quotes/lazy_csv (raw)",             "value": 66575923,
>
> — [lazycsv.contentstech.com/data.js](https://lazycsv.contentstech.com/data.js)

> "name": "No quotes/csv",             "value": 159030575,
>
> — [lazycsv.contentstech.com/data.js](https://lazycsv.contentstech.com/data.js)

> "name": "Always quoted/lazy_csv",             "value": 643141977,
>
> — [lazycsv.contentstech.com/data.js](https://lazycsv.contentstech.com/data.js)

> "name": "Always quoted/csv",             "value": 279074548,
>
> — [lazycsv.contentstech.com/data.js](https://lazycsv.contentstech.com/data.js)

> "name": "Randomly quoted/lazy_csv",             "value": 421599449,
>
> — [lazycsv.contentstech.com/data.js](https://lazycsv.contentstech.com/data.js)

> "name": "Randomly quoted/csv",             "value": 241230458,
>
> — [lazycsv.contentstech.com/data.js](https://lazycsv.contentstech.com/data.js)

> const ROWS: usize = 100_000; const COLS: usize = 30;
>
> — [github.com/contentstech-com/crates/blob/91045821c91b63a10254929c513…](https://github.com/contentstech-com/crates/blob/91045821c91b63a10254929c51361ccecd6583c5/crates/lazycsv/benches/single_thread.rs)

> for row in csv::ReaderBuilder::new()             .has_headers(false)             .from_reader(cursor)             .into_records()
>
> — [github.com/contentstech-com/crates/blob/91045821c91b63a10254929c513…](https://github.com/contentstech-com/crates/blob/91045821c91b63a10254929c51361ccecd6583c5/crates/lazycsv/benches/single_thread.rs)

</details>

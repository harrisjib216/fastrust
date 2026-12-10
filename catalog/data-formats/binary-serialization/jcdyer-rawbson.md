# rawbson (zero-copy BSON documents)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Zero-copy BSON access, 18x to 39x faster than bson 1.1's Document for iteration and deep lookups; the bson crate has since absorbed the design as RawDocument.

| | |
|---|---|
| **Beats** | bson::Document from the bson crate 1.1 (parse the whole document into a map first) |
| **Claimed result** | From bytes, rawbson vs bson::Document: iterate a 1000-key document 29.046 us vs 533.76 us; read a value nested 1000 deep 33.542 us vs 1.2971 ms; fetch 1 key 29.142 us vs 471.87 us; fetch 50 keys 1.2401 ms vs 468.17 us. About 18x, 39x and 16x faster, and 2.6x slower for 50 keys (ratios derived from page data) |
| **Workload** | Start from BSON bytes and either iterate all elements of a flat 1000-key document, follow a chain of nested documents 10 to 1000 deep, or fetch the last 1 to 50 keys of the 1000-key document |
| **Metric** | Mean time per iteration (Criterion) |
| **Hardware** | Lenovo Thinkpad X1 Carbon (Gen 5) |
| **Measured** | 2021-01 |
| **Last commit** | 2021-08-05 |
| **Platforms** | Any |
| **Install** | cargo add rawbson (superseded by bson::raw) |
| **Links** | [repository](https://github.com/jcdyer/rawbson) · [documentation](https://docs.rs/rawbson) · [benchmark](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/criterion-report/report/index.html) |

## Verdict

The published Criterion report backs the claims against bson 1.1's Document: iterating a 1000-key document straight from bytes took 29.0 us against 533.8 us, and reaching a value nested 1000 levels deep 33.5 us against 1.297 ms (about 18x and 39x, derived from page data); as the README warns, fetching 50 keys was 2.6x slower than parsing once. But the design was adopted by the default itself: the bson crate now ships RawDocument and RawDocumentBuf with the same API and the same wording, so rawbson, last released in January 2021, no longer has an edge over bson.

**Why tier B:** First-party Criterion report with the benchmark code in the repository, plus a third-party January 2021 benchmark in NoProto's README that also found reading from raw bytes about 10x faster than bson's Document for all fields and over 100x for one field (derived from page data); no OS or rustc version for either.

## Skip it when

- Always: use bson::RawDocumentBuf and RawDocument from the bson crate, which provide the same zero-copy access and are maintained
- You repeatedly look up many keys in one document: a parsed Document is faster there

## How it is fast

It keeps the document as its BSON bytes and walks the length-prefixed elements on demand, so nothing is allocated or copied until a value is read. bson::Document decodes every element into an ordered map up front, which pays off only when many keys are looked up repeatedly.

## What it costs

- Values are validated lazily, so access returns Result<Option<_>>
- Key lookup is a linear scan

## Problems with the evidence

- Measured against bson 1.1; the default crate has since gained the same raw types
- No OS or rustc version; one Criterion run on a laptop
- The README calls its performance section a TODO
- Third-party numbers: the README of NoProto, a competing serialization format by Scott Lott (benchmark results added in January 2021), ran the flatbuffers benchmark object through bson and rawbson and reported, in operations per millisecond, decoding all fields at 1117 for rawbson vs 116 for bson and decoding one field at 17857 vs 123, with encoding and single-field updates level (130 vs 129 and 89 vs 90); no hardware or crate versions are given.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-10</summary>

> accessing individual elements within a document and iterating over the elements in order are much faster operations than with the [`bson::Document`] type.
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/README.md)

> creating a parsed [`bson::Document`], which has O(1) element access becomes faster when repeatedly accessing random elements within the document.
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/README.md)

> Thinkpad X1 Carbon (Gen 5) can be found in the ./criterion-report directory.
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/README.md)

> bson = {version = "1.1", features = ["decimal128"] }
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/Cargo.toml)

> /// In this benchmark, we construct a flat document of 1000 keys, and
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/benches/rawbson.rs)

> for depth in &[10, 100, 1000] {
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/benches/rawbson.rs)

> for count in &[1, 10, 20, 30, 40, 50] {
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/benches/rawbson.rs)

> Mean 29.011 us 29.046 us 29.084 us
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/criterion-report/iter-broad-from-bytes/raw/report/index.html)

> Mean 533.00 us 533.76 us 534.52 us
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/criterion-report/iter-broad-from-bytes/parsed/report/index.html)

> Mean 33.404 us 33.542 us 33.721 us
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/criterion-report/access-deep-from-bytes/raw/1000/report/index.html)

> Mean 1.2903 ms 1.2971 ms 1.3091 ms
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/criterion-report/access-deep-from-bytes/parsed/1000/report/index.html)

> Mean 29.079 us 29.142 us 29.215 us
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/criterion-report/access-broad-from-bytes/raw/1/report/index.html)

> Mean 469.81 us 471.87 us 475.50 us
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/criterion-report/access-broad-from-bytes/parsed/1/report/index.html)

> Mean 1.2331 ms 1.2401 ms 1.2499 ms
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/criterion-report/access-broad-from-bytes/raw/50/report/index.html)

> Mean 467.55 us 468.17 us 468.82 us
>
> — [github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917…](https://github.com/jcdyer/rawbson/blob/ec7dabd6b348ecdc9ebd6ff989bfb7544917d67a/criterion-report/access-broad-from-bytes/parsed/50/report/index.html)

> //! This module provides two document types, [`RawDocumentBuf`] and `&RawDocument`
>
> — [github.com/mongodb/bson-rust/blob/c00457d8a8115076aaecddfb2788e737f…](https://github.com/mongodb/bson-rust/blob/c00457d8a8115076aaecddfb2788e737f51ad4ea/src/raw.rs)

> //! the bytes contained in the document are not fully validated until trying to access the contained
>
> — [github.com/mongodb/bson-rust/blob/c00457d8a8115076aaecddfb2788e737f…](https://github.com/mongodb/bson-rust/blob/c00457d8a8115076aaecddfb2788e737f51ad4ea/src/raw.rs)

> |            [bson](https://crates.io/crates/bson)           |     129 |        116 |      123 |       90 |          414 |         216 |
>
> — [raw.githubusercontent.com/only-cliches/NoProto/0cac7dd593bc5b7e662b…](https://raw.githubusercontent.com/only-cliches/NoProto/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

> |         [rawbson](https://crates.io/crates/rawbson)        |     130 |       1117 |    17857 |       89 |          414 |         216 |
>
> — [raw.githubusercontent.com/only-cliches/NoProto/0cac7dd593bc5b7e662b…](https://raw.githubusercontent.com/only-cliches/NoProto/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

> **Legend**: Ops / Millisecond, higher is better
>
> — [raw.githubusercontent.com/only-cliches/NoProto/0cac7dd593bc5b7e662b…](https://raw.githubusercontent.com/only-cliches/NoProto/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

> - **Decode 1**: Deserialize the test object from the `Vec<u8>` into one field.
>
> — [raw.githubusercontent.com/only-cliches/NoProto/0cac7dd593bc5b7e662b…](https://raw.githubusercontent.com/only-cliches/NoProto/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

> The format and data used in the benchmarks were taken from the `flatbuffers` benchmarks github repo.
>
> — [raw.githubusercontent.com/only-cliches/NoProto/0cac7dd593bc5b7e662b…](https://raw.githubusercontent.com/only-cliches/NoProto/0cac7dd593bc5b7e662b6d05e91ebbe2ab6a2ba9/README.md)

</details>

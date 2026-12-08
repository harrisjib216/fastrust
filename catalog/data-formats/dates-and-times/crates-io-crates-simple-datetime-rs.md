# simple-datetime-rs (lightweight date and time library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Dates and times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · ⚪ unknown

> Small date/time crate whose 17x-faster-than-chrono parsing figure skips validation chrono performs; on full RFC 3339 datetimes it reports 1.3x.

| | |
|---|---|
| **Beats** | chrono 0.4.42: NaiveDate/NaiveTime::parse_from_str with a format string, and DateTime::parse_from_rfc3339 |
| **Claimed result** | Date parsing 6.13 ns vs 105.41 ns (17.2x); time parsing 7.19 ns vs 89.11 ns (12.4x); RFC 3339 datetime parsing 43.67 ns vs 58.70 ns (1.3x). |
| **Workload** | criterion micro-benchmarks on fixed inputs: "2023-06-15" (chrono with "%Y-%m-%d"), "14:30:45" (chrono with "%H:%M:%S") and "2023-06-15T14:30:45Z" (chrono parse_from_rfc3339); bench profile with lto = true and codegen-units = 1. |
| **Metric** | latency |
| **Toolchain** | Not stated; bench profile opt-level 3, lto = true, codegen-units = 1; chrono 0.4.42 in Cargo.lock |
| **Platforms** | portable; WASM via wasm-bindgen |
| **Install** | cargo add simple-datetime-rs |
| **Links** | [documentation](https://docs.rs/simple-datetime-rs) · [benchmark](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/README.md) |

## Verdict

The headline 17.2x (date) and 12.4x (time) parsing figures compare a fixed-position digit reader that does not range-check month, day or hour against chrono's general strftime-style parse_from_str, which interprets a format string and validates the result. On the one like-for-like case, a full RFC 3339 datetime against chrono's dedicated parse_from_rfc3339, the README reports 43.67 vs 58.70 ns, 1.3x.

**Why tier C:** First-party criterion numbers with the benchmark code shipped in the crate, but no hardware, rustc version or date stated, and the linked repository is not public.

## Use it when

- You only need plain date/time structs from trusted fixed-format strings and want no dependencies

## Skip it when

- Untrusted input: "2023-99-99" parses as a Date, because neither the parser nor Date::new checks ranges
- You need time zones, DST rules or a widely used, audited library
- You are comparing against chrono's fixed-format parsers: the large ratios are against its strftime path

## How it is fast

Date and Time FromStr check the separator positions, read fixed byte ranges as decimal digits and store them as u64 fields with no range check; chrono's parse_from_str walks a format string through its generic Parsed accumulator and validates the date.

## What it costs

- Accepts out-of-range dates and times; Date::new(2020, 49, 32) is a value you must normalize() yourself
- Very little adoption

## Problems with the evidence

- The 17.2x and 12.4x rows compare an unvalidated fixed-layout reader with chrono's format-string parser, so the two do different work
- No hardware, rustc version or benchmark date stated; single fixed inputs
- Measured against chrono 0.4.42; chrono 0.4.43 (2026) rewrote parse_from_rfc3339, which may change the 1.3x row
- The repository named in Cargo.toml (gitlab.com/Efimster/date) is not publicly reachable; the benchmark code is only in the published crate

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> | Date Parsing | **6.13 ns** | 105.41 ns | **🚀 simple-datetime-rs 17.2x faster** |
>
> — [docs.rs/crate/simple-datetime-rs/0.3.0/source/README.md](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/README.md)

> | Time Parsing | **7.19 ns** | 89.11 ns | **🚀 simple-datetime-rs 12.4x faster** |
>
> — [docs.rs/crate/simple-datetime-rs/0.3.0/source/README.md](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/README.md)

> | DateTime Parsing | **43.67 ns** | 58.70 ns | **🚀 simple-datetime-rs 1.3x faster** |
>
> — [docs.rs/crate/simple-datetime-rs/0.3.0/source/README.md](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/README.md)

> b.iter(|| black_box(NaiveDate::parse_from_str(date_str, "%Y-%m-%d").unwrap()))
>
> — [docs.rs/crate/simple-datetime-rs/0.3.0/source/benches/performance_c…](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/benches/performance_comparison.rs)

> b.iter(|| black_box(NaiveTime::parse_from_str(time_str, "%H:%M:%S").unwrap()))
>
> — [docs.rs/crate/simple-datetime-rs/0.3.0/source/benches/performance_c…](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/benches/performance_comparison.rs)

> b.iter(|| black_box(ChronoDateTime::parse_from_rfc3339(datetime_str).unwrap()))
>
> — [docs.rs/crate/simple-datetime-rs/0.3.0/source/benches/performance_c…](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/benches/performance_comparison.rs)

> Ok(Date::new(year, month, day))
>
> — [docs.rs/crate/simple-datetime-rs/0.3.0/source/src/date.rs](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/src/date.rs)

> let date = Date { year, month, day };
>
> — [docs.rs/crate/simple-datetime-rs/0.3.0/source/src/date.rs](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/src/date.rs)

> let invalid_date = Date::new(2020, 49, 32); // Month 49, Day 32
>
> — [docs.rs/crate/simple-datetime-rs/0.3.0/source/README.md](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/README.md)

> lto = true
>
> — [docs.rs/crate/simple-datetime-rs/0.3.0/source/Cargo.toml.orig](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/Cargo.toml.orig)

> repository = "https://gitlab.com/Efimster/date"
>
> — [docs.rs/crate/simple-datetime-rs/0.3.0/source/Cargo.toml.orig](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/Cargo.toml.orig)

> name = "chrono" version = "0.4.42"
>
> — [docs.rs/crate/simple-datetime-rs/0.3.0/source/Cargo.lock](https://docs.rs/crate/simple-datetime-rs/0.3.0/source/Cargo.lock)

</details>

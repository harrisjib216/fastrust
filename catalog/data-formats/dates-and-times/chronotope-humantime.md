# humantime (RFC 3339 timestamps and human-readable durations)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Dates and times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> RFC 3339 timestamps and "15days 2min" durations; its 8x-10x lead over chrono was measured against chrono 0.4.0 in 2018, and the crate is now unmaintained.

| | |
|---|---|
| **Beats** | chrono 0.4.0's DateTime::parse_from_rfc3339 and format_with_items |
| **Claimed result** | Parse "2018-02-13T23:08:32Z": 24 vs 204 ns/iter (8.5x); with millis 28 vs 228 ns/iter; with nanos 36 vs 236 ns/iter. Format RFC 3339: 73 vs 737 ns/iter (10.1x). Ratios derived from page data. |
| **Workload** | One fixed timestamp parsed to SystemTime (humantime) or DateTime<FixedOffset> (chrono) at second, millisecond and nanosecond precision; one SystemTime formatted as RFC 3339 into a reused Vec, chrono using env_logger's format item list. Single-threaded bencher micro-benchmarks. |
| **Metric** | latency |
| **Toolchain** | Not stated (bencher crate, release build); chrono 0.4.0 as the dev-dependency |
| **Measured** | 2018-02-21 |
| **Last commit** | 2026-10-07 |
| **Platforms** | portable (std) |
| **Install** | cargo add humantime |
| **Links** | [repository](https://github.com/chronotope/humantime) · [documentation](https://docs.rs/humantime) · [benchmark](https://github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd78e459f202/README.md) |

## Verdict

The README's February 2018 benchmarks show humantime parsing an RFC 3339 timestamp in 24-36 ns against 204-236 ns for chrono, and formatting one in 73 ns against 737 ns. They were measured against chrono 0.4.0, which has since rewritten its RFC 3339 parser and formatter, and nobody has rerun them. In September 2026 RustSec marked humantime unmaintained, and its README now points new projects to jiff.

**Why tier C:** First-party numbers with the benchmark code in the repository, but no hardware or rustc version, and they date from 2018.

## Use it when

- Existing code that already uses humantime for duration strings like "2h 15min" and is not ready to migrate

## Skip it when

- New projects: the README and RustSec both point to jiff, whose friendly duration format covers humantime's use cases
- You picked it for the 10x figure: that was against chrono 0.4.0, before chrono's 2023 and 2026 RFC 3339 rewrites
- You need time zones or offsets other than Z: humantime parses into SystemTime

## How it is fast

RFC 3339 has a fixed layout, so humantime reads digits at fixed byte offsets, checks the ranges and computes seconds since the epoch directly into a SystemTime; formatting writes digits into a fixed-size byte buffer. chrono 0.4.0 went through its general format-item machinery and a Parsed accumulator.

## What it costs

- Only UTC timestamps; no calendar arithmetic or time zones
- Unmaintained since 2026: no new features, and RustSec flags it in cargo audit

## Problems with the evidence

- Numbers committed on 2018-02-21 against chrono 0.4.0 and never republished
- chrono's parse_from_rfc3339 now calls a dedicated parse_rfc3339 function instead of the generic format items it used in 2018
- No hardware or rustc version stated; single fixed inputs
- humantime returns a SystemTime while chrono builds a DateTime<FixedOffset>, so the two do different work

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Timestamp parsing/formatting is super-fast because format is basically fixed.
>
> — [github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd…](https://github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd78e459f202/README.md)

> test rfc3339_chrono            ... bench:         737 ns/iter (+/- 37)
>
> — [github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd…](https://github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd78e459f202/README.md)

> test rfc3339_humantime_seconds ... bench:          73 ns/iter (+/- 2)
>
> — [github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd…](https://github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd78e459f202/README.md)

> test datetime_utc_parse_millis  ... bench:         228 ns/iter (+/- 11)
>
> — [github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd…](https://github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd78e459f202/README.md)

> test datetime_utc_parse_nanos   ... bench:         236 ns/iter (+/- 10)
>
> — [github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd…](https://github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd78e459f202/README.md)

> test datetime_utc_parse_seconds ... bench:         204 ns/iter (+/- 18)
>
> — [github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd…](https://github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd78e459f202/README.md)

> test rfc3339_humantime_millis   ... bench:          28 ns/iter (+/- 1)
>
> — [github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd…](https://github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd78e459f202/README.md)

> test rfc3339_humantime_nanos    ... bench:          36 ns/iter (+/- 2)
>
> — [github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd…](https://github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd78e459f202/README.md)

> test rfc3339_humantime_seconds  ... bench:          24 ns/iter (+/- 1)
>
> — [github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd…](https://github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd78e459f202/README.md)

> b.iter(|| DateTime::parse_from_rfc3339("2018-02-13T23:08:32Z").unwrap());
>
> — [github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd…](https://github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd78e459f202/benches/datetime_parse.rs)

> chrono = "0.4.0"
>
> — [github.com/chronotope/humantime/blob/7291944f4a626e00b8c57f67824253…](https://github.com/chronotope/humantime/blob/7291944f4a626e00b8c57f678242532395035b22/Cargo.toml)

> humantime is no longer actively developed and new features will not be
>
> — [github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd…](https://github.com/chronotope/humantime/blob/997ff566cc731e3ece5c792c8b83dd78e459f202/README.md)

> id = "RUSTSEC-2026-0542"
>
> — [github.com/rustsec/advisory-db/blob/35cac1c5054654c38bccc4e77818412…](https://github.com/rustsec/advisory-db/blob/35cac1c5054654c38bccc4e77818412dd03f1f3d/crates/humantime/RUSTSEC-2026-0542.md)

> pub fn parse_from_rfc3339(s: &str) -> ParseResult<DateTime<FixedOffset>> { parse_rfc3339(s) }
>
> — [github.com/chronotope/chrono/blob/6adaa5240c26fecb7bd9077334a91f8f6…](https://github.com/chronotope/chrono/blob/6adaa5240c26fecb7bd9077334a91f8f67f4f3fe/src/datetime/mod.rs)

</details>

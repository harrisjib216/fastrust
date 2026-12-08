# speedate (RFC 3339 / ISO 8601 parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Dates and times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Lax RFC 3339 parser from pydantic: 9 ns vs 182 ns for chrono in 2022, measured before chrono rewrote its RFC 3339 parser twice.

| | |
|---|---|
| **Beats** | chrono 0.4.19's DateTime::parse_from_rfc3339 |
| **Claimed result** | Valid RFC 3339 datetime: 9 ns/iter vs 182 ns/iter for chrono (iso8601: 77 ns/iter); invalid datetime: 6 vs 50 ns/iter; from a Unix timestamp: 9 vs 10 ns/iter. |
| **Workload** | Parse "2000-01-01T00:02:03Z" and read its fields; reject "2000-01-01T25:02:03Z"; build a datetime from the timestamp 1654617803. Single-threaded libtest #[bench]. |
| **Metric** | latency |
| **Toolchain** | Nightly Rust (libtest #[bench]); version not stated |
| **Measured** | 2022-06-07 |
| **Last commit** | 2026-10-15 |
| **Platforms** | All Rust targets; no_std without the default std feature |
| **Install** | cargo add speedate |
| **Links** | [repository](https://github.com/pydantic/speedate) · [documentation](https://docs.rs/speedate) · [benchmark](https://github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea022d4ea8/README.md) |

## Verdict

The README's June 2022 micro-benchmarks show speedate parsing an RFC 3339 datetime in 9 ns against 182 ns for chrono, and rejecting an invalid one in 6 ns against 50 ns. They were run against chrono 0.4.19, and chrono has since rewritten parse_from_rfc3339 twice (0.4.27 in 2023, 0.4.43 in 2026), so today's gap is unmeasured. Building a datetime from a timestamp was a tie.

**Why tier C:** First-party numbers; the benchmark code is in the repository, but no hardware or rustc version is stated and the figures date from 2022.

## Use it when

- Validating or decoding many RFC 3339 / ISO 8601 strings where you need the fields, as pydantic does
- You want ISO 8601 durations and lax separators (space, underscore, lowercase t and z) accepted

## Skip it when

- You need time zone rules, formatting or calendar arithmetic: speedate parses into plain structs with fixed offsets
- You are choosing it for the 20x figure: that was measured against chrono 0.4.19, before two rewrites of chrono's parser

## How it is fast

It reads fixed-position ASCII digits straight from the byte slice into a plain struct of date fields, time fields and an optional offset, with no format description to interpret. chrono 0.4.19 ran RFC 3339 input through its generic item parser into a Parsed accumulator and then validated and built a DateTime<FixedOffset>.

## What it costs

- Lax by design: accepts some inputs strict RFC 3339 rejects
- No time zone database; offsets only

## Problems with the evidence

- The README numbers were committed on 2022-06-07 against chrono 0.4.19 and iso8601 0.4.1; the benchmark now builds against chrono 0.4.45, but the results were never republished
- chrono's parse_from_rfc3339 moved to a dedicated RFC 3339 parser in 0.4.27 (2023) and was rewritten again in 0.4.43 (2026) to skip its generic Parsed type
- Nanosecond microbenchmarks on single fixed inputs, with no hardware stated
- speedate returns fields and an offset; chrono builds a full DateTime<FixedOffset>, so the two do different amounts of work

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-05</summary>

> **speedate** is significantly faster than
>
> — [github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea0…](https://github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea022d4ea8/README.md)

> is a lax† **RFC 3339** date and time parser
>
> — [github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea0…](https://github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea022d4ea8/README.md)

> test datetime_ok_speedate    ... bench:           9 ns/iter (+/- 0)
>
> — [github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea0…](https://github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea022d4ea8/README.md)

> test datetime_ok_chrono      ... bench:         182 ns/iter (+/- 0)
>
> — [github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea0…](https://github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea022d4ea8/README.md)

> test datetime_ok_iso8601     ... bench:          77 ns/iter (+/- 1)
>
> — [github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea0…](https://github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea022d4ea8/README.md)

> test datetime_error_speedate ... bench:           6 ns/iter (+/- 0)
>
> — [github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea0…](https://github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea022d4ea8/README.md)

> test datetime_error_chrono   ... bench:          50 ns/iter (+/- 1)
>
> — [github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea0…](https://github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea022d4ea8/README.md)

> test timestamp_ok_speedate   ... bench:           9 ns/iter (+/- 0)
>
> — [github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea0…](https://github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea022d4ea8/README.md)

> test timestamp_ok_chrono     ... bench:          10 ns/iter (+/- 0)
>
> — [github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea0…](https://github.com/pydantic/speedate/blob/6a323c655ac8ec055b895b19c3c509ea022d4ea8/README.md)

> chrono = "0.4.19"
>
> — [github.com/pydantic/speedate/blob/a53ec14a68a5a685fce372d95738b4e2f…](https://github.com/pydantic/speedate/blob/a53ec14a68a5a685fce372d95738b4e2f7530378/Cargo.toml)

> pub fn parse_from_rfc3339(s: &str) -> ParseResult<DateTime<FixedOffset>> { parse_rfc3339(s) }
>
> — [github.com/chronotope/chrono/blob/6adaa5240c26fecb7bd9077334a91f8f6…](https://github.com/chronotope/chrono/blob/6adaa5240c26fecb7bd9077334a91f8f67f4f3fe/src/datetime/mod.rs)

</details>

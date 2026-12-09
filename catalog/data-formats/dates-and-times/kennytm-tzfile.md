# tzfile

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Dates and times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> chrono TimeZone backed by the system tz database that converted local time to UTC 2.1x faster than chrono-tz in 2019.

| | |
|---|---|
| **Beats** | chrono-tz 0.5 (time zone data compiled into the binary) |
| **Claimed result** | Asia/Tehran to UTC: &tzfile::Tz 107 ns, RcTz 125 ns, ArcTz 156 ns vs chrono_tz::Tz 227 ns; UTC to Asia/Tehran: 33 ns, 38 ns, 48 ns vs 43 ns; tz file parsing 16 µs |
| **Workload** | Convert one date-time between Asia/Tehran and UTC through chrono's TimeZone trait |
| **Metric** | time per conversion |
| **OS** | Unix (reads /usr/share/zoneinfo) |
| **Measured** | 2019-04 |
| **Last commit** | 2021-03-21 |
| **Platforms** | Unix for Tz::named/Tz::local; parsing works anywhere |
| **Install** | cargo add tzfile |
| **Links** | [repository](https://github.com/kennytm/tzfile) · [documentation](https://docs.rs/crate/tzfile) · [benchmark](https://github.com/kennytm/tzfile/blob/8c46bcbc8741ebe34630f3df913ce1e490de2990/README.md) |

## Verdict

For Asia/Tehran, converting local time to UTC took 107 ns with &tzfile::Tz against 227 ns for chrono_tz::Tz (2.1x, derived from page data); UTC to local was 33 ns against 43 ns, and the Arc variant was slower than chrono-tz at 48 ns. These are one zone on 2019 chrono-tz 0.5, parsing the system tz file costs 16 µs up front, and the crate hasn't been touched since 2021 while chrono itself is now flagged unmaintained in favour of jiff, which reads the system tz database natively.

**Why tier C:** First-party criterion figures with the bench code in the repository; hardware and toolchain aren't stated.

## Use it when

- You use chrono and want the OS's current tz data instead of a compiled-in copy

## Skip it when

- You can use jiff, which reads the system tz database itself
- You need leap seconds, POSIX TZ footer rules or Windows zone lookup

## How it is fast

It parses the OS tzfile once and caches a sorted table of local-time transitions, so local-to-UTC conversion is a binary search; chrono-tz 0.5 searched UTC transitions and then corrected for the offset.

## What it costs

- 16 µs to parse each zone file
- Far-future times can be wrong because POSIX TZ rules aren't parsed

## Problems with the evidence

- One time zone measured
- Against chrono-tz 0.5 from 2019
- Hardware and toolchain not stated
- ArcTz was slower than chrono-tz for UTC to local (48 ns vs 43 ns)

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> | `&tzfile::Tz`   | 107 ns            | 33 ns             | | `tzfile::RcTz`  | 125 ns            | 38 ns             | | `tzfile::ArcTz` | 156 ns            | 48 ns             | | `chrono_tz::Tz` | 227 ns            | 43 ns             |
>
> — [github.com/kennytm/tzfile/blob/8c46bcbc8741ebe34630f3df913ce1e490de…](https://github.com/kennytm/tzfile/blob/8c46bcbc8741ebe34630f3df913ce1e490de2990/README.md)

> Note: parsing the tz file has an upfront cost of 16 µs.
>
> — [github.com/kennytm/tzfile/blob/8c46bcbc8741ebe34630f3df913ce1e490de…](https://github.com/kennytm/tzfile/blob/8c46bcbc8741ebe34630f3df913ce1e490de2990/README.md)

> | Time zone type  | Asia/Tehran → UTC | UTC → Asia/Tehran |
>
> — [github.com/kennytm/tzfile/blob/8c46bcbc8741ebe34630f3df913ce1e490de…](https://github.com/kennytm/tzfile/blob/8c46bcbc8741ebe34630f3df913ce1e490de2990/README.md)

</details>

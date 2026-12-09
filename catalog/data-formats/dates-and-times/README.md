# Dates and times

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** chrono (marked unmaintained by RustSec in September 2026, which recommends jiff or time).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**datealgo (low-level Gregorian date and Unix time conversion algorithms)**](nakedible-datealgo-rs.md) | Neri-Schneider date algorithms as plain functions: 2-5x faster than chrono's and time's internal conversions in nanosecond micro-benchmarks. | C | ✅ Holds up |
| [**jiff (datetime parsing and printing)**](burntsushi-jiff.md) | Time-zone-aware datetime library whose own benchmarks parse about 3x and print 2.4x to 13x faster than chrono; chrono still wins some date arithmetic. | C | ✅ Holds up |
| [**fastemporal (Luxon-style datetimes with Temporal types, against Luxon)**](baselashraf81-fastemporal.md) | Luxon-like datetime API with TC39 Temporal types for Rust; its 7-216x is measured against Luxon on Node, not against chrono or jiff. | C | 🟡 Holds up in part |
| [**humantime (RFC 3339 timestamps and human-readable durations)**](chronotope-humantime.md) | RFC 3339 timestamps and "15days 2min" durations; its 8x-10x lead over chrono was measured against chrono 0.4.0 in 2018, and the crate is now unmaintained. | C | 🟡 Holds up in part |
| [**simple-datetime-rs (lightweight date and time library)**](crates-io-crates-simple-datetime-rs.md) | Small date/time crate whose 17x-faster-than-chrono parsing figure skips validation chrono performs; on full RFC 3339 datetimes it reports 1.3x. | C | 🟡 Holds up in part |
| [**speedate (RFC 3339 / ISO 8601 parser)**](pydantic-speedate.md) | Lax RFC 3339 parser from pydantic: 9 ns vs 182 ns for chrono in 2022, measured before chrono rewrote its RFC 3339 parser twice. | C | 🟡 Holds up in part |

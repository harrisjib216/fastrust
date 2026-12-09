# datealgo (low-level Gregorian date and Unix time conversion algorithms)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Dates and times](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Neri-Schneider date algorithms as plain functions: 2-5x faster than chrono's and time's internal conversions in nanosecond micro-benchmarks.

| | |
|---|---|
| **Beats** | The conversion routines inside chrono and time (plus httpdate and humantime), for rata die <-> (y, m, d) and SystemTime <-> broken-down datetime |
| **Claimed result** | date_to_rd 2.1 ns vs 6.5 ns (chrono) and 15.1 ns (time); rd_to_date 3.2 vs 8 and 24.3 ns; datetime_to_systemtime 5.1 vs 22.8 and 31.3 ns; systemtime_to_datetime 17.8 vs 98.4 and 44.1 ns |
| **Workload** | Criterion micro-benchmarks of single conversions over random inputs: date to rata die, rata die to date, and SystemTime to and from a broken-down UTC datetime. |
| **Metric** | time per call (mean) |
| **Hardware** | Intel Core i9-10900K @ 3.70GHz |
| **Last commit** | 2026-10-12 |
| **Platforms** | Any (no_std, no dependencies) |
| **Install** | cargo add datealgo |
| **Links** | [repository](https://github.com/nakedible/datealgo-rs) · [documentation](https://docs.rs/datealgo) · [benchmark](https://github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555c0dc5013009/README.md) |

## Verdict

The README's Criterion table on an i9-10900K has datealgo fastest in all four conversions: date_to_rd 2.1 ns against 6.5 ns for chrono and 15.1 ns for time, rd_to_date 3.2 vs 8 and 24.3 ns, and systemtime_to_datetime 17.8 vs 98.4 ns (chrono) and 44.1 ns (time). The algorithms are Cassio Neri and Lorenz Schneider's published Euclidean-affine date conversions, so the margin is algorithmic and plausible. These are nanosecond micro-benchmarks of single functions with no time zones or formatting, the author says they are not meant to be authoritative, and the published table predates jiff, which the repository's compare benchmarks now include but the README does not report.

**Why tier C:** First-party; the CPU is named and the Criterion benches and table-generating script are public, but the toolchain, date and library versions behind the table are not stated.

## Use it when

- You convert huge numbers of timestamps to calendar dates (log processing, columnar data) and need only UTC/Gregorian arithmetic
- You are writing your own date type and want the fastest core conversion routines

## Skip it when

- You need time zones, parsing or formatting: use jiff, time or chrono and keep this for the hot inner conversion

## How it is fast

Implements Neri and Schneider's Euclidean affine functions, which turn day counts into year, month and day with a few multiplications and shifts on shifted unsigned ranges instead of loops and branches over month lengths.

## What it costs

- Raw tuples and integer functions rather than a full date/time type

## Problems with the evidence

- Single-function micro-benchmarks in nanoseconds; the author warns surrounding code will dominate in practice
- The README table does not include jiff, now the recommended replacement for chrono

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Results on Intel(R) Core(TM) i9-10900K CPU @ 3.70GHz:
>
> — [github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555…](https://github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555c0dc5013009/README.md)

> | date_to_rd | **2.1 ns** | 3.3 ns | 3.3 ns | 3.6 ns | 15.1 ns | 6.5 ns |
>
> — [github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555…](https://github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555c0dc5013009/README.md)

> | rd_to_date | **3.2 ns** | 7.6 ns | 13.5 ns | 13.5 ns | 24.3 ns | 8 ns |
>
> — [github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555…](https://github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555c0dc5013009/README.md)

> | datetime_to_systemtime | **5.1 ns** | | 8.8 ns | 9 ns | 31.3 ns | 22.8 ns |
>
> — [github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555…](https://github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555c0dc5013009/README.md)

> | systemtime_to_datetime | **17.8 ns** | | 28.4 ns | 30.9 ns | 44.1 ns | 98.4 ns |
>
> — [github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555…](https://github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555c0dc5013009/README.md)

> These benchmarks are not meant to be authoritative, but rather illustrate the likely relative speed differences of the algorithms.
>
> — [github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555…](https://github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555c0dc5013009/README.md)

> group.bench_function("jiff", |b| b.iter_custom(bencher(rand_rd, |x| jiff::rd_to_date(black_box(x)))));
>
> — [github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555…](https://github.com/nakedible/datealgo-rs/blob/737ce4aeb4990a0c71703390b3555c0dc5013009/benches/compare.rs)

</details>

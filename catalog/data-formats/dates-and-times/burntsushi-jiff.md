# jiff (datetime parsing and printing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Dates and times](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Unlicense OR MIT` · 🟢 active

> Time-zone-aware datetime library whose own benchmarks parse about 3x and print 2.4x to 13x faster than chrono; chrono still wins some date arithmetic.

| | |
|---|---|
| **Beats** | chrono 0.4 (0.4.38 or later) parsing and formatting |
| **Claimed result** | Parse civil datetime: 24.9 ns vs 73.6 ns for chrono; RFC 2822: 19.3 vs 59.9 ns; strptime one-shot: 63.6 vs 197.8 ns; print RFC 3339 to a buffer: 17.0 vs 64.2 ns; print civil datetime: 11.3 vs 147.4 ns. Chrono is faster at adding days within a year: 2.1 vs 6.5 ns. |
| **Workload** | Criterion microbenchmarks in jiff's bench crate: parsing "2024-06-30T09:46:00", an RFC 2822 string and a strptime format; printing RFC 3339, RFC 2822 and strftime output; date, timestamp and zoned arithmetic. |
| **Metric** | latency |
| **Toolchain** | cargo bench with criterion; rustc not stated |
| **Measured** | 2026-01-05 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Unix, Windows, macOS and wasm; reads the system time zone database or bundles one |
| **Install** | cargo add jiff |
| **Links** | [repository](https://github.com/BurntSushi/jiff) · [documentation](https://docs.rs/jiff) · [benchmark](https://github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef75011b296/COMPARE.md) |

## Verdict

Jiff's criterion comparison, updated in January 2026, has it about 3x faster than chrono at parsing a civil datetime (24.9 vs 73.6 ns), RFC 2822 and strptime-style input, and 2.4x to 13x faster at printing. The claim is stated with its limits: chrono stays faster at several date-arithmetic operations, by up to about 3x.

**Why tier C:** First-party; the benchmark crate is public and runnable with cargo bench, but no CPU, OS or rustc version is stated.

## Use it when

- Services that parse or print many timestamps, such as log processing or serialization
- You need time zone handling (DST transitions, the tz database) as well as fast parsing

## Skip it when

- Hot loops dominated by adding days to dates, where chrono measured 2x to 3x faster
- An existing chrono codebase where date handling is not a measured bottleneck: the APIs differ substantially

## How it is fast

Each format has its own parser and printer that read and write ASCII digits directly, where chrono's string parsing collects fields into an intermediate Parsed value through a list of format items and then validates it, and its printing goes through a generic formatter.

## What it costs

- Some arithmetic is slower than chrono: adding days to a date took 6.5 ns against 2.1 ns
- A different API from chrono: switching means rewriting date code

## Problems with the evidence

- First-party numbers from jiff's author, with no hardware or rustc version stated
- The table was produced on jiff 0.2.x in January 2026; jiff 1.0 has shipped since
- chrono's version is given only as 0.4.38 in the section heading; chrono 0.4.43 (January 2026) later rewrote its RFC 3339 parser, which the table does not cover
- Single-input microbenchmarks

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-05</summary>

> ## [`chrono`](https://docs.rs/chrono) (v0.4.38)
>
> — [github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef7501…](https://github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef75011b296/COMPARE.md)

> There are some cases where Chrono is faster than Jiff
>
> — [github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef7501…](https://github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef75011b296/COMPARE.md)

> With that said, Jiff is uniformly faster than Chrono when it comes to printing and parsing.
>
> — [github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef7501…](https://github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef75011b296/COMPARE.md)

> $ critcmp base -g '(.*)/(?:jiff|chrono)$'
>
> — [github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef7501…](https://github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef75011b296/COMPARE.md)

> parse/civil_datetime                                            2.95     73.6±0.72ns        ? ?/sec    1.00     24.9±0.19ns        ? ?/sec
>
> — [github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef7501…](https://github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef75011b296/COMPARE.md)

> parse/rfc2822                                                   3.09     59.9±0.30ns        ? ?/sec    1.00     19.3±0.17ns        ? ?/sec
>
> — [github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef7501…](https://github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef75011b296/COMPARE.md)

> parse/strptime/oneshot                                          3.11    197.8±0.80ns        ? ?/sec    1.00     63.6±1.19ns        ? ?/sec
>
> — [github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef7501…](https://github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef75011b296/COMPARE.md)

> print/rfc3339/buffer                                            3.79     64.2±0.56ns        ? ?/sec    1.00     17.0±0.14ns        ? ?/sec
>
> — [github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef7501…](https://github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef75011b296/COMPARE.md)

> print/civil_datetime                                            13.10   147.4±0.60ns        ? ?/sec    1.00     11.3±0.04ns        ? ?/sec
>
> — [github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef7501…](https://github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef75011b296/COMPARE.md)

> date/add_days/sameyear/duration                                 1.00      2.1±0.01ns        ? ?/sec    3.08      6.5±0.05ns        ? ?/sec
>
> — [github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef7501…](https://github.com/BurntSushi/jiff/blob/f91247c0222cdd0749aa2f5a54588ef75011b296/COMPARE.md)

</details>

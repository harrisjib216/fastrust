# b10 (fixed-exponent decimal numbers, formatting and parsing against std)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `CC0-1.0` · 🟡 stale

> Decimal counts with compile-time exponents whose Display and FromStr run 1.2-3x faster than formatting u64 or parsing f64.

| | |
|---|---|
| **Beats** | std's Display (write! of u64 with the same decimal layout built by hand) and str::parse into u64 and f64 |
| **Claimed result** | format: natural 6.72 vs u64 8.59 ns; milli 7.82 vs 19.87 ns; quecto 7.50 vs 22.50 ns. parse: nano 5.39 vs f64 7.78 ns; pico 7.81 vs f64 9.14 ns; integers 3.75 vs u64 3.12 ns (std faster) |
| **Workload** | Formatting counts with base-ten exponents (integers, fractions, sub-zero values, E notation) to an io::sink, and parsing the matching texts |
| **Metric** | ns per call (libtest #[bench]) |
| **Toolchain** | nightly (libtest bench) |
| **Last commit** | 2025-06-05 |
| **Platforms** | Any Rust target |
| **Install** | cargo add b10 |
| **Links** | [repository](https://github.com/pascaldekloe/b10) · [documentation](https://docs.rs/b10) · [benchmark](https://github.com/pascaldekloe/b10/blob/c039e3fd2ced59c00fee449b31f776c6f5bdee8d/README.md) |

## Verdict

The README only claims 'slighty faster' than std, and its libtest table bears that out: formatting a plain count took 6.72 ns vs 8.59 ns for a u64, a milli value 7.82 ns vs 19.87 ns for std writing the same 'int.frac' layout, and a quecto value 7.50 ns vs 22.50 ns; parsing a nano fraction took 5.39 ns vs 7.78 ns for f64 and a pico exponent 7.81 ns vs 9.14 ns, i.e. 1.2-3x (ratios derived from page data). Parsing plain integers is slower than std (3.75 ns vs 3.12 ns for u64). The large formatting multiples come from std needing two numbers and zero padding to produce the same text. No hardware or compiler version is given.

**Why tier C:** First-party; the nightly libtest benches are public and each baseline is written next to its counterpart, but hardware and toolchain are not stated.

## Use it when

- Money, sensor or unit values with a fixed decimal scale that are formatted or parsed in bulk

## Skip it when

- Plain integer parsing, where std u64 parsing was faster
- Arbitrary or runtime-chosen precision

## How it is fast

Stores a u64 count with the base-ten exponent fixed as a const generic, so formatting places the decimal point without division by a runtime scale and parsing avoids float conversion.

## What it costs

- Exponent fixed at compile time; 64-bit range

## Problems with the evidence

- Integer parsing slower than std
- Large formatting multiples are against std producing the padded layout by hand
- No hardware stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Formatting and parsing performance is slighty faster than the Display and FromStr traits from the standard library.
>
> — [github.com/pascaldekloe/b10/blob/c039e3fd2ced59c00fee449b31f776c6f5…](https://github.com/pascaldekloe/b10/blob/c039e3fd2ced59c00fee449b31f776c6f5bdee8d/README.md)

> test fmt_tests::format_fraction_milli      ... bench:           7.82 ns/iter (+/- 0.05) test fmt_tests::format_fraction_u64        ... bench:          19.87 ns/iter (+/- 0.37) test fmt_tests::format_integer_natural     ... bench:           6.72 ns/iter (+/- 0.07) test fmt_tests::format_integer_u64         ... bench:           8.59 ns/iter (+/- 0.07) test fmt_tests::format_sub_zero_quecto     ... b…
>
> — [github.com/pascaldekloe/b10/blob/c039e3fd2ced59c00fee449b31f776c6f5…](https://github.com/pascaldekloe/b10/blob/c039e3fd2ced59c00fee449b31f776c6f5bdee8d/README.md)

> /// Standard u64 formatting is the baseline.
>
> — [github.com/pascaldekloe/b10/blob/c039e3fd2ced59c00fee449b31f776c6f5…](https://github.com/pascaldekloe/b10/blob/c039e3fd2ced59c00fee449b31f776c6f5bdee8d/benches/text.rs)

> write!(discard, "{int}.{frac:03}").unwrap();
>
> — [github.com/pascaldekloe/b10/blob/c039e3fd2ced59c00fee449b31f776c6f5…](https://github.com/pascaldekloe/b10/blob/c039e3fd2ced59c00fee449b31f776c6f5bdee8d/benches/text.rs)

> let got = black_box(f64::from_str(text)).unwrap();
>
> — [github.com/pascaldekloe/b10/blob/c039e3fd2ced59c00fee449b31f776c6f5…](https://github.com/pascaldekloe/b10/blob/c039e3fd2ced59c00fee449b31f776c6f5bdee8d/benches/text.rs)

</details>

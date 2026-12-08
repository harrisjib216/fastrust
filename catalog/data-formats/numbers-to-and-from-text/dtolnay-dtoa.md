# dtoa (Grisu2 float-to-string)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust port of Milo Yip's Grisu2 dtoa.h: 1.4x-1.7x faster than std's float Display, the slowest of the alternatives in dtoa-benchmark.

| | |
|---|---|
| **Beats** | std's Display for f64 (format!, to_string, write!) |
| **Claimed result** | 41.3 ns vs 68.8 ns per value (1.67x) on Threadripper 9975WX; 46.1 ns vs 63.9 ns (1.39x) on Apple M4 Max. zmij: 8.5 ns and 5.9 ns on the same machines (4.9x and 7.8x faster than dtoa, derived from page data). |
| **Workload** | Random f64 bit patterns truncated to 1-17 significant digits, equal counts per precision; fastest of several passes per precision group, averaged over the 17 groups; one format_finite call per value. |
| **Metric** | latency |
| **Hardware** | AMD Ryzen Threadripper 9975WX; Apple M4 Max |
| **Toolchain** | Rust 1.97.0, --release, -C target-cpu=native (repo .cargo/config.toml) |
| **Measured** | 2026-07-12 |
| **Last commit** | 2026-08-05 |
| **Platforms** | portable; no_std |
| **Install** | cargo add dtoa |
| **Links** | [repository](https://github.com/dtolnay/dtoa) · [documentation](https://docs.rs/dtoa) · [benchmark](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/README.md) |

## Verdict

dtoa is faster than std, but only just. On Rust 1.97.0, dtoa-benchmark measures 41.3 ns per f64 against 68.8 ns for libcore on a Threadripper 9975WX (1.67x) and 46.1 vs 63.9 ns on an M4 Max (1.39x). That is the smallest lead in the table: ryu, lexical, teju and zmij all beat it, and zmij, from the same author, is 4.9x-7.8x faster than dtoa.

**Why tier A:** Public benchmark (cargo run --release) with CPUs, Rust 1.97.0 and -C target-cpu=native (repo config) stated; maintained by dtoa's author.

## Use it when

- Existing code already on dtoa, where switching is not worth the churn

## Skip it when

- New code: zmij, from the same author, is 4.9x-7.8x faster in the same benchmark; ryu and teju are also faster
- You need std's exact Display output; check the format of large and small magnitudes first

## How it is fast

A line-by-line port of RapidJSON's dtoa.h (Grisu2): a cached power of ten and 64-bit integer arithmetic generate the digits without a big-integer fallback, written into a stack Buffer instead of through core::fmt::Formatter.

## What it costs

- Grisu2 does not guarantee the shortest round-trip output, unlike std's Grisu3 with Dragon4 fallback, ryu or zmij

## Problems with the evidence

- The dtoa README shows only a chart; the text numbers are in the dtoa-benchmark table
- First-party benchmark: dtolnay maintains both dtoa and dtoa-benchmark
- All libraries built with -C target-cpu=native
- std's Display never uses exponent notation, so for extreme values it writes more characters, which inflates its time

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> The implementation is a straightforward Rust port of [Milo Yip]'s C++ implementation [dtoa.h].
>
> — [github.com/dtolnay/dtoa/blob/5a197b4105dc646536e7678b102f097ff4be7c…](https://github.com/dtolnay/dtoa/blob/5a197b4105dc646536e7678b102f097ff4be7c72/README.md)

> This crate provides fast conversion of floating point primitives to decimal strings.
>
> — [github.com/dtolnay/dtoa/blob/5a197b4105dc646536e7678b102f097ff4be7c…](https://github.com/dtolnay/dtoa/blob/5a197b4105dc646536e7678b102f097ff4be7c72/README.md)

> The following results are measured on a 2025 AMD Ryzen Threadripper 9975WX and 2024 Apple M4 Max, each using Rust 1.97.0:
>
> — [github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc410…](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/README.md)

> <tr><td><a href="https://doc.rust-lang.org/std/fmt/trait.Display.html">libcore</a></td><td align="right">68.8</td><td align="right">1.00&times;</td><td align="right">63.9</td><td align="right">1.00&times;</td></tr>
>
> — [github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc410…](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/README.md)

> <tr><td><a href="https://github.com/dtolnay/dtoa">dtoa</a></td><td align="right">41.3</td><td align="right">1.67&times;</td><td align="right">46.1</td><td align="right">1.39&times;</td></tr>
>
> — [github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc410…](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/README.md)

> <tr><td><a href="https://github.com/dtolnay/zmij">zmij</a></td><td align="right">8.5</td><td align="right">8.09&times;</td><td align="right">5.9</td><td align="right">10.83&times;</td></tr>
>
> — [github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc410…](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/README.md)

> rustflags = ["-Ctarget-cpu=native"]
>
> — [github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc410…](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/.cargo/config.toml)

</details>

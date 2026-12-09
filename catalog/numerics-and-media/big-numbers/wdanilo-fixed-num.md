# fixed_num (Dec19x19 fixed-point decimal)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> i128 fixed-point decimal with 19 integer and 19 fraction digits; 6x-40x faster than rust_decimal on add, compare and sum, but slower to multiply, divide and parse.

| | |
|---|---|
| **Beats** | rust_decimal 1.x Decimal (128-bit floating-point decimal) |
| **Claimed result** | ancdec's README (i7-10750H), ns, fixed_num vs rust_decimal: add 1.9 vs 12.5, cmp 0.97 vs 9.7, sum of 10 2.8 vs 118, mul 22.1 vs 13.4, div 40.0 vs 27.6, parse 407 vs 12.8, display 313 vs 120, workflow 1,503 vs 115.4. fixed_num's README, throughput relative to Dec19x19 = 1.00: rust_decimal add 0.05, mul_fxf 1.07. Ratios: 6.6x, 10x and 42x faster; 1.65x, 1.45x, 32x, 2.6x and 13x slower (derived from page data) |
| **Workload** | ancdec's criterion comparison: single operations on identical inputs, parse, display, a 10-element sum and a parse-add-mul-div-round workflow. fixed_num's own table: normalized throughput of 26 operations against f64, rust_decimal, bigdecimal, decimal, decimal_rs and fastnum. |
| **Metric** | time |
| **Hardware** | Intel Core i7-10750H @ 2.60GHz (ancdec's table); not stated for fixed_num's table |
| **Toolchain** | ancdec's table: Rust 1.87.0 nightly, release mode; fixed_num's README recommends lto = "fat" and target-cpu=native but does not say what its table used |
| **Measured** | 2026-05 |
| **Last commit** | 2026-07-11 |
| **Platforms** | Portable (i128-based) |
| **Install** | cargo add fixed_num |
| **Links** | [repository](https://github.com/wdanilo/fixed-num) · [documentation](https://docs.rs/fixed_num) · [benchmark](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md) |

## Verdict

On pre-built values fixed_num is much faster than rust_decimal for addition (1.9 vs 12.5 ns), comparison and summation, as both its own table and an independent benchmark show. The same independent benchmark has it slower on multiplication (22.1 vs 13.4 ns) and division, 32x slower to parse (407 vs 12.8 ns) and 13x slower on a parse-add-mul-div-round workflow (1,503 vs 115.4 ns).

**Why tier B:** The ns figures come from ancdec's README, independent of fixed_num's author (written by a competing crate's author), with public code, CPU and rustc stated. fixed_num's own table gives normalized throughput only, with no hardware or date.

## Use it when

- Hot loops of addition, subtraction, comparison and summation on values already in memory (backtesting, technical analysis)
- 19 fractional digits fixed is the precision you want

## Skip it when

- Your workload parses or formats decimals: 32x slower parsing made it 13x slower than rust_decimal end to end
- Multiplication and division dominate

## How it is fast

Values are i128 integers with a compile-time-fixed scale of 19 fractional digits, so addition, subtraction and comparison are single 128-bit integer operations with no scale alignment. Multiplication and division need 256-bit intermediates and rescaling, and parsing and formatting go through slower general code.

## What it costs

- Range fixed at about ±10^19 with 19 fractional digits
- Slow parsing and formatting

## Problems with the evidence

- The independent numbers come from ancdec's README, written by a competing crate's author, on Rust 1.87.0 nightly
- fixed_num's own table is from April 2025, gives no hardware or toolchain, and reports normalized throughput rather than times
- rust_decimal has a floating scale with up to 28 significant digits; fixed_num's scale is fixed, so the add comparison is not the same work

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> `Dec19x19` is a high-precision, high-performance fixed-point decimal type for Rust.
>
> — [github.com/wdanilo/fixed-num/blob/f794244b18b074a1ef6f826adc0351d54…](https://github.com/wdanilo/fixed-num/blob/f794244b18b074a1ef6f826adc0351d549c2faa0/crates/lib/README.md)

> Benchmarks measure normalized throughput. `1.00` = `Dec19x19` baseline.
>
> — [github.com/wdanilo/fixed-num/blob/f794244b18b074a1ef6f826adc0351d54…](https://github.com/wdanilo/fixed-num/blob/f794244b18b074a1ef6f826adc0351d549c2faa0/crates/lib/README.md)

> <td>add</td> <td style="color: rgba(255, 255, 255, 0.5); background-color: color-mix(in lch, #58760b 100%, #c41c0d); font-weight: normal;">1.24</td> <td style="color: rgba(255, 255, 255, 1.0); background-color: color-mix(in lch, #58760b 100%, #c41c0d); font-weight: bold;">1.00</td> <td style="color: rgba(255, 255, 255, 0.5); background-color: color-mix(in lch, #58760b 0%, #c41c0d); font-weight: no…
>
> — [github.com/wdanilo/fixed-num/blob/f794244b18b074a1ef6f826adc0351d54…](https://github.com/wdanilo/fixed-num/blob/f794244b18b074a1ef6f826adc0351d549c2faa0/crates/lib/README.md)

> <td>mul_fxf</td> <td style="color: rgba(255, 255, 255, 0.5);background-color: color-mix(in lch, #58760b 100%, #c41c0d);font-weight: normal;">63.30</td> <td style="color: rgba(255, 255, 255, 0.5);background-color: color-mix(in lch, #58760b 97%, #c41c0d);font-weight: normal;">1.00</td> <td style="color: rgba(255, 255, 255, 1);background-color: color-mix(in lch, #58760b 100%, #c41c0d);font-weight: bo…
>
> — [github.com/wdanilo/fixed-num/blob/f794244b18b074a1ef6f826adc0351d54…](https://github.com/wdanilo/fixed-num/blob/f794244b18b074a1ef6f826adc0351d549c2faa0/crates/lib/README.md)

> <th>rust_decimal</th>
>
> — [github.com/wdanilo/fixed-num/blob/f794244b18b074a1ef6f826adc0351d54…](https://github.com/wdanilo/fixed-num/blob/f794244b18b074a1ef6f826adc0351d549c2faa0/crates/lib/README.md)

> | Operation | ancdec8 | ancdec32 | ancdec | ancdec128 | rust_decimal | fastnum_d256 | fixed_num | bigdecimal |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **add** | 9.0 ns | 7.9 ns | 10.0 ns | 16.0 ns | 12.5 ns | 37.0 ns | **1.9 ns** 🥇 | 166 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **mul** | 14.6 ns | **8.9 ns** 🥇 | 12.8 ns | 18.1 ns | 13.4 ns | 22.8 ns | 22.1 ns | 58 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **div** | 14.0 ns | **12.0 ns** 🥇 | 19.4 ns | 33.9 ns | 27.6 ns | 171 ns | 40.0 ns | 287 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **cmp** | 3.8 ns | 6.8 ns | 8.5 ns | 12.3 ns | 9.7 ns | 14.8 ns | **0.97 ns** 🥇 | 8.6 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **parse** | **9.4 ns** 🥇 | 14.3 ns | 14.2 ns | 19.7 ns | 12.8 ns | 21.6 ns | 407 ns | 202 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **display** | 99 ns | **93 ns** 🥇 | 108 ns | 114.6 ns | 120 ns | 219 ns | 313 ns | 220 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **sum\_10** | 36.5 ns | 19.3 ns | 28.3 ns | 50.8 ns | 118 ns | 166.6 ns | **2.8 ns** 🥇 | 591 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **workflow**¹ | 30.0 ns | **21.1 ns** 🥇 | 39.5 ns | 100.6 ns | 115.4 ns | 305.9 ns | 1,503 ns | 1,048 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> ¹ workflow = parse → add → mul → div → round, all in one call.
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> *Benchmarked on Intel Core i7-10750H @ 2.60GHz, Rust 1.87.0 nightly, release mode*
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

</details>

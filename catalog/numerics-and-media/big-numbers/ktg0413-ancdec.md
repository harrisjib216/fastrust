# ancdec (anchored decimals with separate integer and fraction fields)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Decimals with separate integer and fraction fields in four widths; the 19+19-digit type is 1.05x-1.4x faster than rust_decimal on arithmetic, slower on rem and parse.

| | |
|---|---|
| **Beats** | rust_decimal 1.x Decimal (128-bit, 28 significant digits), in ancdec's 8-way criterion comparison |
| **Claimed result** | i7-10750H, ns, ancdec32 / AncDec (u64) / rust_decimal: add 7.9 / 10.0 / 12.5; mul 8.9 / 12.8 / 13.4; div 12.0 / 19.4 / 27.6; rem 13.9 / 24.3 / 15.3; abs 2.7 / 4.4 / 2.1; parse 14.3 / 14.2 / 12.8; workflow (parse, add, mul, div, round) 21.1 / 39.5 / 115.4. README: ancdec32 vs rust_decimal "mul 1.5×, div 2.3×, floor 4.9×, ceil 9.3×, workflow 5.5×". AncDec (u64) vs rust_decimal: 1.25x add, 1.05x mul, 1.42x div, 2.9x workflow, 1.6x slower rem, 1.1x slower parse (ratios derived from page data) |
| **Workload** | criterion, 24 benchmark groups on identical inputs across four ancdec widths, rust_decimal, fastnum D256, fixed_num Dec19x19 and bigdecimal: single operations, parse, display, rounding, sqrt, chained operations, a 10-element sum and a parse-add-mul-div-round workflow. |
| **Metric** | time |
| **Hardware** | Intel Core i7-10750H @ 2.60GHz |
| **Toolchain** | Rust 1.87.0 nightly, release mode |
| **Measured** | 2026-05 |
| **Last commit** | 2026-08-31 |
| **Platforms** | Portable, no_std, no dependencies |
| **Install** | cargo add ancdec |
| **Links** | [repository](https://github.com/ktg0413/ancdec) · [documentation](https://docs.rs/ancdec) · [benchmark](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md) |

## Verdict

The README says ancdec32 beats rust_decimal across the board with "No category where rust_decimal leads ancdec32", but its own table has rust_decimal ahead on parse (12.8 vs 14.3 ns) and abs (2.1 vs 2.7 ns), and ancdec32 holds only 9+9 digits against rust_decimal's 28. The like-for-like 19+19-digit AncDec is 1.05x to 1.4x faster on add, mul and div and 2.9x on the parse-to-round workflow, but slower on rem (24.3 vs 15.3 ns) and parse (14.2 vs 12.8 ns).

**Why tier A:** Public criterion code covering all eight libraries, with CPU and rustc stated; first-party.

## Use it when

- Fixed fractional precision (2, 9, 19 or 38 digits) suits the domain, such as money with a known number of decimals
- Pipelines that parse, compute and round, where its workflow benchmark is 2.9x (AncDec) to 5.5x (AncDec32) faster than rust_decimal

## Skip it when

- You need rust_decimal's 28 significant digits with a floating scale; the fastest ancdec types hold far fewer digits
- Remainder or parsing dominate, where rust_decimal was faster than the 19+19-digit type

## How it is fast

Integer and fractional parts are stored as two fixed-width unsigned integers (u8 to u128) with a fixed fraction width, so there is no per-value scale to align before adding, and the narrow types (AncDec8, AncDec32) do their work in 8- or 32-bit arithmetic. Multiplication and division widen to u256/u512 internally.

## What it costs

- Fraction width is fixed per type, so values with more fractional digits are truncated (1/3 in AncDec8 is 0.33)
- Larger in memory than rust_decimal for the 38+38-digit type (40 bytes)

## Problems with the evidence

- First-party, and the headline comparisons use AncDec32 (9 integer + 9 fraction digits) against rust_decimal's 28 significant digits
- The README's "No category where rust_decimal leads ancdec32" is contradicted by its own parse and abs rows
- The table was added to the README in May 2026 and states Rust 1.87.0 nightly, a toolchain from early 2025
- 305 downloads; young crate

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> - **Fast**: Competitive with rust_decimal across all operations
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> **vs rust_decimal**: ancdec32 beats it across the board — mul 1.5×, div 2.3×, floor 4.9×, ceil 9.3×, workflow 5.5×. No category where rust_decimal leads ancdec32.
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> - **AncDec32** (u32): 9-digit integer + 9-digit fraction, 12 bytes — general purpose
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> - **AncDec** (u64): 19-digit integer + 19-digit fraction, 24 bytes — financial
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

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

> | **rem** | 16.0 ns | **13.9 ns** 🥇 | 24.3 ns | 36.9 ns | 15.3 ns | 63.0 ns | 17.1 ns | 171 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **abs** | 1.7 ns | 2.7 ns | 4.4 ns | 10.3 ns | 2.1 ns | 2.6 ns | **1.1 ns** 🥇 | 31.9 ns |
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/README.md)

> | **parse** | **9.4 ns** 🥇 | 14.3 ns | 14.2 ns | 19.7 ns | 12.8 ns | 21.6 ns | 407 ns | 202 ns |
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

> rust_decimal = { version = "1.33", features = ["maths"] }
>
> — [github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25…](https://github.com/ktg0413/ancdec/blob/ed15d45c5fab46f6550a9b7a12d6c5f3ec25e884/Cargo.toml)

</details>

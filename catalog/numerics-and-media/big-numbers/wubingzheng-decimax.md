# decimax (fixed-size floating-point decimals, formerly lean-decimal)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Fixed-size floating-point decimals packed into one integer; 2x-4x faster than rust_decimal on add and multiply in its author's benchmark, slower on some divisions.

| | |
|---|---|
| **Beats** | rust_decimal 1.40.0 Decimal (128-bit, 96-bit mantissa), against decimax's 128-bit signed Dec128 |
| **Claimed result** | AMD EPYC 9754, decimax Dec128 vs rust_decimal: addition with equal scales 3ns vs 12ns (4X); addition with rescaling, before the overflow jump, 8 ns vs 16 ns; multiplication before the jump 6 ns vs 12 ns (2X). The README summarises "2X ~ 6X faster" for +, - and *; division by a small, evenly dividing divisor is "much slower" (charts only) |
| **Workload** | criterion sweeps on 128-bit signed decimals: addition with equal scales and with scales 0 and 15, multiplication at a fixed scale, and division by small (10^8) and big divisors, each with the mantissa growing by a factor of 10 per step up to each type's maximum. |
| **Metric** | time |
| **Hardware** | AMD EPYC 9754 (numbers quoted in text); charts also for an Intel Xeon at 2500 MHz and an Apple M1 |
| **OS** | Ubuntu 22.04 (AMD); Ubuntu 16.04 (Intel); macOS 13.5 (M1) |
| **Toolchain** | cargo 1.93.0 (083ac5135 2025-12-15), criterion 0.7, default bench profile |
| **Measured** | 2026-05 |
| **Last commit** | 2026-05-16 |
| **Platforms** | Portable (128-, 64- and 32-bit signed and unsigned types) |
| **Install** | cargo add decimax |
| **Links** | [repository](https://github.com/WuBingzheng/decimax) · [documentation](https://docs.rs/decimax) · [benchmark](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/benches/README.md) |

## Verdict

decimax's own benchmark supports a 2x to 4x lead over rust_decimal on addition and multiplication (3 vs 12 ns, 8 vs 16 ns with rescaling, 6 vs 12 ns), and a much larger one after rust_decimal's overflow jump, but division is mixed: for evenly divisible small divisors decimax is much slower. The upper end of the README's "2X ~ 6X" is only in charts, and nobody else has measured it.

**Why tier A:** Public criterion code with cargo, criterion and crate versions and three machines stated (AMD EPYC 9754 on Ubuntu 22.04, Intel Xeon, Apple M1); first-party, and the exact timings are given only for a few points in the text, the rest as charts.

## Use it when

- Addition, subtraction and multiplication dominate, at up to about 36 significant digits
- You want 64-bit or 32-bit decimal types, which rust_decimal does not offer

## Skip it when

- Division by small exact divisors is hot: the benchmark shows decimax much slower there
- You depend on rust_decimal's ecosystem (database, serde and maths integrations)

## How it is fast

Each decimal is a single i128 (or i64, i32) holding sign, a 5-bit scale and the mantissa, so arithmetic is native 128-bit integer work; rust_decimal stores its 96-bit mantissa as three u32 words plus a flags word and processes them in turn. The extra mantissa bits (122 vs 96) also delay the overflow point where both types fall back to slow rescaling.

## What it costs

- Division is slower than rust_decimal in some cases
- Young crate with little adoption

## Problems with the evidence

- First-party, and the author's comparison blog is by the same person; no independent benchmark includes decimax
- Only three data points are given as text; the "6X" upper bound and the division results are read from SVG charts
- Measured on decimax 0.2.0; the crate is now 0.3.0, with 172 downloads
- The README's own explanation: "the performance gain isn't so much because this crate is fast, but because rust_decimal is slow"

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Much faster. This crate is 2X ~ 6X faster than `rust_decimal` at `+`, `-` and `*` operations. While the `/` is complex, with both faster and slower cases.
>
> — [github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a1126…](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/README.md)

> I suspect the performance gain isn’t so much because this crate is fast, but because `rust_decimal` is slow.
>
> — [github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a1126…](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/README.md)

> - `pure:decimax` is stable and even faster (4X faster at AMD, 3ns vs 12ns).
>
> — [github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a1126…](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/benches/README.md)

> Before the jump it's about 2X faster than `rust_decimal` (8 ns vs 16 ns at AMD CPU)
>
> — [github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a1126…](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/benches/README.md)

> Before the jump, it's stable and 2X faster (6 ns vs 12 ns as AMD CPU) than `rust_decimal`.
>
> — [github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a1126…](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/benches/README.md)

> Before the jump, `decimax` is stable but much slower than `rust_decimal`.
>
> — [github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a1126…](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/benches/README.md)

> But it's slower in `/`.
>
> — [github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a1126…](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/benches/README.md)

> The decimal in `rust_decimal` is 128-bit signed.
>
> — [github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a1126…](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/benches/README.md)

> - Rust: `cargo 1.93.0 (083ac5135 2025-12-15)`
>
> — [github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a1126…](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/benches/README.md)

> - `rust_decimal`: `1.40.0`
>
> — [github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a1126…](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/benches/README.md)

> - `decimax`: `0.2.0`
>
> — [github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a1126…](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/benches/README.md)

> - Ubuntu 22.04 @AMD EPYC 9754
>
> — [github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a1126…](https://github.com/WuBingzheng/decimax/blob/b46ebc26b3631a06d811e165b6a11269772520a8/benches/README.md)

</details>

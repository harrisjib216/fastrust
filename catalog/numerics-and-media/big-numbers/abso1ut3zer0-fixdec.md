# fixdec (fixed-point decimals, against rust_decimal)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Fixed-precision decimal types (8 or 12 places) for trading code, plausibly 6-12x faster than rust_decimal per operation but benchmarked on an unnamed machine.

| | |
|---|---|
| **Beats** | rust_decimal 1.39 (96-bit mantissa with a runtime scale), in matching Criterion benches |
| **Claimed result** | D64 vs rust_decimal: addition 0.62 ns vs 7.51 ns (12x); multiplication 1.24 ns vs 7.57 ns (6x); division 3.70 ns vs 21.29 ns (5.7x); square root 102.87 ns vs 750.89 ns (7.3x); powi 5.15 ns vs 42.67 ns (8.3x); bincode serialize 6.0 ns vs 62.9 ns (10.5x) |
| **Workload** | Single arithmetic operations and bincode serialization on small decimal values parsed from strings |
| **Metric** | time per operation (Criterion) |
| **Toolchain** | Bench profile with opt-level 3, LTO, codegen-units = 1 |
| **Last commit** | 2025-11-16 |
| **Platforms** | Any Rust target; no_std supported |
| **Install** | cargo add fixdec |
| **Links** | [repository](https://github.com/Abso1ut3Zer0/fixdec) · [documentation](https://docs.rs/fixdec) · [benchmark](https://github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f91375759c8af/README.md) |

## Verdict

The benches are like-for-like (same operands, same black_box pattern) and a fixed-scale i64 should beat rust_decimal's runtime-scaled 96-bit arithmetic, so 6-12x is plausible; but the README's machine line is an unfilled template ('[your system specs]'), so the numbers cannot be tied to any hardware, and D64 buys the speed by fixing 8 decimal places and a range of about ±92 billion, which rust_decimal does not impose.

**Why tier C:** First-party Criterion benches for both types are in the repository with an LTO bench profile, but no machine, OS or rustc version is given (the hardware line is a placeholder) and only point estimates are shown.

## Use it when

- Hot financial or crypto arithmetic with a precision known at compile time (8 or 12 places)
- no_std or WASM code that needs exact decimal arithmetic

## Skip it when

- Values beyond about ±92 billion at 8 places (D64) or needing more than 12 places
- Code that needs per-value scale, as databases and rust_decimal provide

## How it is fast

D64 is an i64 scaled by a compile-time 10^8 (D96 a wider integer at 10^12), so add and subtract are plain checked integer ops and multiply/divide are a widening multiply and a constant division, with no runtime scale alignment as in rust_decimal.

## What it costs

- Fixed scale and a narrower range than rust_decimal

## Problems with the evidence

- The README's hardware line is an unfilled placeholder
- Single-operation microbenchmarks only
- New single-commit project

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | Operation | D64 | rust_decimal | Speedup | |-----------|-----|--------------|---------| | Addition | 0.62 ns | 7.51 ns | **12x faster** |
>
> — [github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f913…](https://github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f91375759c8af/README.md)

> | Multiplication | 1.24 ns | 7.57 ns | **6x faster** | | Division | 3.70 ns | 21.29 ns | **5.7x faster** | | Square root | 102.87 ns | 750.89 ns | **7.3x faster** | | Power (powi) | 5.15 ns | 42.67 ns | **8.3x faster** | | Bincode serialize | 6.0 ns | 62.9 ns | **10.5x faster** |
>
> — [github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f913…](https://github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f91375759c8af/README.md)

> *Benchmarks run on [your system specs]. See `benches/` for details.*
>
> — [github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f913…](https://github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f91375759c8af/README.md)

> - **Precision**: 8 decimal places (0.00000001) - **Range**: ±92,233,720,368.54775807 (±92 billion)
>
> — [github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f913…](https://github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f91375759c8af/README.md)

> c.bench_function("rust_decimal_addition", |b| {         let x = Decimal::from_str("123.456789").unwrap();         let y = Decimal::from_str("987.654321").unwrap();         b.iter(|| black_box(black_box(x) + black_box(y)));
>
> — [github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f913…](https://github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f91375759c8af/benches/bench_rust_decimal.rs)

> rust_decimal = { version = "1.39.0", features = ["maths", "serde"] }
>
> — [github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f913…](https://github.com/Abso1ut3Zer0/fixdec/blob/0e6885e1efc9a2a8a0289ba97a5f91375759c8af/Cargo.toml)

</details>

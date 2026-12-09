# rusty-money (FastMoney)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Money library whose opt-in FastMoney (i64 minor units) is 2x to 4.3x faster than its rust_decimal-backed Money on single operations; the README's 'up to 5x' overstates its own table.

| | |
|---|---|
| **Beats** | rusty-money's own Money type, which stores amounts as rust_decimal::Decimal |
| **Claimed result** | Money vs FastMoney: add 6.1 ns vs 3.0 ns (2.0x), sub 7.4 ns vs 3.0 ns (2.5x), mul 1.7 ns vs 0.7 ns (2.4x), div 3.4 ns vs 0.8 ns (4.3x); README headline: Up to 5x faster for arithmetic |
| **Workload** | Single checked add, sub, multiply by 100 and divide by 4 on USD amounts |
| **Metric** | Nanoseconds per operation (criterion) |
| **Last commit** | 2026-09-25 |
| **Platforms** | Any Rust target |
| **Install** | cargo add rusty-money --features fast |
| **Links** | [repository](https://github.com/varunsrin/rusty_money) · [documentation](https://docs.rs/rusty-money) · [benchmark](https://github.com/varunsrin/rusty_money/blob/55c8dfe69f6ee9ec8ef0d77921db5c0d89f265d5/README.md) |

## Verdict

The README table has the i64-based FastMoney at 3.0 ns against Money's 6.1 ns for add (2.0x), 3.0 ns against 7.4 ns for sub (2.5x), 0.7 ns against 1.7 ns for mul (2.4x) and 0.8 ns against 3.4 ns for div (4.3x). The criterion benchmark is sound (inputs pass through black_box), but the headline 'Up to 5x faster' is higher than any row in the table, no machine is named, and FastMoney gets its speed by truncating to minor units and erroring on i64 overflow, so it does not compute the same thing as the Decimal type.

**Why tier C:** First-party criterion benchmark with code in the repository; hardware and compiler are not stated.

## Use it when

- Hot loops summing or scaling amounts that are always whole minor units
- Memory matters: FastMoney is 16 bytes per value against Money's 24

## Skip it when

- You need sub-minor-unit precision or exchange-rate math, which needs Money
- A few nanoseconds per operation is not your bottleneck

## How it is fast

FastMoney stores the amount as an i64 count of minor units (cents) plus a currency, so arithmetic is a checked integer add, multiply or divide; Money goes through 96-bit rust_decimal arithmetic.

## What it costs

- Truncates to minor units and returns Overflow beyond i64
- Narrower feature set than Money

## Problems with the evidence

- 'Up to 5x' does not match the table's maximum of 4.3x
- No hardware or compiler given
- Single-operation microbenchmarks; mul and div take a plain i64 scalar

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> **`FastMoney`** — Uses 64-bit integers and truncates to minor units. Up to 5x faster for arithmetic.
>
> — [github.com/varunsrin/rusty_money/blob/55c8dfe69f6ee9ec8ef0d77921db5…](https://github.com/varunsrin/rusty_money/blob/55c8dfe69f6ee9ec8ef0d77921db5c0d89f265d5/README.md)

> `FastMoney` offers faster checked integer arithmetic and uses 16 bytes per value versus `Money`'s 24 bytes.
>
> — [github.com/varunsrin/rusty_money/blob/55c8dfe69f6ee9ec8ef0d77921db5…](https://github.com/varunsrin/rusty_money/blob/55c8dfe69f6ee9ec8ef0d77921db5c0d89f265d5/README.md)

> | Add amounts | `amount.add(other)` | 6.1 ns | 3.0 ns | 2.0x | | Subtract amounts | `amount.sub(other)` | 7.4 ns | 3.0 ns | 2.5x | | Multiply amounts | `amount.mul(100i64)` | 1.7 ns | 0.7 ns | 2.4x | | Divide amounts | `amount.div(4i64)` | 3.4 ns | 0.8 ns | 4.3x |
>
> — [github.com/varunsrin/rusty_money/blob/55c8dfe69f6ee9ec8ef0d77921db5…](https://github.com/varunsrin/rusty_money/blob/55c8dfe69f6ee9ec8ef0d77921db5c0d89f265d5/README.md)

> c.bench_function("fastmoney_add", |bencher| {             bencher.iter(|| black_box(a).add(black_box(b)))         });
>
> — [github.com/varunsrin/rusty_money/blob/55c8dfe69f6ee9ec8ef0d77921db5…](https://github.com/varunsrin/rusty_money/blob/55c8dfe69f6ee9ec8ef0d77921db5c0d89f265d5/benches/benchmark.rs)

> rust_decimal = { default-features = false, version = "1.39.0" }
>
> — [github.com/varunsrin/rusty_money/blob/55c8dfe69f6ee9ec8ef0d77921db5…](https://github.com/varunsrin/rusty_money/blob/55c8dfe69f6ee9ec8ef0d77921db5c0d89f265d5/Cargo.toml)

</details>

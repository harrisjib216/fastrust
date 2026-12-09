# fast-powi

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Elementary math functions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (no_std)` · `MIT` · 🟢 active

> Integer powers through hard-coded shortest multiplication chains for i8/u8 exponents, about 10x faster than f64::powi with runtime exponents in the author's run.

| | |
|---|---|
| **Beats** | std f64::powi with a runtime exponent, and num-traits Pow for u64, BigInt, Ratio<BigInt> and Complex<Ratio<BigInt>> |
| **Claimed result** | 'about 10X faster than the standard library powi for floats': f64 772.03 ns vs 8.2823 µs; 'about 20% faster than most ints, bigints, and ratios' (u64 107.19 ns vs 213.48 ns; BigInt 71.336 µs vs 89.779 µs); 'about 50% faster for complex ratio types' (23.522 ms vs 32.965 ms) |
| **Workload** | Criterion loops summing base^exp for three f64 bases over exponents -64..64 (powi8 vs f64::powi with black_boxed arguments), and the same idea for u64 (exponents 2..32), BigInt, Ratio<BigInt> and Complex<Ratio<BigInt>> against num-traits Pow. |
| **Metric** | time |
| **Hardware** | The author's laptop (model not stated) |
| **Measured** | 2026-04 |
| **Last commit** | 2026-03-31 |
| **Platforms** | Any (no_std) |
| **Install** | cargo add fast-powi (features big-int, complex, ratio or num for the num types) |
| **Links** | [repository](https://github.com/mikem8891/fast-powi) · [documentation](https://docs.rs/fast-powi) · [benchmark](https://users.rust-lang.org/t/high-performance-fast-powi-crate/139575) |

## Verdict

The author's Criterion run shows f64 powi8 at 772 ns against 8.28 us for std powi over exponents -64..64, about 10.7x, and 1.2x to 2x over num's Pow for integer, big-integer and rational types. The gain is limited to exponents that fit in i8/u8, results are not bit-identical to std and the author reports them slightly less accurate, and the numbers come from one unspecified laptop.

**Why tier C:** First-party; the Criterion benchmark is public, but no CPU, OS or rustc version is given beyond 'my laptop'.

## Use it when

- Hot loops raising floats or num types to small runtime integer exponents (exponents that fit in i8 or u8)
- Big-integer, rational or complex-rational powers where saving multiplications matters

## Skip it when

- The exponent is a compile-time constant: LLVM already expands powi into multiplications
- Results must match std's powi bit for bit or be as accurate as possible
- Exponents outside the i8/u8 range

## How it is fast

For every u8 exponent the crate stores the shortest addition (multiplication) chain, so x^n is computed with the minimum number of multiplications from a table lookup and a fixed sequence, instead of std powi's runtime square-and-multiply loop in a compiler-rt helper call. Square and Cube traits let types such as complex numbers use cheaper special cases.

## What it costs

- Exponents limited to i8/u8
- Floating-point results can differ from f64::powi in the last bits

## Problems with the evidence

- Asked about precision, the author says it is 'comparable, but not quite as accurate': 0.1^20 gives 1.0000000000000024e-20 vs std's 1.0000000000000011e-20
- One unspecified laptop, no rustc version
- Integer and big-number comparisons are against num-traits Pow, not a hand-tuned baseline

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> It is about 10X faster than the standard library powi for floats on my computer. It is about 20% faster than most ints, bigints, and ratios. It is about 50% faster for complex ratio types.
>
> — [users.rust-lang.org/t/high-performance-fast-powi-crate/139575](https://users.rust-lang.org/t/high-performance-fast-powi-crate/139575)

> f64_fast                time:   [765.08 ns 772.03 ns 778.96 ns]
>
> — [users.rust-lang.org/t/high-performance-fast-powi-crate/139575](https://users.rust-lang.org/t/high-performance-fast-powi-crate/139575)

> f64_std                 time:   [8.1878 µs 8.2823 µs 8.3878 µs]
>
> — [users.rust-lang.org/t/high-performance-fast-powi-crate/139575](https://users.rust-lang.org/t/high-performance-fast-powi-crate/139575)

> bigint_fast             time:   [70.852 µs 71.336 µs 71.814 µs]
>
> — [users.rust-lang.org/t/high-performance-fast-powi-crate/139575](https://users.rust-lang.org/t/high-performance-fast-powi-crate/139575)

> bigint_num              time:   [89.324 µs 89.779 µs 90.293 µs]
>
> — [users.rust-lang.org/t/high-performance-fast-powi-crate/139575](https://users.rust-lang.org/t/high-performance-fast-powi-crate/139575)

> u64_fast                time:   [105.52 ns 107.19 ns 108.99 ns]
>
> — [users.rust-lang.org/t/high-performance-fast-powi-crate/139575](https://users.rust-lang.org/t/high-performance-fast-powi-crate/139575)

> u64_num                 time:   [210.32 ns 213.48 ns 218.01 ns]
>
> — [users.rust-lang.org/t/high-performance-fast-powi-crate/139575](https://users.rust-lang.org/t/high-performance-fast-powi-crate/139575)

> big_complex_ratio_fast  time:   [23.048 ms 23.522 ms 24.193 ms]
>
> — [users.rust-lang.org/t/high-performance-fast-powi-crate/139575](https://users.rust-lang.org/t/high-performance-fast-powi-crate/139575)

> big_complex_ratio_num   time:   [32.578 ms 32.965 ms 33.449 ms]
>
> — [users.rust-lang.org/t/high-performance-fast-powi-crate/139575](https://users.rust-lang.org/t/high-performance-fast-powi-crate/139575)

> Good question. It is comparable, but not quite as accurate.
>
> — [users.rust-lang.org/t/high-performance-fast-powi-crate/139575](https://users.rust-lang.org/t/high-performance-fast-powi-crate/139575)

> fast: 0.1^20 = 1.0000000000000024e-20
>
> — [users.rust-lang.org/t/high-performance-fast-powi-crate/139575](https://users.rust-lang.org/t/high-performance-fast-powi-crate/139575)

> let exps = -64..64;
>
> — [github.com/mikem8891/bench-fast-powi/blob/7ffc42fe490f9392660f7b26a…](https://github.com/mikem8891/bench-fast-powi/blob/7ffc42fe490f9392660f7b26a49aa0f71fba6cfd/benches/my_benchmark.rs)

> sum += black_box(base).powi(black_box(exp as i32));
>
> — [github.com/mikem8891/bench-fast-powi/blob/7ffc42fe490f9392660f7b26a…](https://github.com/mikem8891/bench-fast-powi/blob/7ffc42fe490f9392660f7b26a49aa0f71fba6cfd/benches/my_benchmark.rs)

> Exponentiation is optimized using a table of shortest multiplication chains.
>
> — [github.com/mikem8891/fast-powi/blob/81903d82eabe87ed0ca2dcd24c5b479…](https://github.com/mikem8891/fast-powi/blob/81903d82eabe87ed0ca2dcd24c5b479c8e751263/README.md)

</details>

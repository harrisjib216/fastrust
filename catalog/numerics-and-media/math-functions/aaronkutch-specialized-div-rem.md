# specialized-div-rem (u128/i128 division algorithms)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Elementary math functions](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> u128/i128 division algorithms that ran up to 11x faster than Rust's built-in division in 2020; compiler-builtins adopted them, so / is now the same code.

| | |
|---|---|
| **Beats** | Rust's built-in u128/i128 / and % (compiler-builtins' __udivti3 family) as of Rust 1.46 nightly, July 2020 |
| **Claimed result** | Intel i3-3240, Rust 1.46.0-nightly (2020-07-07): u128 128-bit by 8-bit 371 ns (std) vs 34 ns (trifecta); 96-bit by 32-bit 212 ns vs 27 ns (asymmetric); 128-bit by 64-bit 218 ns vs 37 ns (asymmetric); 120-bit by 120-bit 24 ns vs 14 ns (trifecta); i128 96-bit by 32-bit 203 ns vs 29 ns; about 1.7x to 11x (ratios derived from page data) |
| **Workload** | cargo bench over random u128/i128 dividends and divisors masked to fixed bit widths (for example 128-bit by 8-bit, 96-bit by 32-bit), computing quotient and remainder together |
| **Metric** | latency (ns per division) |
| **Hardware** | Intel i3-3240 |
| **Toolchain** | Rust 1.46.0-nightly (8ac1525e0 2020-07-07), default features |
| **Measured** | 2020-07 |
| **Last commit** | 2021-12-23 |
| **Platforms** | no_std; any target (separate algorithms for CPUs with and without hardware dividers, and for x86_64's 128-by-64-bit divide) |
| **Install** | cargo add specialized-div-rem (rarely needed: the same algorithms are in compiler-builtins behind / and % on u128/i128) |
| **Links** | [repository](https://github.com/AaronKutch/specialized-div-rem) · [documentation](https://docs.rs/specialized-div-rem) · [benchmark](https://github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee38471fa0abbcaa01667c680/README.md) |

## Verdict

On the author's i3-3240 in July 2020 the crate's trifecta and asymmetric algorithms beat the built-in u128 division by about 1.7x to 11x, from 24 vs 14 ns on full-width operands to 371 vs 34 ns for a 128-bit by 8-bit divide. That gap was closed by adopting the crate: compiler-builtins merged it in September 2020 ('greatly improve division performance for u128'), and its specialized_div_rem module, taken from version 1.0.0 of this crate, is what __udivti3 runs today. Using the crate directly now buys nothing over / and % except control over inlining.

**Why tier A:** Public cargo bench suite in the repository, with the CPU (Intel i3-3240) and the exact nightly toolchain stated.

## Use it when

- You want to inline a specialized division (such as the quotient-only u128_div_asymmetric) rather than call the __udivti3 intrinsic

## Skip it when

- Ordinary u128/i128 division: since compiler-builtins adopted these algorithms in late 2020, / and % already use them
- 64-bit and narrower division, where the hardware instruction is always faster

## How it is fast

Instead of the generic shift-and-subtract routine compiler-builtins used for 128-bit division before 2020, the trifecta and asymmetric algorithms normalize operands with leading-zero counts and build the quotient from a few hardware 64-bit divisions (on x86_64, the 128-by-64-bit div instruction). Quotient and remainder are computed together so an inlined caller can drop the half it doesn't use.

## What it costs

- Each algorithm suits a different kind of target (with or without a hardware divider, with or without an asymmetric divide); the wrong one is slower than the built-in

## Problems with the evidence

- The README's _std baseline is compiler-builtins before September 2020; it no longer describes what / compiles to
- One CPU, a 2012 Ivy Bridge i3; no newer runs published
- The author says the crate is not intended for direct use

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> This crate is not intended for direct use, but for use in parts of compilers (such as `compiler-builtins`), so that all division code can benefit.
>
> — [github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee384…](https://github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee38471fa0abbcaa01667c680/README.md)

> On an Intel i3-3240, the benchmarks look like this. This benchmark was run on Rust 1.46.0-nightly (8ac1525e0 2020-07-07) with default features:
>
> — [github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee384…](https://github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee38471fa0abbcaa01667c680/README.md)

> test i128_div_rem_96_32_asymmetric   ... bench:          29 ns/iter (+/- 0)
>
> — [github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee384…](https://github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee38471fa0abbcaa01667c680/README.md)

> test i128_div_rem_96_32_std          ... bench:         203 ns/iter (+/- 3)
>
> — [github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee384…](https://github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee38471fa0abbcaa01667c680/README.md)

> test u128_div_rem_120_120_std        ... bench:          24 ns/iter (+/- 2) test u128_div_rem_120_120_trifecta   ... bench:          14 ns/iter (+/- 0)
>
> — [github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee384…](https://github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee38471fa0abbcaa01667c680/README.md)

> test u128_div_rem_128_64_asymmetric  ... bench:          37 ns/iter (+/- 1)
>
> — [github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee384…](https://github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee38471fa0abbcaa01667c680/README.md)

> test u128_div_rem_128_64_std         ... bench:         218 ns/iter (+/- 62)
>
> — [github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee384…](https://github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee38471fa0abbcaa01667c680/README.md)

> test u128_div_rem_128_8_std          ... bench:         371 ns/iter (+/- 2) test u128_div_rem_128_8_trifecta     ... bench:          34 ns/iter (+/- 0)
>
> — [github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee384…](https://github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee38471fa0abbcaa01667c680/README.md)

> test u128_div_rem_96_32_asymmetric   ... bench:          27 ns/iter (+/- 0)
>
> — [github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee384…](https://github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee38471fa0abbcaa01667c680/README.md)

> test u128_div_rem_96_32_std          ... bench:         212 ns/iter (+/- 2)
>
> — [github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee384…](https://github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee38471fa0abbcaa01667c680/README.md)

> (the rest of the benchmarks are not included here, because the 64 bit hardware divisions are always faster than the algorithms)
>
> — [github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee384…](https://github.com/AaronKutch/specialized-div-rem/blob/27f89d54740fc1dee38471fa0abbcaa01667c680/README.md)

> [compiler-builtins: greatly improve division performance for u128 and other cases](https://github.com/rust-lang/compiler-builtins/pull/332)
>
> — [github.com/rust-lang/this-week-in-rust/blob/5f43d653794949a41bfee4a…](https://github.com/rust-lang/this-week-in-rust/blob/5f43d653794949a41bfee4aa247fcd6f9068547b/content/2020-09-09-this-week-in-rust.md)

> This `specialized_div_rem` module is originally from version 1.0.0 of the
>
> — [github.com/rust-lang/compiler-builtins/blob/97475b597fe4dfc79f30166…](https://github.com/rust-lang/compiler-builtins/blob/97475b597fe4dfc79f30166cc7bcef1654a6c25a/compiler-builtins/src/int/specialized_div_rem/mod.rs)

> `__udivti3` uses `u128_div_rem`
>
> — [github.com/rust-lang/compiler-builtins/blob/97475b597fe4dfc79f30166…](https://github.com/rust-lang/compiler-builtins/blob/97475b597fe4dfc79f30166cc7bcef1654a6c25a/compiler-builtins/src/int/specialized_div_rem/mod.rs)

</details>

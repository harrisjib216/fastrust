# std integer to_string without the Formatter (Rust 1.89)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Ships with Rust · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Since Rust 1.89, integer .to_string() formats into a stack buffer and allocates the String once, skipping the Formatter: about 2x faster for 16- to 128-bit types.

| | |
|---|---|
| **Beats** | i16 to u128 .to_string() before Rust 1.89, which went through the generic ToString path: a Formatter writing into an empty String via the integer's Display impl (u8 and i8 had their own hand-written to_string) |
| **Claimed result** | to_string of the value 20: i16 17.62 ns vs 32.06 ns (-45%), i32 15.10 vs 31.61 (-52%), i64 15.02 vs 31.71 (-52%), u16 16.14 vs 31.20 (-48%), u32 16.18 vs 33.27 (-51%), u64 16.62 vs 31.44 (-47%); i128 17.52 vs 29.25 (-40.1%), u128 16.1 vs 34.06 (-52.7%); slower for i8 14.93 vs 13.21 (+13%) and u8 13.00 vs 10.57 (+22%). |
| **Workload** | A libtest #[bench] per integer type calling to_string() on black_box(20), on the nightly of 2025-03-09 vs the PR (and the 2025-06 nightly vs the 128-bit follow-up). |
| **Metric** | time per call |
| **Hardware** | not stated |
| **Toolchain** | 1.87.0-nightly (3ea711f17 2025-03-09) vs the PR build; flags not stated |
| **Measured** | 2025-03 |
| **Platforms** | All targets (not with the optimize_for_size std feature) |
| **Install** | built into std since 1.89 |
| **Links** | [documentation](https://doc.rust-lang.org/std/string/trait.ToString.html) · [benchmark](https://github.com/rust-lang/rust/pull/136264) |

## Verdict

The PR's benchmark of to_string on a black-boxed value of 20 roughly halved the time for 16-, 32- and 64-bit integers (about 31-33 ns down to 15-17 ns) and a follow-up did the same for 128-bit (29.25 to 17.52 ns signed, 34.06 to 16.1 ns unsigned). The 8-bit types got slower, 10.57 to 13.00 ns for u8 and 13.21 to 14.93 ns for i8, because they lost a hand-written special case. Only .to_string() changed; format!, write! and {} formatting still go through the Formatter.

**Why tier C:** The change's author measuring with a published libtest benchmark (the 128-bit PR includes its code); no CPU, OS or flags are stated and each value is one run.

## Use it when

- Code that turns integers into owned Strings with .to_string(); it is automatic
- Prefer .to_string() over format!("{}", n) for a lone integer, since only to_string has the fast path

## Skip it when

- Writing many numbers into one buffer: write!/format! still use the Formatter, and the itoa crate or a reused buffer avoids a String allocation per number (see the itoa record)

## How it is fast

ToString for integers is specialized: the digits are written into a stack buffer sized for the type's maximum length, then a String is allocated with that capacity and filled in one copy. That skips building a Formatter, the dynamic dispatch through fmt::Write, and growing an empty String from zero capacity.

## What it costs

- More specialized code in alloc; std built with optimize_for_size keeps the older, smaller paths

## Problems with the evidence

- Only one input value (20, two digits) was measured, so how the gain changes with digit count is unknown
- u8 and i8 to_string got 13-22% slower in the same table
- No machine or flags stated; one run per type

## Evidence

<details>
<summary>38 quotes from the sources, checked 2026-12-08</summary>

> Optimize ToString implementation for integers
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 1.87.0-nightly (3ea711f17 2025-03-09)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 32.06 ns/iter (+/- 0.12)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 17.62 ns/iter (+/- 0.03)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 31.61 ns/iter (+/- 0.04)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 15.10 ns/iter (+/- 0.06)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 31.71 ns/iter (+/- 0.07)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 15.02 ns/iter (+/- 0.20)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 13.21 ns/iter (+/- 0.14)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 14.93 ns/iter (+/- 0.16)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 31.20 ns/iter (+/- 0.06)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 16.14 ns/iter (+/- 0.11)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 33.27 ns/iter (+/- 0.05)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 16.18 ns/iter (+/- 0.10)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 31.44 ns/iter (+/- 0.06)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 16.62 ns/iter (+/- 0.21)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 10.57 ns/iter (+/- 0.30)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 13.00 ns/iter (+/- 0.43)
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> -45%
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> -52%
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> -48%
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> -51%
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> -47%
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> +13%
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> +22%
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> 29.25 ns/iter (+/- 0.66)
>
> — [github.com/rust-lang/rust/pull/142294](https://github.com/rust-lang/rust/pull/142294)

> 17.52 ns/iter (+/- 0.7)
>
> — [github.com/rust-lang/rust/pull/142294](https://github.com/rust-lang/rust/pull/142294)

> -40.1%
>
> — [github.com/rust-lang/rust/pull/142294](https://github.com/rust-lang/rust/pull/142294)

> 34.06 ns/iter (+/- 0.21)
>
> — [github.com/rust-lang/rust/pull/142294](https://github.com/rust-lang/rust/pull/142294)

> 16.1 ns/iter (+/- 0.6)
>
> — [github.com/rust-lang/rust/pull/142294](https://github.com/rust-lang/rust/pull/142294)

> -52.7%
>
> — [github.com/rust-lang/rust/pull/142294](https://github.com/rust-lang/rust/pull/142294)

> c.iter(|| convert_to_string(black_box({ let nb: $ty = 20; nb })));
>
> — [github.com/rust-lang/rust/pull/142294](https://github.com/rust-lang/rust/pull/142294)

> out = String::with_capacity(SIZE);
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/alloc/src/string.rs)

> let mut formatter =             core::fmt::Formatter::new(&mut buf, core::fmt::FormattingOptions::new());
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/alloc/src/string.rs)

> bench_i64
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> bench_u64
>
> — [github.com/rust-lang/rust/pull/136264](https://github.com/rust-lang/rust/pull/136264)

> bench_i128
>
> — [github.com/rust-lang/rust/pull/142294](https://github.com/rust-lang/rust/pull/142294)

> bench_u128
>
> — [github.com/rust-lang/rust/pull/142294](https://github.com/rust-lang/rust/pull/142294)

</details>

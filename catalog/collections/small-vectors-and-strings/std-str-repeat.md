# std str::repeat and slice::repeat by doubling memcpy (Rust 1.26)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Ships with Rust · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Since Rust 1.26, str::repeat copies the string once and then doubles the filled buffer with memcpy: 8x faster for 100 repeats of a 5-byte string.

| | |
|---|---|
| **Beats** | str::repeat before Rust 1.26, which reserved the full length and then pushed the string n times with String::extend |
| **Claimed result** | "abcde".repeat(n): a hundred repeats 52.895 ns vs 428.31 ns (-87.7%); ten repeats 36.203 ns vs 54.945 ns (-34.1%); one repeat 27.421 ns vs 27.205 ns (+0.794%). Release notes: 8x faster in large cases. |
| **Workload** | "abcde".repeat(n) for n = 1, 2, 3, 4, 5, 7, 10 and 100, timed per call (including the allocation). |
| **Metric** | time per call |
| **Hardware** | not stated |
| **Toolchain** | Rust nightly with and without PR #48657 (March 2018) |
| **Measured** | 2018-03 |
| **Platforms** | All targets |
| **Install** | built into std since 1.26 |
| **Links** | [documentation](https://doc.rust-lang.org/std/primitive.str.html#method.repeat) · [benchmark](https://github.com/rust-lang/rust/pull/48657) |

## Verdict

The PR's benchmark of "abcde".repeat(n) went from 428.31 ns to 52.895 ns at n = 100 (8.1x, derived from page data) and 54.945 to 36.203 ns at n = 10, with no change for n of 1 to 3. The release notes' '8x faster in large cases' matches the largest case measured. The doubling copy is still how std implements slice::repeat and str::repeat.

**Why tier C:** The change's author measuring one input string at eight repeat counts; no machine, toolchain or benchmark code is given.

## Use it when

- Already the default for str::repeat and <[T]>::repeat with Copy elements; no code change needed
- Building long padding, separators or test data from a short pattern

## Skip it when

- A handful of repeats (n under about 5), where the PR measured no difference

## How it is fast

After writing the input once, the buffer is copied onto itself repeatedly, doubling the filled length each time, so n copies need about log2(n) memcpy calls of growing size, plus one final copy for the remainder. The old code pushed the short string n times, paying per-push overhead for every repetition.

## What it costs

- None for callers

## Problems with the evidence

- A single 5-byte input and one run per repeat count, on an unstated machine, in 2018
- Times include the allocation, which dominates for small n

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Improves the performance of str::repeat by bulk copying. Here is the benchmarks of "abcde".repeat(n):
>
> — [github.com/rust-lang/rust/pull/48657](https://github.com/rust-lang/rust/pull/48657)

> 428.31
>
> — [github.com/rust-lang/rust/pull/48657](https://github.com/rust-lang/rust/pull/48657)

> 52.895
>
> — [github.com/rust-lang/rust/pull/48657](https://github.com/rust-lang/rust/pull/48657)

> -87.7
>
> — [github.com/rust-lang/rust/pull/48657](https://github.com/rust-lang/rust/pull/48657)

> 54.945
>
> — [github.com/rust-lang/rust/pull/48657](https://github.com/rust-lang/rust/pull/48657)

> 36.203
>
> — [github.com/rust-lang/rust/pull/48657](https://github.com/rust-lang/rust/pull/48657)

> -34.1
>
> — [github.com/rust-lang/rust/pull/48657](https://github.com/rust-lang/rust/pull/48657)

> 27.205
>
> — [github.com/rust-lang/rust/pull/48657](https://github.com/rust-lang/rust/pull/48657)

> 27.421
>
> — [github.com/rust-lang/rust/pull/48657](https://github.com/rust-lang/rust/pull/48657)

> +0.794
>
> — [github.com/rust-lang/rust/pull/48657](https://github.com/rust-lang/rust/pull/48657)

> [Optimized `str::repeat` being 8x faster in large cases.][48657]
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> let mut s = String::with_capacity(self.len() * n);         s.extend((0..n).map(|_| self));
>
> — [github.com/rust-lang/rust/blob/84203cac67e65ca8640b8392348411098c85…](https://github.com/rust-lang/rust/blob/84203cac67e65ca8640b8392348411098c856985/src/liballoc/str.rs)

> // `2^expn` repetition is done by doubling `buf` `expn`-times.
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/alloc/src/slice.rs)

</details>

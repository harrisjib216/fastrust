# cow-utils (allocation-avoiding str::replace and case conversion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · ⚪ finished

> Cow-returning versions of str::replace and the case conversions; in its 2020 benchmark a replace that matched nothing took 54 ns instead of 99 ns.

| | |
|---|---|
| **Beats** | std's str::replace, which always allocates and returns a new String |
| **Claimed result** | "a".repeat(40), str::replace vs cow_replace: ("a", "") 408.59 vs 290.27 ns (-29%); ("b", "c") 98.78 vs 54.00 ns (-45%); ("a", "b") 985.99 vs 1,000.70 ns (+1%) |
| **Workload** | Replacing in a 40-character string of 'a': deleting every character, a pattern that never matches, and replacing every character |
| **Metric** | time per call (ns) |
| **Measured** | 2020-02-16 |
| **Last commit** | 2023-09-26 |
| **Platforms** | Any Rust target |
| **Install** | cargo add cow-utils |
| **Links** | [repository](https://github.com/rreverser/cow-utils-rs) · [documentation](https://docs.rs/cow-utils) · [benchmark](https://github.com/rreverser/cow-utils-rs/blob/7a6709e4e53b50566ac3d8f6252e340b58ad6a76/README.md) |

## Verdict

On a 40-character string, cow_replace took 54.00 ns against 98.78 ns for str::replace when nothing matched, and 290.27 against 408.59 ns when every character was deleted; when every character was replaced it was 1% slower (1,000.70 vs 985.99 ns). That matches the claim, which is only about skipping the copy when nothing changes, but it is one 2020 measurement on an unstated machine.

**Why tier C:** First-party; the Criterion benchmark is in the repository, but the README gives no hardware or rustc version and the table dates from February 2020.

## Use it when

- Most of your replace or to_lowercase calls change nothing, for example normalizing input that is usually already clean
- You process many short strings in a hot loop where an allocation per call shows up

## Skip it when

- Most calls do change the string: then it is about the same speed as std (1% slower in the benchmark)
- You need an owned String anyway, so the Cow is converted straight back

## How it is fast

cow_replace searches first and returns Cow::Borrowed with the original slice when the pattern does not occur, so no String is allocated or copied; the case-conversion variants likewise return the input when it is already in the target case.

## What it costs

- Callers handle a Cow<str> instead of a String

## Problems with the evidence

- A single 40-byte input on unstated hardware with a 2020 compiler
- Only replace was benchmarked in the README; the to_lowercase benchmark added in 2023 has no published results

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> | ("a", "")  | 408.59        | 290.27            | -29            | | ("b", "c") | 98.78         | 54.00             | -45            | | ("a", "b") | 985.99        | 1,000.70          | +1             |
>
> — [github.com/rreverser/cow-utils-rs/blob/7a6709e4e53b50566ac3d8f6252e…](https://github.com/rreverser/cow-utils-rs/blob/7a6709e4e53b50566ac3d8f6252e340b58ad6a76/README.md)

> The actual results will vary depending on the inputs, but here is a taster based on `"a".repeat(40)` as an input and various modes (nothing matched, everything matched and replaced, everything matched from the start and deleted):
>
> — [github.com/rreverser/cow-utils-rs/blob/7a6709e4e53b50566ac3d8f6252e…](https://github.com/rreverser/cow-utils-rs/blob/7a6709e4e53b50566ac3d8f6252e340b58ad6a76/README.md)

> This crate provides a helper trait `CowUtils` with drop-in variants of such methods, which behave in the same way, but avoid extra copies and allocations when no modification is necessary.
>
> — [github.com/rreverser/cow-utils-rs/blob/7a6709e4e53b50566ac3d8f6252e…](https://github.com/rreverser/cow-utils-rs/blob/7a6709e4e53b50566ac3d8f6252e340b58ad6a76/README.md)

> for params in &[("a", ""), ("b", "c"), ("a", "b")] {
>
> — [github.com/rreverser/cow-utils-rs/blob/7a6709e4e53b50566ac3d8f6252e…](https://github.com/rreverser/cow-utils-rs/blob/7a6709e4e53b50566ac3d8f6252e340b58ad6a76/benches/benchmark.rs)

</details>

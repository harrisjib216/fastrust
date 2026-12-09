# fast-cat (concat_str! macro)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> A macro that concatenates strings with one pre-sized allocation: 5x faster than format! in its bench, but only 1.5x faster than std's [&str]::concat().

| | |
|---|---|
| **Beats** | std's format!, String + &str, and [&str]::concat() |
| **Claimed result** | Concatenating 6 string parts (&str and String): concat_str! 47.8 ns; manual_with_capacity 54.2 ns ('Same'); [T]::concat() 69.6 ns (~1.5x slower); addition (+) 222.7 ns (~4.7x slower); format! 256.1 ns (~5.4x slower). |
| **Workload** | Joining six short &str/String parts (about 90 bytes total) into a new String |
| **Metric** | latency (ns per concatenation) |
| **Measured** | 2025-06 |
| **Last commit** | 2025-06-28 |
| **Platforms** | Any |
| **Install** | cargo add fast-cat |
| **Links** | [repository](https://github.com/vloldik/fast-cat) · [documentation](https://docs.rs/fast-cat) · [benchmark](https://github.com/vloldik/fast-cat/blob/9572ffdc28ff73311a0cc2b06452193051af33c4/Readme.md) |

## Verdict

In its one criterion case (six short strings) concat_str! takes 47.8 ns against 256.1 ns for format! and 222.7 ns for +. But std's [&str]::concat(), which also allocates once, takes 69.6 ns, and a hand-written String::with_capacity takes 54.2 ns, which the README itself rates the same. The 5x is over format!, not over std's single-allocation path, and no hardware or toolchain is given.

**Why tier C:** First-party criterion bench in the repository; one input, no hardware, OS or rustc version.

## Use it when

- Hot paths that build strings from several &str/String parts with format! or +

## Skip it when

- You can write [a, b, c].concat() or String::with_capacity yourself: std gets most of the gain without a dependency
- Parts that are not strings (numbers, Display types), which it does not format

## How it is fast

The macro sums the lengths of all parts, allocates a String with exactly that capacity once and pushes each part, avoiding format!'s formatting machinery and the reallocations of repeated +.

## What it costs

- Only string-like arguments

## Problems with the evidence

- One six-part, roughly 90-byte case; no hardware or toolchain
- The '+' bench starts from to_string() and reallocates as it grows; the README's own with_capacity row matches the macro

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> The test scenario involved concatenating 6 string parts of mixed types (`&str` and `String`).
>
> — [github.com/vloldik/fast-cat/blob/9572ffdc28ff73311a0cc2b06452193051…](https://github.com/vloldik/fast-cat/blob/9572ffdc28ff73311a0cc2b06452193051af33c4/Readme.md)

> | ✅ **`concat_str!` (Ours)** | **47.8 ns** | **1.0x** | | `manual_with_capacity` | 54.2 ns | Same | | `[T]::concat()` | 69.6 ns | ~1.5x slower | | `addition (+)` | 222.7 ns | ~4.7x slower | | `format!` | 256.1 ns | ~5.4x slower |
>
> — [github.com/vloldik/fast-cat/blob/9572ffdc28ff73311a0cc2b06452193051…](https://github.com/vloldik/fast-cat/blob/9572ffdc28ff73311a0cc2b06452193051af33c4/Readme.md)

> *Results were obtained on a specific machine and may vary. The relative performance is the key takeaway.*
>
> — [github.com/vloldik/fast-cat/blob/9572ffdc28ff73311a0cc2b06452193051…](https://github.com/vloldik/fast-cat/blob/9572ffdc28ff73311a0cc2b06452193051af33c4/Readme.md)

> black_box([s1, &s2, s3, s4, &s5, s6].concat());
>
> — [github.com/vloldik/fast-cat/blob/9572ffdc28ff73311a0cc2b06452193051…](https://github.com/vloldik/fast-cat/blob/9572ffdc28ff73311a0cc2b06452193051af33c4/benches/concat_benchmark.rs)

</details>

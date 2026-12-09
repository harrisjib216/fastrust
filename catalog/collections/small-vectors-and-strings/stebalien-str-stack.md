# str_stack (many small strings in one buffer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> Appends many small strings into one shared buffer; building 1000 of them was ~2.5x faster than a Vec<String>, but indexing was 0.73x and iterating 0.35x as fast.

| | |
|---|---|
| **Beats** | Vec<String> built with to_string() for each item |
| **Claimed result** | 1000 strings vs Vec<String>: allocation ~2.5x speedup (~42ns per string); indexing 0.73x speedup, i.e. slower (~1.7ns per index); iteration 0.35x speedup, much slower (~1ns per iteration). |
| **Workload** | libtest benches: write the integers 0..1000 as strings into a StrStack (write!) versus collect (0..1000).map(\|i\| i.to_string()) into a Vec<String>; then index every string and iterate over all of them |
| **Metric** | time per string (ns) and speedup ratio |
| **Toolchain** | nightly rustc of 2015 with #![feature(test)] (version not stated) |
| **Measured** | 2015-08 |
| **Last commit** | 2026-05-10 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add str_stack |
| **Links** | [repository](https://github.com/Stebalien/str_stack) · [documentation](https://docs.rs/str_stack) · [benchmark](https://github.com/stebalien/str_stack/blob/654a78239fcea5f580c80187df489ad4d949d72f/README.md) |

## Verdict

Building 1000 small strings was about 2.5x faster than allocating a String for each, but the README's own figures show the cost moves to reading: indexing ran at 0.73x and iteration at 0.35x the speed of a Vec<String>. It is a win only for write-once, read-few workloads, and the figures are from 2015.

**Why tier C:** First-party; the libtest benchmark code is in the repository, but the README gives only rounded ratios, with no hardware, rustc version or date beyond the 2015 commit that added them.

## Use it when

- A parser or tokenizer builds many short strings that are read once or twice and then dropped together
- Allocation count matters more than lookup speed

## Skip it when

- Strings are read many times after building: indexing and iteration were slower than Vec<String>
- You need to remove or modify individual strings; only pop and truncate from the end are supported

## How it is fast

All strings are written into one growing String with a side Vec of end offsets, so there is one amortised allocation instead of one heap allocation per string, and write! formats straight into the shared buffer. Reads pay for it: each access computes a slice from two offsets instead of following a pointer to a ready-made String.

## What it costs

- Slower random access and iteration than Vec<String>
- Strings are write-once and freed together

## Problems with the evidence

- Figures are from August 2015 and only rounded ratios are published
- Versions before 0.1.1 (May 2026) had undefined behaviour with Default-constructed stacks, per the commit history
- Allocator improvements since 2015 shrink the cost of the many-String baseline

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> * Allocation: ~2.5x speedup (for 1000 strings) (~42ns per string) * Indexing: 0.73x speedup (slower) (~1.7ns per index) * Iterate: 0.35x speedup (much slower) (~1ns per iteration)
>
> — [github.com/stebalien/str_stack/blob/654a78239fcea5f580c80187df489ad…](https://github.com/stebalien/str_stack/blob/654a78239fcea5f580c80187df489ad4d949d72f/README.md)

> This is primarily useful when you want to allocate a bunch of small strings, use them, and then destroy them all together.
>
> — [github.com/stebalien/str_stack/blob/654a78239fcea5f580c80187df489ad…](https://github.com/stebalien/str_stack/blob/654a78239fcea5f580c80187df489ad4d949d72f/README.md)

> let stack: Vec<_> = (0..1000).map(|i| test::black_box(i).to_string()).collect();
>
> — [github.com/stebalien/str_stack/blob/654a78239fcea5f580c80187df489ad…](https://github.com/stebalien/str_stack/blob/654a78239fcea5f580c80187df489ad4d949d72f/benches/main.rs)

> write!(stack, "{}", test::black_box(i));
>
> — [github.com/stebalien/str_stack/blob/654a78239fcea5f580c80187df489ad…](https://github.com/stebalien/str_stack/blob/654a78239fcea5f580c80187df489ad4d949d72f/benches/main.rs)

</details>

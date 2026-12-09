# hybrid-format (hformat!, against std format!)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> format! alternative that folds constant arguments at compile time; 3.25x-8.12x faster than format! in its own benchmarks, but its float output differs from std's.

| | |
|---|---|
| **Beats** | std::format! (core::fmt with Display), the default way to build a String from values |
| **Claimed result** | Criterion, std::format! vs hformat!: format!("Hello, world!") 13.4ns vs 311.2ps (43x, a &'static str against an allocated String); all_dynamic (i32, f64, &str) 117ns vs 36ns (3.25x); ten_const_ten_dynamic 446.8ns vs 55ns (8.12x) |
| **Workload** | Formatting a constant string, a template with three runtime arguments (i32, f64, &str), and a 20-placeholder template with ten constant and ten runtime arguments (f64, i32, bool, &str, char) |
| **Metric** | time per call (Criterion) |
| **Toolchain** | Rust 1.100+ (the crate requires it); Criterion 0.8; flags not stated |
| **Last commit** | 2026-11-18 |
| **Platforms** | no_std (runtime formatting needs an allocator); Rust 1.100+ |
| **Install** | cargo add hybrid-format |
| **Links** | [repository](https://github.com/horacehoff/hybrid-format) · [documentation](https://docs.rs/hybrid-format) · [benchmark](https://github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574adfca505b94bfe05/README.md) |

## Verdict

The Criterion runs show hformat! 3.25x faster than format! with three runtime arguments and 8.12x with ten constant and ten runtime ones, but the 43x row compares an allocated String with returning a &'static str, floats go through zmij rather than std's Display (the crate's own tests expect 32.0 to print as "32.0", which format! prints as "32"), and a padding benchmark in the suite is left out of the README.

**Why tier C:** First-party Criterion benchmark in the repository (hybrid-format/benches/format.rs), but no hardware, OS or rustc version is given, and only three of the four benchmark groups are reported.

## Use it when

- Hot paths that build strings mixing many constants with a few runtime values (log lines, keys, messages)
- You want all-constant templates as &'static str at compile time

## Skip it when

- You need output identical to format! for floats: the crate's own tests expect a constant 32.0 to print as "32.0", where format! prints "32"
- You format custom types through Display; they need the crate's own unsafe Formatted trait to benefit
- Your crate cannot require Rust 1.100

## How it is fast

Constant arguments are formatted at compile time into the template, so only runtime values are formatted; each runtime value reports its maximum formatted size so the String is allocated once and written without reallocations or the fmt::Write/Formatter indirection; integers go through lexical-core and floats through zmij, both faster than core::fmt.

## What it costs

- Custom runtime types implement an unsafe trait whose size() must be exact or an upper bound
- Proc-macro compile-time cost, and formatting semantics that only approximate core::fmt

## Problems with the evidence

- No hardware, OS or compiler version for the numbers
- The 43x row measures returning a string literal against allocating a String, which is not the same work
- The all_dynamic_padding group is in the benchmark file but not in the README table
- Float formatting differs from std's Display, so the outputs being compared are not always identical
- A new crate (0.3, first published October 2026)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> It's **3x faster** with runtime arguments, **8x faster** with mixed arguments, and outputs a `&'static str` with all-constant arguments
>
> — [github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574ad…](https://github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574adfca505b94bfe05/README.md)

> | Benchmark | `std::format!` | `hformat!` | Speedup compared to `std::format!` | | -------- | ------- | ------- | ------- | | `format!("Hello, world!")`  | 13.4ns | 311.2ps (just a &'static str) | 43x | | `all_dynamic` (`i32`, `f64`, `&str`) | 117ns | 36ns | 3.25x | | `ten_const_ten_dynamic` (`f64`, `i32`, `bool`, `&str`, `char`) | 446.8ns | 55ns | 8.12x |
>
> — [github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574ad…](https://github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574adfca505b94bfe05/README.md)

> b.iter(|| format!("Hello {}, n={}, f={}", black_box(name), black_box(n), black_box(f)));
>
> — [github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574ad…](https://github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574adfca505b94bfe05/hybrid-format/benches/format.rs)

> let mut group = c.benchmark_group("all_dynamic_padding");
>
> — [github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574ad…](https://github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574adfca505b94bfe05/hybrid-format/benches/format.rs)

> assert_eq!(GREETING, "Hello, Doe, John | Age: 40 | $32.0!");
>
> — [github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574ad…](https://github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574adfca505b94bfe05/hybrid-format/src/tests.rs)

> zmij = "1.0.23"
>
> — [github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574ad…](https://github.com/horacehoff/hybrid-format/blob/b07570955ffba3222715c574adfca505b94bfe05/hybrid-format/Cargo.toml)

</details>

# inlinable_string (InlinableString)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0/MIT` · 🔴 abandoned

> String that keeps up to 30 bytes inline (14 on 32-bit) to skip heap allocation; 2015 microbenchmarks show 2x-26x wins on small strings, none on large.

| | |
|---|---|
| **Beats** | std::string::String |
| **Claimed result** | cargo bench (nightly), ns/iter, InlinableString vs String: from small &str 1 vs 26; push small onto empty 11 vs 23; push small onto small 17 vs 60; from large &str 32 vs 31; push large onto empty 37 vs 30; push large onto large 80 vs 78 |
| **Workload** | Microbenchmarks constructing strings from small and large &str and pushing small or large &str onto empty, small and large strings |
| **Metric** | time (ns/iter) |
| **Toolchain** | Rust nightly with #[bench] (cargo bench --features nightly), late 2015 |
| **Measured** | 2015-12 |
| **Last commit** | 2022-01-04 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add inlinable_string |
| **Links** | [repository](https://github.com/fitzgen/inlinable_string) · [documentation](https://docs.rs/inlinable_string) · [benchmark](https://github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956f5e7075c13b182/README.md) |

## Verdict

The README's nightly microbenchmarks show the inline case winning (1 ns vs 26 ns to build a small string, 17 ns vs 60 ns to push a small str onto a small one) and the heap case level or slower (37 ns vs 30 ns pushing a large str onto an empty string). They date from December 2015, with error bars as wide as the differences on the large cases, and the 1 ns result looks like work optimized away; the crate has not changed since January 2022.

**Why tier C:** First-party nightly #[bench] numbers with no hardware, rustc version or date in the README; the benchmark code is in the crate.

## Use it when

- Many short, owned strings (identifiers, tokens, map keys) whose allocation cost shows up in profiles
- Legacy code already using it, where switching is not worth it

## Skip it when

- New code: maintained small-string crates such as compact_str and smol_str cover the same need
- Strings that often exceed 30 bytes: the promotion is slower than a plain String push
- You expect the 2015 numbers to hold on today's allocator and compiler

## How it is fast

Strings of up to INLINE_STRING_CAPACITY bytes (30 on 64-bit targets) live in a fixed byte array inside the value, so creating or growing them needs no allocator call; longer strings are promoted to a heap String. The StringExt trait lets code accept either type.

## What it costs

- Every access checks inline-vs-heap; the type is larger than a 24-byte String
- Unmaintained since 2022

## Problems with the evidence

- Numbers from December 2015 on an unknown machine and nightly compiler; std String and allocators have changed since
- The 1 ns/iter result for building a small string suggests the benchmark body was partly optimized away
- Error bars (for example 31 ns +/- 10) overlap the differences on the large-string cases
- The README itself calls them very micro benchmarks
- The author of the competing arraystring crate benchmarked inlinable_string 0.1 against String in January 2019 on an undisclosed machine that was also streaming video: building a small string took 29.3 ns against 32.5 ns for String, so nowhere near the README's 1 ns vs 26 ns, while clone (16.8 vs 33.3 ns) and push_str (2.9 vs 28.1 ns) were faster; the rows are labelled 30 bytes for inlinable-string and 19 bytes for String, so the inputs may not be identical.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

> ## But is it actually faster than using `std::string::String`?
>
> — [github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956…](https://github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956f5e7075c13b182/README.md)

> test benches::bench_inlinable_string_from_small                ... bench:           1 ns/iter (+/- 0) test benches::bench_std_string_from_small                      ... bench:          26 ns/iter (+/- 14)
>
> — [github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956…](https://github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956f5e7075c13b182/README.md)

> test benches::bench_inlinable_string_push_str_small_onto_empty ... bench:          11 ns/iter (+/- 4) test benches::bench_std_string_push_str_small_onto_empty       ... bench:          23 ns/iter (+/- 10)
>
> — [github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956…](https://github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956f5e7075c13b182/README.md)

> test benches::bench_inlinable_string_push_str_small_onto_small ... bench:          17 ns/iter (+/- 6) test benches::bench_std_string_push_str_small_onto_small       ... bench:          60 ns/iter (+/- 15)
>
> — [github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956…](https://github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956f5e7075c13b182/README.md)

> test benches::bench_inlinable_string_from_large                ... bench:          32 ns/iter (+/- 6) test benches::bench_std_string_from_large                      ... bench:          31 ns/iter (+/- 10)
>
> — [github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956…](https://github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956f5e7075c13b182/README.md)

> test benches::bench_inlinable_string_push_str_large_onto_empty ... bench:          37 ns/iter (+/- 12) test benches::bench_std_string_push_str_large_onto_empty       ... bench:          30 ns/iter (+/- 9)
>
> — [github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956…](https://github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956f5e7075c13b182/README.md)

> test benches::bench_inlinable_string_push_str_large_onto_large ... bench:          80 ns/iter (+/- 24) test benches::bench_std_string_push_str_large_onto_large       ... bench:          78 ns/iter (+/- 23)
>
> — [github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956…](https://github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956f5e7075c13b182/README.md)

> However, take all this with a grain of salt! These are very micro benchmarks and your (hashtag) Real World workload may differ greatly!
>
> — [github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956…](https://github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956f5e7075c13b182/README.md)

> pub const INLINE_STRING_CAPACITY: usize = 30;
>
> — [github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956…](https://github.com/fitzgen/inlinable_string/blob/f7c0a330e1ebc5223925e8c956f5e7075c13b182/src/inline_string.rs)

> *These benchmarks ran while I streamed video and used my computer (with* **non-disclosed specs**) *as usual, so don't take the actual times too seriously, just focus on the comparison*
>
> — [github.com/paulocsanz/arraystring/blob/e5bf79fae2e9f7e26a75df24c06d…](https://github.com/paulocsanz/arraystring/blob/e5bf79fae2e9f7e26a75df24c06d46d541ecf8b8/README.md)

> string (19 bytes)             clone                 33.295 ns string (19 bytes)             from                  32.512 ns string (19 bytes)             push str              28.128 ns
>
> — [github.com/paulocsanz/arraystring/blob/e5bf79fae2e9f7e26a75df24c06d…](https://github.com/paulocsanz/arraystring/blob/e5bf79fae2e9f7e26a75df24c06d46d541ecf8b8/README.md)

> inlinable-string (30 bytes)   clone                 16.751 ns inlinable-string (30 bytes)   from_str              29.310 ns inlinable-string (30 bytes)   push_str               2.865 ns
>
> — [github.com/paulocsanz/arraystring/blob/e5bf79fae2e9f7e26a75df24c06d…](https://github.com/paulocsanz/arraystring/blob/e5bf79fae2e9f7e26a75df24c06d46d541ecf8b8/README.md)

> inlinable_string = "0.1"
>
> — [github.com/paulocsanz/arraystring/blob/e5bf79fae2e9f7e26a75df24c06d…](https://github.com/paulocsanz/arraystring/blob/e5bf79fae2e9f7e26a75df24c06d46d541ecf8b8/Cargo.toml)

</details>

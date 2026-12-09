# json-deserializer (borrowing JSON parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Safe JSON parser into a borrowing Value; 2.3x faster than serde_json's owned Value on string arrays, 1.2x to 1.6x on other shapes, in 2022.

| | |
|---|---|
| **Beats** | serde_json 1.x parsing into its owned Value (simd-json 0.4 alongside) |
| **Claimed result** | Criterion medians, json_deserializer vs serde_json vs simd_json: array of 2^20 bools 26.056 vs 30.468 vs 31.486 ms; array of 2^18 strings 10.138 vs 23.209 vs 10.941 ms (simd_json 8.0887 ms with target-cpu=native); 2^14 objects with a string 2.7681 vs 4.3823 vs 2.6357 ms; 2^10 objects with a bool 144.35 vs 197.62 vs 161.33 us. The README says ~2x faster than serde-json when parsing a list of strings. Ratios over serde_json: 1.17x, 2.29x, 1.58x and 1.37x (derived from page data). |
| **Workload** | Parsing generated JSON files (arrays of bools, arrays of strings, arrays of single-field objects) from bytes into each library's dynamic value type |
| **Metric** | time |
| **Hardware** | Intel Skylake (model not stated) |
| **Toolchain** | criterion 0.3; rustc version not stated |
| **Measured** | 2022-05 |
| **Last commit** | 2023-03-07 |
| **Platforms** | Any Rust target; forbid(unsafe_code) |
| **Install** | cargo add json-deserializer |
| **Links** | [repository](https://github.com/jorgecarleitao/json-deserializer) · [documentation](https://docs.rs/json-deserializer) · [benchmark](https://github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00efcbb2598a1b177d8eee79b/README.md) |

## Verdict

The ~2x over serde_json holds only for arrays of strings (10.138 ms vs 23.209 ms); arrays of bools, objects with a string and objects with a bool were 1.17x to 1.58x faster, and simd-json matched or beat it on two of the four inputs. The comparison is against serde_json's owned Value, not serde_json deserializing into borrowed types.

**Why tier C:** First-party criterion numbers with the bench code and input generator in the repository, but no rustc version, OS or full CPU model (only 'skilake').

## Use it when

- You need a dynamic JSON tree (not typed structs) over string-heavy documents and can keep the input buffer alive

## Skip it when

- You deserialize into typed structs: serde_json with &str or Cow fields also borrows, and that was not measured
- You need an actively maintained parser; the crate has had no commits since 2023
- simd-json is an option: it was as fast or faster on two of the four inputs

## How it is fast

Strings without escape sequences are returned as borrowed slices of the input (Cow::Borrowed), so a document of strings parses without a heap allocation per string; serde_json's Value always allocates owned Strings.

## What it costs

- The parsed value borrows from the input, so the input buffer must outlive it
- No serde integration; it produces its own Value type

## Problems with the evidence

- Benchmarks from May 2022 with serde_json 1.x and simd-json 0.4; both have had many releases since
- The headline 2x is the best of four microbenchmarks
- Compared against serde_json's owned Value only

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> When parsing e.g. a list of strings, this crate is ~2x faster than `serde-json` (see below).
>
> — [github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00e…](https://github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00efcbb2598a1b177d8eee79b/README.md)

> bool json_deserializer 2^20   time:   [26.022 ms 26.056 ms 26.090 ms] bool serde_json 2^20          time:   [30.419 ms 30.468 ms 30.516 ms] bool simd_json 2^20           time:   [31.440 ms 31.486 ms 31.531 ms]
>
> — [github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00e…](https://github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00efcbb2598a1b177d8eee79b/README.md)

> string json_deserializer 2^18 time:   [10.106 ms 10.138 ms 10.173 ms] string serde_json 2^18        time:   [23.177 ms 23.209 ms 23.243 ms] string simd_json 2^18         time:   [10.924 ms 10.941 ms 10.959 ms]
>
> — [github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00e…](https://github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00efcbb2598a1b177d8eee79b/README.md)

> # with `RUSTFLAGS='-C target-cpu=native'` (skilake in this case) string simd_json 2^18         time:   [8.0735 ms 8.0887 ms 8.1046 ms]
>
> — [github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00e…](https://github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00efcbb2598a1b177d8eee79b/README.md)

> object_string json_deserializer 2^14                         time:   [2.7631 ms 2.7681 ms 2.7736 ms] object_string serde_json 2^14                         time:   [4.3729 ms 4.3823 ms 4.3922 ms] object_string simd_json 2^14                         time:   [2.6313 ms 2.6357 ms 2.6401 ms]
>
> — [github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00e…](https://github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00efcbb2598a1b177d8eee79b/README.md)

> object_bool json_deserializer 2^10                         time:   [144.14 us 144.35 us 144.62 us] object_bool serde_json 2^10                         time:   [197.12 us 197.62 us 198.31 us] object_bool simd_json 2^10                         time:   [160.87 us 161.33 us 161.77 us]
>
> — [github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00e…](https://github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00efcbb2598a1b177d8eee79b/README.md)

> `serde-json` is both a JSON parser and data model based on serde's model (`Value`). `Value` is an owning data structure.
>
> — [github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00e…](https://github.com/jorgecarleitao/json-deserializer/blob/906b7fc7345221f00efcbb2598a1b177d8eee79b/README.md)

</details>

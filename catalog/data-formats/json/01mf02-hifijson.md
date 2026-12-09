# hifijson (high-fidelity JSON lexer and parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Dependency-free JSON parser that keeps numbers and strings exactly as written; vs serde_json (arbitrary_precision) it was 1.2x to 1.8x faster on three synthetic inputs, 1.1x to 1.4x slower on three.

| | |
|---|---|
| **Beats** | serde_json 1.0 parsing to serde_json::Value with the arbitrary_precision feature enabled |
| **Claimed result** | Parse to Value, serde_json vs hifijson: null (47 MiB) 241 ms vs 317 ms; pi (66 MiB) 1138 ms vs 648 ms; hello (76 MiB) 702 ms vs 543 ms; hello-world (143 MiB) 816 ms vs 1133 ms; arr (28 MiB) 473 ms vs 387 ms; tree (39 MiB) 1413 ms vs 1601 ms. That is 1.76x, 1.29x and 1.22x faster on pi, hello and arr, and 1.32x, 1.39x and 1.13x slower on null, hello-world and tree (derived from page data). |
| **Workload** | Synthetic inputs built in memory: JSON arrays of 10,000,000 copies of null, 3.1415, "hello", "hello\nworld" or [], and a binary tree of nested arrays of depth 23, each parsed once into the library's Value type |
| **Metric** | time (ms, one run) |
| **Toolchain** | cargo run --release --example bench (rustc version not stated) |
| **Measured** | 2025-09 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Any Rust target; no_std with alloc; MSRV 1.56 |
| **Install** | cargo add hifijson |
| **Links** | [repository](https://github.com/01mf02/hifijson) · [documentation](https://docs.rs/hifijson) · [benchmark](https://github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd5960501662c/README.md) |

## Verdict

The README itself calls the results mixed: hifijson parsed number arrays 1.8x faster, plain strings 1.3x and arrays of empty arrays 1.2x faster than serde_json, but was 1.3x slower on null, 1.4x slower on strings with escapes and 1.1x slower on a deep binary tree. The serde_json side was handicapped with arbitrary_precision, which the author notes makes its number parsing much slower.

**Why tier C:** First-party; the benchmark is a public example (cargo run --release --example bench) timed with a single Instant measurement per case, and no CPU, OS or rustc version is given.

## Use it when

- You must preserve number text exactly (big integers, decimals) and parse lots of numeric JSON
- You want a small, dependency-free parser with control over what input it accepts, for example in a jq-like tool

## Skip it when

- You deserialize into typed structs with serde_json and do not need arbitrary precision, where serde_json parses numbers much faster than in this benchmark
- Your data is dominated by keywords or escaped strings, where hifijson was slower

## How it is fast

Numbers are kept as &str slices of the input and strings as Cow<str> that borrow the input unless they contain escape sequences, so most values are never copied; serde_json's Value allocates a String for every number (under arbitrary_precision) and every string.

## What it costs

- Borrowed values tie the parsed tree to the input buffer's lifetime
- A smaller ecosystem than serde: deserializing into your own types takes more hand-written code

## Problems with the evidence

- The serde_json baseline has arbitrary_precision on, which the README says makes its number parsing much slower than the default
- Apples-to-oranges by the author's own account: the two Value types own different data, which favours hifijson on pi and hello and disfavours it on hello-world
- The README prose says hifijson is faster on deeply nested arrays, but the September 2025 table shows it slower on the tree input (1601 ms vs 1413 ms) and faster only on flat arrays of empty arrays
- One timed run per case on synthetic, single-value-type arrays; no hardware or toolchain stated

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> For better comparability, I enabled `serde_json`'s `arbitrary_precision` flag, which parses numbers to strings like `hifijson`.
>
> — [github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd596050…](https://github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd5960501662c/README.md)

> | null        |  47 MiB |       241 ms |     317 ms | | pi          |  66 MiB |      1138 ms |     648 ms | | hello       |  76 MiB |       702 ms |     543 ms | | hello-world | 143 MiB |       816 ms |    1133 ms | | arr         |  28 MiB |       473 ms |     387 ms | | tree        |  39 MiB |      1413 ms |    1601 ms |
>
> — [github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd596050…](https://github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd5960501662c/README.md)

> The results are mixed: While `hifijson` is faster on numbers, strings not containing escape sequences, and deeply nested arrays, it is slower on keywords (`null`, `true`, `false`) and strings with escape sequences. Also note that `serde_json` parses numbers much faster without `arbitrary_precision`.
>
> — [github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd596050…](https://github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd5960501662c/README.md)

> a `serde_json` `Value` uses `String` for numbers and strings where a   `hifijson` `Value` uses `&str` for numbers and `Cow<str>` for strings.
>
> — [github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd596050…](https://github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd5960501662c/README.md)

> const N: usize = 10_000_000;
>
> — [github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd596050…](https://github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd5960501662c/examples/bench.rs)

> binary(23, &mut tree);
>
> — [github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd596050…](https://github.com/01mf02/hifijson/blob/6710cb5336489ce7504f203448ccd5960501662c/examples/bench.rs)

</details>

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

**Why tier C:** The headline table is first-party (one timed run, no hardware or rustc stated), but an independent multi-language benchmark (nostrJsonBench, public harness, rustc 1.97.0 and CPU stated) also parses JSON into hifijson's and serde_json's Value types on real data, but with serde_json at default features, not the arbitrary_precision build the claim is against.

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
- An independent run in Vitor Pamplona's nostrJsonBench (report of 2026-10-23; he maintains a JVM Nostr library, not a Rust JSON parser) parsed 31,161 real Nostr events single-threaded on a 4-core Xeon with rustc 1.97.0, lto=fat and target-cpu=native: hifijson 0.5.0 into its Value took 1,385 ns/event against 1,059 for serde_json 1.0.154 into Value (default features, no arbitrary_precision), and through serde into typed structs 1,401 against 722, so hifijson was 1.3x and 1.9x slower (derived from page data).

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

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

> | 18 | Rust | `serde_json-value` | string | 818 | 1,059 | 0.53× | 2,461 | 23.4 | 22.0 | 1.4 | – | 1,978 | MIT OR Apache-2.0 |
>
> — [raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd4…](https://raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd458324bf276dea1c933ee7e430ab6/results/reference/2026-10-23/report.md)

> | 21 | Rust | `hifijson-value` | string | 626 | 1,385 | 0.40× | 1,731 | 7.1 | 5.0 | 2.2 | – | 1,259 | MIT |
>
> — [raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd4…](https://raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd458324bf276dea1c933ee7e430ab6/results/reference/2026-10-23/report.md)

> | 34 | Rust | `hifijson-serde-typed` | string | 618 | 1,401 | 0.40× | 1,655 | 15.5 | 14.0 | 1.5 | – | 1,281 | MIT |
>
> — [raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd4…](https://raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd458324bf276dea1c933ee7e430ab6/results/reference/2026-10-23/report.md)

> | 6 | Rust | `serde_json-typed` | string | 1,201 | 722 | 0.78× | 1,644 | 15.4 | 14.0 | 1.4 | – | 1,281 | MIT OR Apache-2.0 |
>
> — [raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd4…](https://raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd458324bf276dea1c933ee7e430ab6/results/reference/2026-10-23/report.md)

> | rust | rustc 1.97.0 (2d8144b78 2026-07-07), -C target-cpu=native, release (lto=fat, codegen-units=1) | Intel(R) Xeon(R) Processor ×4 | warmup 1000 ms, ≥2000 ms, ≥5 rounds |
>
> — [raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd4…](https://raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd458324bf276dea1c933ee7e430ab6/results/reference/2026-10-23/report.md)

> hifijson = { version = "0.5.0", features = ["serde"] }
>
> — [raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd4…](https://raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd458324bf276dea1c933ee7e430ab6/rust/Cargo.toml)

> serde_json = "1.0.154"
>
> — [raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd4…](https://raw.githubusercontent.com/vitorpamplona/nostrJsonBench/a4ee4474fdd458324bf276dea1c933ee7e430ab6/rust/Cargo.toml)

</details>

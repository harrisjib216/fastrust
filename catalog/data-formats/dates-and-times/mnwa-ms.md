# ms-converter

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Dates and times](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (no dependencies)` · `MIT` · 🔴 abandoned

> Hand-written parser for human durations like "1d" or "1.5h" that benchmarks 11,191x faster than the regex-per-call ms crate.

| | |
|---|---|
| **Beats** | The ms crate (0.1.1, a port of the JavaScript ms package) parsing "1d" into milliseconds |
| **Claimed result** | 8 ns/iter vs 328,517 ns/iter for ms!("1d"); "faster than `ms` by more than 11191 times" |
| **Workload** | Parse the string "1d" into a number of milliseconds |
| **Metric** | Time per call (libtest bench) |
| **Hardware** | MacBook Pro (16-inch, 2019), 2.3 GHz 8-core Intel Core i9, 16 GB DDR4 |
| **OS** | macOS Catalina 10.15.3 |
| **Toolchain** | Rust 1.42.0 (cargo +nightly bench) |
| **Measured** | 2020-03 |
| **Last commit** | 2021-11-25 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo add ms-converter |
| **Links** | [repository](https://github.com/Mnwa/ms) · [documentation](https://docs.rs/ms-converter) · [benchmark](https://github.com/Mnwa/ms/blob/5de2fbdc8b2a352b415dcc86c306fe7e01c3f0c3/Benchmark.md) |

## Verdict

The benchmark is real, 8 ns against 328,517 ns, but the "11191 times" mostly measures the baseline building a fresh Regex on every call: the ms crate compiles its pattern inside process(). Any parser that caches its regex, or humantime's hand-written parser, removes most of that gap, and neither is compared.

**Why tier A:** Benchmark code, the exact command, rustc 1.42.0 and the MacBook Pro i9 are all in Benchmark.md, and the baseline crate's source is public.

## Use it when

- You parse many short JavaScript-style duration strings ("10s", "2.5h") and want no dependencies

## Skip it when

- You already use humantime or jiff, which parse durations without regex too
- You need calendar-aware spans or a maintained crate

## How it is fast

It scans the number and the unit suffix by hand and multiplies by a constant, so a call is a few comparisons; the baseline compiles a case-insensitive regex with a dozen alternations on every call before matching.

## What it costs

- Accepts only the ms-style unit grammar

## Problems with the evidence

- The baseline is a 2019 crate with about 15k downloads that recompiles its regex on every call, not the common default (humantime)
- The libtest bench passes a literal with no black_box and the function is #[inline(always)], so part of the 8 ns may be constant folding
- Single 2020 run on a laptop

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> test tests::bench_ms_converter ... bench: 8 ns/iter (+/- 0)
>
> — [github.com/Mnwa/ms/blob/5de2fbdc8b2a352b415dcc86c306fe7e01c3f0c3/Be…](https://github.com/Mnwa/ms/blob/5de2fbdc8b2a352b415dcc86c306fe7e01c3f0c3/Benchmark.md)

> test tests::bench_ms_second ... bench: 328,517 ns/iter (+/- 152,948)
>
> — [github.com/Mnwa/ms/blob/5de2fbdc8b2a352b415dcc86c306fe7e01c3f0c3/Be…](https://github.com/Mnwa/ms/blob/5de2fbdc8b2a352b415dcc86c306fe7e01c3f0c3/Benchmark.md)

> `ms_converter` is faster than `ms` by more than 11191 times!
>
> — [github.com/Mnwa/ms/blob/5de2fbdc8b2a352b415dcc86c306fe7e01c3f0c3/Be…](https://github.com/Mnwa/ms/blob/5de2fbdc8b2a352b415dcc86c306fe7e01c3f0c3/Benchmark.md)

> * Processor `2,3 GHz 8-Core Intel Core i9`
>
> — [github.com/Mnwa/ms/blob/5de2fbdc8b2a352b415dcc86c306fe7e01c3f0c3/Be…](https://github.com/Mnwa/ms/blob/5de2fbdc8b2a352b415dcc86c306fe7e01c3f0c3/Benchmark.md)

> * Rust `1.42.0`
>
> — [github.com/Mnwa/ms/blob/5de2fbdc8b2a352b415dcc86c306fe7e01c3f0c3/Be…](https://github.com/Mnwa/ms/blob/5de2fbdc8b2a352b415dcc86c306fe7e01c3f0c3/Benchmark.md)

> let re = Regex::new(r"(?i)^((?:\d+)?\.?\d+) *(milliseconds?|msecs?|ms|seconds?|secs?|s|minutes?|mins?|m|hours?|hrs?|h|days?|d|weeks?|w|years?|yrs?|y)?$").unwrap();
>
> — [github.com/nesso99/ms-rust/blob/5a579c9f5b45851086ace2bfa506f541e49…](https://github.com/nesso99/ms-rust/blob/5a579c9f5b45851086ace2bfa506f541e49b3bbd/src/lib.rs)

</details>

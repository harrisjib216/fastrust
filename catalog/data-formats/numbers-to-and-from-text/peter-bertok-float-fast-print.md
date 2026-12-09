# float_fast_print (early Ryu port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🔴 abandoned

> Safe-Rust port of Ryu shortest float printing, about 4x faster than std's f32 formatting on its one benchmark value; superseded by the ryu crate.

| | |
|---|---|
| **Beats** | std's Display and Debug formatting of f32 (write! with {} and {:?}); also the dtoa crate |
| **Claimed result** | f32: write_f32_shortest 25 ns/iter vs std format 109 ns, std debug 108 ns, dtoa 45 ns |
| **Workload** | Formatting one fixed f32 value (-28215.12291248e-43) into a reused Vec<u8> |
| **Metric** | ns/iter (libtest bench) |
| **Toolchain** | nightly (#![feature(test)]) |
| **Measured** | 2018-07 |
| **Last commit** | 2018-07-31 |
| **Platforms** | Any |
| **Install** | cargo add float_fast_print |
| **Links** | [repository](https://github.com/peter-bertok/float_fast_print) · [documentation](https://docs.rs/float_fast_print) · [benchmark](https://github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354de08c69f3325d9d03e0a/README.md) |

## Verdict

25 ns against 109 ns for std's {} and 45 ns for dtoa is a single hard-coded subnormal f32 (-28215.12291248e-43), which std's Display writes out as a long fixed-point string, so the outputs differ in length; no f64 figures were published. The crate stopped in July 2018, and the ryu crate became the maintained Ryu implementation used by serde_json.

**Why tier C:** First-party nightly libtest benchmarks in the repo; machine and rustc version not stated.

## Use it when

- You need shortest round-trip f32 printing in safe Rust and accept an unmaintained crate (otherwise use ryu)

## Skip it when

- Any new code: use the maintained ryu crate instead
- You need std's exact Display output (fixed-point rather than shortest form)

## How it is fast

Ryu computes the shortest round-tripping decimal digits with fixed-width integer arithmetic and small lookup tables, without the bignum fallback of std's Grisu/Dragon formatting.

## What it costs

- Unmaintained since 2018

## Problems with the evidence

- One constant subnormal input; std's {} renders it as a long fixed-point string
- Only f32 timings published; 2018 nightly

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> test tests::bench_dtoa               ... bench:          45 ns/iter (+/- 1)
>
> — [github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354d…](https://github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354de08c69f3325d9d03e0a/README.md)

> test tests::bench_f32_debug          ... bench:         108 ns/iter (+/- 0)
>
> — [github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354d…](https://github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354de08c69f3325d9d03e0a/README.md)

> test tests::bench_f32_format         ... bench:         109 ns/iter (+/- 0)
>
> — [github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354d…](https://github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354de08c69f3325d9d03e0a/README.md)

> test tests::bench_write_f32_shortest ... bench:          25 ns/iter (+/- 0)
>
> — [github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354d…](https://github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354de08c69f3325d9d03e0a/README.md)

> let x: f32 = -28215.12291248e-43;
>
> — [github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354d…](https://github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354de08c69f3325d9d03e0a/tests/benchmarks.rs)

> write!(&mut buffer, "{}", x);
>
> — [github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354d…](https://github.com/peter-bertok/float_fast_print/blob/6bb467250096f008c354de08c69f3325d9d03e0a/tests/benchmarks.rs)

</details>

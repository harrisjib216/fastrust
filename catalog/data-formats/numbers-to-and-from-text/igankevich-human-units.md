# human-units (integer-only human-readable sizes and durations)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Integer-only size/duration formatting, 3.6-6.7x faster than human_bytes and human-repr in a single-input benchmark from an old release.

| | |
|---|---|
| **Beats** | human_bytes 0.4.3 and human-repr 1.1.0 (small formatting crates; humansize and bytesize, the most used ones, are not compared) |
| **Claimed result** | Format size then to_string: 24.24 ns vs 88.40 ns (human_bytes) and 161.38 ns (human-repr); format duration: 41.55 ns vs 229.47 ns (human-repr); README summary 72–85% faster |
| **Workload** | Formatting u64::MAX bytes and the largest Duration to a short human-readable String. |
| **Metric** | time per call (Criterion mean) |
| **Hardware** | x86_64 laptop |
| **Toolchain** | Rust 1.80.1 |
| **Measured** | 2024 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Any (no_std) |
| **Install** | cargo add human-units |
| **Links** | [repository](https://github.com/igankevich/human-units) · [documentation](https://docs.rs/human-units) · [benchmark](https://github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35ae7509ba9d65/README.md) |

## Verdict

The README's '72–85% faster than similar libraries' comes from one Criterion table: formatting a size took 24.24 ns against 88.40 ns for human_bytes and 161.38 ns for human-repr, and a duration 41.55 ns against 229.47 ns for human-repr. The gap is plausible because human-units avoids floating point and builds its string with integer arithmetic, but the comparison set leaves out humansize and bytesize, each input is a single value (u64::MAX bytes and the maximum Duration), the outputs differ in precision and format, and the table was measured on human-units 0.1.3 while the crate is now at 0.6.1.

**Why tier C:** First-party; the Rust version and Criterion benches are public, but the hardware is only 'a x86_64 laptop' and the numbers are several releases old.

## Use it when

- Config files and CLI arguments that need exact, round-trippable sizes and durations
- no_std or size-constrained binaries that print sizes

## Skip it when

- You need decimal precision or a specific output style that humansize or bytesize already provide

## How it is fast

Sizes and durations are scaled and printed with integer division and remainder into a small fixed buffer, with no floating-point formatting and no heap allocation until to_string.

## What it costs

- Short, approximate output (e.g. integer units) rather than configurable decimal formatting

## Problems with the evidence

- Benchmarked on version 0.1.3; the crate is now 0.6.1
- One input value per benchmark; humansize and bytesize not compared

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> - **72–85%** faster than similar libraries (see benchmarks below).
>
> — [github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35…](https://github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35ae7509ba9d65/README.md)

> Benchmarks were done with Rust 1.80.1 on a x86\_64 laptop.
>
> — [github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35…](https://github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35ae7509ba9d65/README.md)

> | `human_bytes` | 0.4.3 | `fast`       | `format_size_then_to_string` | 88.40 ns ± 5.02 ns| | `human-repr`  | 1.1.0 | `1024,space` | `format_size_then_to_string` | 161.38 ns ± 13.29 ns| | `human-units` | 0.1.3 |              | `format_size_then_to_string` | **24.24 ns ± 1.23 ns** |
>
> — [github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35…](https://github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35ae7509ba9d65/README.md)

> | `human-repr`  | 1.1.0 | `1024,space` | `format_duration_then_to_string` | 229.47 ns ± 11.90 ns| | `human-units` | 0.1.3 |              | `format_duration_then_to_string` | **41.55 ns ± 2.77 ns** |
>
> — [github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35…](https://github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35ae7509ba9d65/README.md)

> black_box(u64::MAX)
>
> — [github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35…](https://github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35ae7509ba9d65/benches/size.rs)

> version = "0.6.1"
>
> — [github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35…](https://github.com/igankevich/human-units/blob/a2189f5396bce8bc131cd0d07f35ae7509ba9d65/Cargo.toml)

</details>

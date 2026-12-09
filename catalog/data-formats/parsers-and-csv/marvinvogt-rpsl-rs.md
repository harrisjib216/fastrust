# rpsl-rs (Routing Policy Specification Language parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Zero-copy RPSL parser whose 130-250x claim times other parsers' interpreter and JVM start-up.

| | |
|---|---|
| **Beats** | RPSL::Parser (Perl), irrdnet/irrd's parser (Python) and RIPE-NCC/whois (Java) |
| **Claimed result** | AS3257 aut-num object: rpsl-rs 508.67 µs (cargo bench) vs RPSL::Parser 59.4 ms, irrd 93.5 ms, RIPE whois 114.7 ms (hyperfine, whole process); README: 130-250x faster than other parsers |
| **Workload** | Parsing one large aut-num object (AS3257) |
| **Metric** | time |
| **Hardware** | Apple M1 Max (2022) |
| **OS** | macOS 15.0 |
| **Toolchain** | rustc 1.81.0; perl 5.36.0; Python 3.11.2; OpenJDK 17.0.12 |
| **Measured** | 2024 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Any |
| **Install** | cargo add rpsl-rs |
| **Links** | [repository](https://github.com/marvinvogt/rpsl-rs) · [documentation](https://docs.rs/rpsl-rs) · [benchmark](https://github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9a4c9d570/docs/benchmark/README.md) |

## Verdict

The '130-250x faster than other parsers' compares rpsl-rs's in-process parse time from cargo bench (508.67 µs) with hyperfine timings of whole Perl, Python and Java processes (59.4, 93.5 and 114.7 ms), which include interpreter or JVM start-up and module imports. The ratio measures process start-up more than parsing, and the published figures give 117-225x rather than 130-250x (derived from page data); the rpsl-rs row's mean is also below its own minimum.

**Why tier C:** First-party; the harness is public and versions and the machine are stated, but the method compares unlike quantities.

## Use it when

- Parsing RPSL objects or whois responses in Rust

## Skip it when

- You are choosing on the 130-250x figure; it does not measure parse time alone

## How it is fast

Zero-copy parsing that borrows attribute names and values from the input.

## Problems with the evidence

- cargo bench in-process timing compared with hyperfine whole-process runs
- Stated range does not match the table
- rpsl-rs mean (508.67 µs) is below its listed minimum (509.11 µs)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> 130-250x faster than other parsers
>
> — [github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9…](https://github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9a4c9d570/README.md)

> | **rpsl-rs**      | **508.67 µs**     | 509.11 µs | 509.67 µs | rustc 1.81.0 (eeb90cda1 2024-09-04) LLVM 18.1.7 |
>
> — [github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9…](https://github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9a4c9d570/docs/benchmark/README.md)

> | [RPSL::Parser]   | 59.4 ms ± 3.2 ms  | 58.1 ms   | 81.3 ms   | perl v5.36.0
>
> — [github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9…](https://github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9a4c9d570/docs/benchmark/README.md)

> | [irrdnet/irrd]   | 93.5 ms ± 2.5 ms  | 90.7 ms   | 102.4 ms  | Python 3.11.2
>
> — [github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9…](https://github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9a4c9d570/docs/benchmark/README.md)

> | [RIPE-NCC/whois] | 114.7 ms ± 6.3 ms | 106.5 ms  | 124.6 ms  | openjdk version "17.0.12" 2024-07-16
>
> — [github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9…](https://github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9a4c9d570/docs/benchmark/README.md)

> _Parsing of the AS3257 aut-num object on a 2022 M1 Max running macOS 15.0 (24A335)._
>
> — [github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9…](https://github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9a4c9d570/docs/benchmark/README.md)

> Benchmarks for the parser itself are done using `cargo bench`, while any external parser is benchmarked using [hyperfine].
>
> — [github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9…](https://github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9a4c9d570/docs/benchmark/README.md)

> hyperfine -N --warmup 3 "python3 docs/benchmark/irrdnet_irrd/main.py"
>
> — [github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9…](https://github.com/marvinvogt/rpsl-rs/blob/bc0f5056681805d606ae18c117489db9a4c9d570/docs/benchmark/irrdnet_irrd/run.just)

</details>

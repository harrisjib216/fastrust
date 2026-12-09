# smoothutf8 (short-string UTF-8 validation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Formally verified UTF-8 validator tuned for short strings; 2x-5x faster than core::str::from_utf8 below 32 bytes, equal on long ASCII.

| | |
|---|---|
| **Beats** | core::str::from_utf8 (and the simdutf8 crate) |
| **Claimed result** | ASCII, ns per call, verify (safe) vs core::str vs simdutf8: 4 B Sapphire Rapids 1.49 vs 7.05 vs 7.16; 4 B Graviton4 1.27 vs 3.75 vs 3.81; 8 B Sapphire Rapids 2.23 vs 8.23 vs 7.96; 32 B Sapphire Rapids 2.99 vs 6.91 vs 6.39; 32 B Graviton4 1.88 vs 3.39 vs 3.42; 128 B Sapphire Rapids 6.58 vs 10.60 vs 5.26. 64 KiB throughput vs core::str::from_utf8, default build: ASCII 1.0×, ~10% non-ASCII 1.6×, ~30% 1.3×, 100% 1.1×; with x86-64-v3 1.7× to 2.2× |
| **Workload** | Validate ASCII strings of 4 to 128 bytes (the protobuf string-field case), and 64 KiB inputs with 0% to 100% non-ASCII |
| **Metric** | time per call (Criterion median, 250 samples); throughput ratio |
| **Hardware** | AWS c7i.metal-24xl (Sapphire Rapids) and c8g.metal-24xl (Graviton4, Neoverse-V2), bare metal |
| **Toolchain** | Default build, no target-cpu override (x86-64-v3 rows use -C target-cpu=x86-64-v3) |
| **Measured** | 2026-06 |
| **Last commit** | 2026-09-27 |
| **Platforms** | Any Rust target, no_std; SWAR on all targets, AVX2 or NEON prefix scans when enabled |
| **Install** | cargo add smoothutf8 |
| **Links** | [repository](https://github.com/iainmcgin/smooth-utf8) · [documentation](https://docs.rs/smoothutf8) · [benchmark](https://github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580e35e0bacc48/README.md) |

## Verdict

The claim is scoped and the numbers match it: on 4 to 32 byte ASCII strings the safe verify took 1.27 to 2.99 ns against 3.39 to 8.23 ns for core::str::from_utf8 on Sapphire Rapids and Graviton4, about 2x to 5x. At 128 bytes simdutf8 overtakes it on Sapphire Rapids, and at 64 KiB the default build only matches std on ASCII (1.0x) while gaining 1.1x to 1.6x on mixed text (derived from page data).

**Why tier C:** First-party Criterion medians on named dedicated bare-metal AWS instances with build flags stated and run logs in the repository, but no rustc version.

## Use it when

- You validate many short strings, such as protobuf or other wire-format string fields
- You want a validator with a machine-checked proof (Verus) for the scalar path

## Skip it when

- Your strings are long and ASCII; std is as fast in the default build, and simdutf8 is faster
- You cannot enable x86-64-v3 or the simdutf8 feature but need large-input speed

## How it is fast

Short inputs are covered with overlapping in-bounds word loads instead of a byte loop or a stack copy, followed by a shift-based DFA for non-ASCII. Callers that guarantee 8 readable bytes after a field (SlackBuf) get a single masked load, which suits protobuf decoders validating many small string fields.

## What it costs

- The fastest slack path needs readable padding after each field

## Problems with the evidence

- The short-size table predates the 0.2.2 tail rewrite for some verify rows, which the benchmark notes supersede with an A/B
- Absolute sub-2 ns timings do not transfer between machines; the docs advise trusting ratios within one run

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> On short ASCII inputs (≤32 bytes — the protobuf-field-value regime) even the fully safe `verify` is 2–5× faster than `core::str::from_utf8` and `simdutf8`
>
> — [github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580…](https://github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580e35e0bacc48/README.md)

> | **4 B** Sapphire Rapids | 1.49 | 1.40 | 1.33 | 7.05 | 7.16 | | **4 B** Graviton4 | 1.27 | 0.94 | 1.05 | 3.75 | 3.81 | | **8 B** Sapphire Rapids | 2.23 | 1.37 | 1.31 | 8.23 | 7.96 | | **8 B** Graviton4 | 1.71 | 1.13 | 1.14 | 5.29 | 5.49 | | **32 B** Sapphire Rapids | 2.99 | 2.42 | 2.76 | 6.91 | 6.39 | | **32 B** Graviton4 | 1.88 | 1.50 | 1.79 | 3.39 | 3.42 | | **128 B** Sapphire Rapids | 6.58 | 5…
>
> — [github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580…](https://github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580e35e0bacc48/README.md)

> Default build (no `target-cpu` override, no `simdutf8` feature on the smoothutf8 columns), 250-sample criterion medians, dedicated bare-metal.
>
> — [github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580…](https://github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580e35e0bacc48/README.md)

> | build | ASCII | ~10% non-ASCII | ~30% non-ASCII | 100% non-ASCII | dependencies |
>
> — [github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580…](https://github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580e35e0bacc48/README.md)

> | default | 1.0× | 1.6× | 1.3× | 1.1× | none | | `RUSTFLAGS="-C target-cpu=x86-64-v3"` | 1.7× | 2.2× | 1.8× | 1.6× | none |
>
> — [github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580…](https://github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580e35e0bacc48/README.md)

> ## Sapphire Rapids (`c7i.metal-24xl`, default x86-64 build)
>
> — [github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580…](https://github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580e35e0bacc48/doc/BENCHMARKS.md)

> ## Graviton4 (`c8g.metal-24xl`, Neoverse-V2, default aarch64 build)
>
> — [github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580…](https://github.com/iainmcgin/smooth-utf8/blob/91d1acd09fa14fc82c305c73f4580e35e0bacc48/doc/BENCHMARKS.md)

</details>

# naive_opt (memchr-accelerated naive substring search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Naive substring search that jumps between candidate bytes with memchr; 7.5x faster than str::find on its own synthetic short-line benchmark from a 2007 CPU and rustc 1.66.

| | |
|---|---|
| **Beats** | std str::find / match_indices (Two-Way) |
| **Claimed result** | English haystack: std_str_str 757.800 vs func_str_str 102.100 and trait_str_str 98.238; std_indices 470.700 vs func_indices 100.840; Japanese: 521.920 vs 121.790 (units μc as printed); about 7.5x for English find (derived from page data) |
| **Workload** | Find a 27-byte needle in each of 500 synthetic lines of about 360 bytes (English and Japanese variants) |
| **Metric** | Time per pass over all lines (Criterion) |
| **Hardware** | Intel Q6600 @ 2.40GHz |
| **OS** | Linux (glibc and x86_64-unknown-linux-musl) |
| **Toolchain** | rustc 1.66.0 (69f9c33d7 2022-12-12) |
| **Last commit** | 2026-06-03 |
| **Platforms** | Any Rust target |
| **Install** | cargo add naive_opt |
| **Links** | [repository](https://github.com/aki-akaguma/naive_opt) · [documentation](https://docs.rs/naive_opt) · [benchmark](https://github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2fec0a3542138/README.md) |

## Verdict

The README's table has std taking 757.800 against about 100 per pass for naive_opt on the English data, about 7.5x, and 470.700 against 100.840 for match_indices. The data is one synthetic workload: 500 lines of about 360 bytes, made of repeated phrases, searched for a single 27-byte needle that occurs at most once per line. That favours a memchr-then-verify search, because std's Two-Way searcher pays its setup cost on every short line. The figures come from rustc 1.66 (December 2022) on a 2007 Core 2 Quad Q6600 without SSE4 or AVX, and the units are given only as 'μc'. Naive search also has a quadratic worst case that Two-Way avoids.

**Why tier A:** Criterion harness in the repository with rustc version and CPU stated; first-party and synthetic.

## Use it when

- Many short haystacks searched for a needle with a rare byte
- ASCII case-insensitive search (includes_ignore_ascii_case)

## Skip it when

- Long or adversarial haystacks, where naive search can go quadratic
- General substring search: memchr::memmem is the usual choice

## How it is fast

Picks one byte of the needle, finds its occurrences with a SIMD memchr (from memx), and compares the needle only there, with no per-search preprocessing.

## What it costs

- Worst case O(n·m)

## Problems with the evidence

- Single synthetic workload
- 2007 CPU and rustc 1.66
- First-party

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> - compile by rustc 1.66.0 (69f9c33d7 2022-12-12)
>
> — [github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2f…](https://github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2fec0a3542138/README.md)

> | std_str_str             |  757.800 μc |  521.920 μc |  728.020 μc |  520.580 μc |
>
> — [github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2f…](https://github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2fec0a3542138/README.md)

> | func_str_str            |  102.100 μc |  121.790 μc |  122.460 μc |  122.300 μc |
>
> — [github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2f…](https://github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2fec0a3542138/README.md)

> | trait_str_str           |   98.238 μc |  120.290 μc |  116.560 μc |  117.960 μc |
>
> — [github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2f…](https://github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2fec0a3542138/README.md)

> | std_indices             |  470.700 μc |  370.070 μc |  468.480 μc |  392.680 μc | | func_indices            |  100.840 μc |  118.750 μc |  101.620 μc |  146.220 μc |
>
> — [github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2f…](https://github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2fec0a3542138/README.md)

> - bench on intel Q6600 @ 2.40GHz
>
> — [github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2f…](https://github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2fec0a3542138/README.md)

> (v, match_cnt, "my dear WatsThis gentleman ", "", "")
>
> — [github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2f…](https://github.com/aki-akaguma/naive_opt/blob/391584024fd646f389e0b353d9b2fec0a3542138/xbench/benches/create_data.rs)

</details>

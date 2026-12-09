# rustybuzz (text shaping)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Pure-Rust port of HarfBuzz's shaper on top of ttf-parser; by its own README 1.5-2x slower than HarfBuzz, and now archived in favour of HarfRust.

| | |
|---|---|
| **Beats** | HarfBuzz (C++) through the harfbuzz_rs bindings at git revision 43f0fb5, HarfBuzz version not stated; July 2024 |
| **Claimed result** | Not a speedup. README: "We're 1.5-2x slower than harfbuzz." Benchmark on M1 Pro, HarfBuzz vs rustybuzz in ns per iteration: English paragraph_long 134,123.63 vs 350,304.15; English paragraph_long_mono 18,446.74 vs 80,886.36; Arabic paragraph_long 164,095.44 vs 336,837.60; Hindi paragraph_long 518,143.75 vs 835,427.60; Myanmar paragraph_long 1,037,674.90 vs 2,947,060.40; Thai paragraph_long 182,055.73 vs 358,512.50; Arabic word_1 12,621.25 vs 10,375.69; English aat_word_1 10,451.48 vs 4,410.85. That is rustybuzz 2.61x, 4.38x, 2.05x, 1.61x, 2.84x and 1.97x slower on the paragraphs, and 1.22x and 2.37x faster on the two single words; across all 70 workloads 1.76x slower by geometric mean, slower on 65 and more than 2x slower on 27 (derived from page data) |
| **Workload** | Shaping short words, sentences and paragraphs of Arabic, English, Hebrew, Hindi, Khmer, Myanmar and Thai text with fonts bundled in the benches crate, including AAT fonts and variable-font cases; each benchmark shapes one string per iteration with rustybuzz and with HarfBuzz through harfbuzz_rs. |
| **Metric** | time per shaping call (ns/iter) |
| **Hardware** | Apple M1 Pro |
| **Toolchain** | cargo +nightly bench (rustc version not stated) |
| **Measured** | 2024-07 |
| **Last commit** | 2026-07-26 |
| **Platforms** | Any; no_std |
| **Install** | cargo add rustybuzz |
| **Links** | [repository](https://github.com/harfbuzz/rustybuzz) · [documentation](https://docs.rs/rustybuzz) · [benchmark](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/benches/README.md) |

## Verdict

Not faster than HarfBuzz, and its README says so: "We're 1.5-2x slower than harfbuzz." Its own July 2024 run on an M1 Pro has it slower on 65 of 70 workloads, about 1.76x slower by geometric mean and up to 4.4x slower on monospace English. It was faster only on five single-word workloads. The project was deprecated and archived in July 2026 in favour of HarfRust.

**Why tier C:** First-party numbers. The cargo bench suite and its fonts and texts are in the repository and the machine is named, but the nightly rustc version, the HarfBuzz version bundled by harfbuzz_rs and the OS are not stated.

## Use it when

- You already depend on it through an older crate and cannot move to HarfRust yet.
- You need shaping with no C++ toolchain and accept a slower, unmaintained shaper.

## Skip it when

- You are starting anything new: the README tells all users to switch to HarfRust.
- Shaping throughput matters: on its own benchmarks it was slower than HarfBuzz on 65 of 70 workloads.

## How it is fast

It isn't meant to be: rustybuzz is a line-by-line port of HarfBuzz's shaping code that leaves out HarfBuzz's accelerators and caches to keep the port simple to sync. It wins only on a few single-word runs, where its lighter setup costs less than HarfBuzz's.

## What it costs

- No C++ dependency or build step, in exchange for slower shaping.
- Malformed fonts return an error instead of falling back to a dummy shaper as HarfBuzz does.

## Problems with the evidence

- The "1.5-2x slower" sentence dates from November 2020; the July 2024 data has 27 of 70 workloads more than 2x slower, so the sentence understates the gap.
- HarfBuzz is called through the harfbuzz_rs bindings, so some of each HarfBuzz call is binding overhead; the bundled HarfBuzz version and its build flags are not stated.
- Benchmarks are by the rustybuzz maintainers on one Apple M1 Pro; no x86 numbers.
- Archived: no further fixes, and it tracks HarfBuzz 10.1.0.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> At the moment, performance isn't that great. We're 1.5-2x slower than harfbuzz.
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/README.md)

> **NOTE:** This project is not developed further, unmaintained, and archived. We recommend that all users witch to [HarfRust](https://github.com/harfbuzz/harfrust) instead.
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/README.md)

> HARFBUZZ_SYS_NO_PKG_CONFIG="" cargo +nightly bench
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/benches/README.md)

> ## Results (on M1 Pro)
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/benches/README.md)

> test english::paragraph_long::hb      ... bench:     134,123.63 ns/iter (+/- 5,137.36) test english::paragraph_long::rb      ... bench:     350,304.15 ns/iter (+/- 4,397.90)
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/benches/README.md)

> test english::paragraph_long_mono::hb ... bench:      18,446.74 ns/iter (+/- 1,024.47) test english::paragraph_long_mono::rb ... bench:      80,886.36 ns/iter (+/- 9,213.32)
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/benches/README.md)

> test arabic::paragraph_long::hb       ... bench:     164,095.44 ns/iter (+/- 6,931.38) test arabic::paragraph_long::rb       ... bench:     336,837.60 ns/iter (+/- 14,450.79)
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/benches/README.md)

> test arabic::word_1::hb               ... bench:      12,621.25 ns/iter (+/- 607.71) test arabic::word_1::rb               ... bench:      10,375.69 ns/iter (+/- 608.65)
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/benches/README.md)

> test english::aat_word_1::hb          ... bench:      10,451.48 ns/iter (+/- 268.08) test english::aat_word_1::rb          ... bench:       4,410.85 ns/iter (+/- 97.72)
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/benches/README.md)

> test hindi::paragraph_long::hb        ... bench:     518,143.75 ns/iter (+/- 23,976.89) test hindi::paragraph_long::rb        ... bench:     835,427.60 ns/iter (+/- 28,832.41)
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/benches/README.md)

> test myanmar::paragraph_long::hb      ... bench:   1,037,674.90 ns/iter (+/- 39,378.67) test myanmar::paragraph_long::rb      ... bench:   2,947,060.40 ns/iter (+/- 98,205.12)
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/benches/README.md)

> test thai::paragraph_long::hb         ... bench:     182,055.73 ns/iter (+/- 8,467.80) test thai::paragraph_long::rb         ... bench:     358,512.50 ns/iter (+/- 11,501.01)
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/benches/README.md)

> harfbuzz_rs = { git = "https://github.com/harfbuzz/harfbuzz_rs/", rev = "43f0fb5" }
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/benches/Cargo.toml)

> (accelerators and caches) which have not been included in `rustybuzz`. As a result of this, performance is much worse in many cases
>
> — [github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b…](https://github.com/harfbuzz/rustybuzz/blob/9faca967408677f17bc15366dbdc3d2b683d1489/README.md)

</details>

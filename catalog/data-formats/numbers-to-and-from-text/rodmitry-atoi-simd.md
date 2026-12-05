# atoi_simd (integer parsing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> SIMD &[u8]-to-integer parser, 1.7x-4.3x faster than str::parse::<u64>() when built with SSE4.1/AVX2 target features.

| | |
|---|---|
| **Beats** | std's str::parse::<u64>() on a nightly-2026-05 toolchain |
| **Claimed result** | u64 parse, mean per iteration (two parses): 1 digit 3.2594 ns vs 5.6543 ns, 8 digits 5.3750 ns vs 13.182 ns, 16 digits 5.2212 ns vs 22.381 ns, 20 digits 9.4722 ns vs 33.235 ns; 1.7x-4.3x (ratios derived from page data) |
| **Workload** | Parse two u64 strings of the same length (1 to 20 digits) from &[u8] and subtract them, against the same strings through str::parse::<u64>(). |
| **Metric** | time |
| **Hardware** | Intel Core i7-9700K |
| **OS** | Windows 10 |
| **Toolchain** | rustc 1.97.0-nightly (2026-05-01), lto = "fat", codegen-units = 1, -C target-feature=+sse2,+sse3,+sse4.1,+ssse3,+avx,+avx2 |
| **Measured** | 2026-05-03 |
| **Last commit** | 2026-05-23 |
| **Platforms** | SIMD on x86_64 (SSE4.1, AVX2) and aarch64 (Neon) when target features are enabled; scalar fallback elsewhere; no_std |
| **Install** | cargo add atoi_simd |
| **Links** | [repository](https://github.com/RoDmitry/atoi_simd) · [documentation](https://docs.rs/atoi_simd) · [benchmark](https://github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c0037195c5828ee/README.md) |

## Verdict

With SSE4.1/AVX2 target features enabled it parses u64 1.7x faster than str::parse for one digit and 2.5x-4.3x faster for 8 to 20 digits. Without those flags, the default for most builds, it falls back to a scalar path that has no published numbers, and the old 7x figure was against Rust 1.60's std.

**Why tier A:** Public criterion benchmark in the repository with lto = "fat" and codegen-units = 1; rustc nightly, the target-feature setting, OS and CPU are stated, and the raw criterion reports are published.

## Use it when

- Parsing many integers from byte buffers (CSV, logs, network protocols) in a build that sets target-cpu or the SSE4.1/AVX2 target features
- Inputs are long (8 or more digits), where the gap is 2.5x or more

## Skip it when

- Your build cannot enable SIMD target features: the scalar fallback has no published numbers
- Numbers are mostly one or two digits, where the gain is under 2x and std is a few nanoseconds anyway

## How it is fast

Loads up to 16 or 32 digit bytes into a vector register, validates them all at once with a compare and movemask, and combines them with multiply-add instructions (pmaddubsw, pmaddwd) instead of a per-digit loop, so long numbers cost about the same as short ones.

## What it costs

- Uses unsafe SIMD intrinsics
- API is generic over const flags (sign handling, zero skipping) rather than a drop-in FromStr
- Speed depends on compile-time target features, which can make binaries non-portable to older CPUs

## Problems with the evidence

- The SIMD numbers need target features set at compile time; the project's .cargo/config.toml sets them only inside the repository
- The README's "7 times faster" figure is from v0.1.x on Rust 1.60; the current run shows up to 4.3x
- Current results are published only as charts in the README; the numbers here come from the criterion reports in the separate atoi_simd_benchmark repository
- One Windows desktop CPU; each iteration parses two strings

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-05</summary>

> SIMD (fast) parsing is supported on x86_64 (SSE4.1, AVX2) and on ARM64 (aarch64, Neon), but this library works even if you don't have a SIMD supported cpu (and it will be still faster than str::parse).
>
> — [github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c003719…](https://github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c0037195c5828ee/README.md)

> To enable SIMD it needs the `target-feature` or `target-cpu` flags set, or it will fallback to non-SIMD functions.
>
> — [github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c003719…](https://github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c0037195c5828ee/README.md)

> <b>Rust 1.97.0-nightly (67bcaa9c4 2026-05-01)</b>, Windows 10, Intel i7 9700K, "target-feature" set
>
> — [github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c003719…](https://github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c0037195c5828ee/README.md)

> -   `RUSTFLAGS="-C target-feature=+sse2,+sse3,+sse4.1,+ssse3,+avx,+avx2"` for x86_64;
>
> — [github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c003719…](https://github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c0037195c5828ee/README.md)

> -   It's around <b>7 times faster than the standard parse</b> (for long string, Rust 1.60)
>
> — [github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c003719…](https://github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c0037195c5828ee/README.md)

> lto = "fat"
>
> — [github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c003719…](https://github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c0037195c5828ee/bench/Cargo.toml)

> codegen-units = 1
>
> — [github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c003719…](https://github.com/RoDmitry/atoi_simd/blob/371254337d1815250cc0e1180c0037195c5828ee/bench/Cargo.toml)

> atoi_simd 64/parse u64/1 - Criterion.rs
>
> — [github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57d…](https://github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57dfc438fd7994d603309/atoi_simd%2064/parse%20u64/1/report/index.html)

> Mean 3.2563 ns 3.2594 ns 3.2619 ns
>
> — [github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57d…](https://github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57dfc438fd7994d603309/atoi_simd%2064/parse%20u64/1/report/index.html)

> Mean 5.6539 ns 5.6543 ns 5.6550 ns
>
> — [github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57d…](https://github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57dfc438fd7994d603309/std%2064/str%20u64/1/report/index.html)

> atoi_simd 64/parse u64/8 - Criterion.rs
>
> — [github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57d…](https://github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57dfc438fd7994d603309/atoi_simd%2064/parse%20u64/8/report/index.html)

> Mean 5.3617 ns 5.3750 ns 5.3897 ns
>
> — [github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57d…](https://github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57dfc438fd7994d603309/atoi_simd%2064/parse%20u64/8/report/index.html)

> Mean 13.161 ns 13.182 ns 13.204 ns
>
> — [github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57d…](https://github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57dfc438fd7994d603309/std%2064/str%20u64/8/report/index.html)

> atoi_simd 64/parse u64/16 - Criterion.rs
>
> — [github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57d…](https://github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57dfc438fd7994d603309/atoi_simd%2064/parse%20u64/16/report/index.html)

> Mean 5.2208 ns 5.2212 ns 5.2217 ns
>
> — [github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57d…](https://github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57dfc438fd7994d603309/atoi_simd%2064/parse%20u64/16/report/index.html)

> Mean 22.349 ns 22.381 ns 22.411 ns
>
> — [github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57d…](https://github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57dfc438fd7994d603309/std%2064/str%20u64/16/report/index.html)

> atoi_simd 64/parse u64/20 - Criterion.rs
>
> — [github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57d…](https://github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57dfc438fd7994d603309/atoi_simd%2064/parse%20u64/20/report/index.html)

> Mean 9.4432 ns 9.4722 ns 9.5057 ns
>
> — [github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57d…](https://github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57dfc438fd7994d603309/atoi_simd%2064/parse%20u64/20/report/index.html)

> Mean 33.234 ns 33.235 ns 33.237 ns
>
> — [github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57d…](https://github.com/RoDmitry/atoi_simd_benchmark/blob/06a1df95dec49c52adc57dfc438fd7994d603309/std%2064/str%20u64/20/report/index.html)

</details>

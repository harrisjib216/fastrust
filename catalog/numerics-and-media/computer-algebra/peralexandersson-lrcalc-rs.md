# lrcalc-rs (Littlewood-Richardson calculator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer algebra](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with a C ABI shim matching liblrcalc)` · `GPL-3.0-or-later` · 🟢 active

> Drop-in Rust lrcalc replacement that runs at parity with Buch's C library on ordinary LR coefficients and wins only on new Kostka and stretched-coefficient algorithms.

| | |
|---|---|
| **Beats** | Anders Buch's lrcalc C library (liblrcalc, upstream commit 8705a16 of 2025-04-16), as called directly or through Sage |
| **Claimed result** | Rust/C total wall time: 24 mixed LR coefficients 16.504 ms vs 16.673 ms (0.990x); wide suite 1.597 s vs 1.515 s (1.054x); large three-part 133.948 us vs 121.938 us (1.098x); Sage wrapper geometric mean 0.965x. Algorithm-change rows: direct Kostka DP 557.181 us vs LR-translation path 1.400 s; 15 stretched Kostka counts 4.075 ms (hybrid) vs 3.678 s (GT-chain LR) |
| **Workload** | Littlewood-Richardson coefficient evaluation through the liblrcalc C ABI (mixed, two-row wide and stretched three-part suites, thousands of repetitions), plus Kostka-number and stretched-coefficient paths |
| **Metric** | Total wall time per suite, and Rust/C ratio |
| **Toolchain** | cargo run --release (profile: opt-level 3, fat LTO, codegen-units 1) |
| **Measured** | 2026 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Builds liblrcalc.so/.a, the lrcalc and schubmult CLIs and C headers; usable as a drop-in for C callers and Sage |
| **Install** | git clone https://github.com/PerAlexandersson/lrcalc-rs && cargo build --release |
| **Links** | [repository](https://github.com/PerAlexandersson/lrcalc-rs) · [documentation](https://arxiv.org/abs/2605.22378) · [benchmark](https://github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d69517b7a473303be/notes/LRCOEF_BENCHMARK_REPORT.md) |

## Verdict

Against upstream C on ordinary Littlewood-Richardson coefficients the Rust library is at parity, not faster: 16.504 ms vs 16.673 ms on the 24-case mixed suite (0.990x), 1.597 s vs 1.515 s on the wide suite (1.054x, slower) and 133.948 us vs 121.938 us on large three-part cases (1.098x, slower), with a 0.965x geometric mean through Sage. The large wins in the README's table come from different algorithms: the Kostka rows (557.181 us vs 1.400 s, 4.075 ms vs 3.678 s) compare the Rust direct DP with Rust's own LR-translation and GT-chain paths according to the benchmark report, and the stretched rows use h*-polynomial interpolation where upstream hit a 5 s cap.

**Why tier C:** First-party; benchmark binaries, scripts and a generated report with git revision and upstream commit are public, results are checked against upstream before timing, but no hardware or rustc version is stated.

## Use it when

- You compute Kostka numbers or many stretches of the same LR coefficient
- You want a memory-safe drop-in for liblrcalc under existing C or Sage callers

## Skip it when

- You only need ordinary LR coefficients and upstream lrcalc already works: the speed is the same
- GPL-3.0 licensing is a problem for your project

## How it is fast

For ordinary coefficients it runs the same LR-tableau enumeration as upstream, so speed is about equal. The large gains come from new routes: Kostka numbers computed by a direct dynamic program instead of translating them into LR coefficients, and stretched coefficients evaluated from a cached h*-polynomial built once by interpolation.

## What it costs

- GPL-3.0-or-later
- Not on crates.io; built from source

## Problems with the evidence

- The README table labels the Kostka rows' comparison column as the lrcalc baseline, but the benchmark report shows those rows compare Rust algorithms against Rust's own LR paths
- No hardware or rustc version stated
- First-party benchmark

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | 24 listed LR coefficients, including `c^(7,6,5,4,3,2,1)_(4,4,3,2,1),(5,4,3,2) = 56` | `16.504ms` | `16.673ms` | `0.990x` |
>
> — [github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d…](https://github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d69517b7a473303be/README.md)

> | `K_(7,4,3,1),(1,1,1,1,1,1,1,1,1,1,1,1,1,1,1) = 135135` | `557.181us` direct Kostka DP | `1.400s` LR-translation path | `<0.001x` |
>
> — [github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d…](https://github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d69517b7a473303be/README.md)

> | 15 stretched Kostka-as-LR full/interior counts listed in the report | `4.075ms` hybrid LR | `3.678s` GT-chain LR | `0.001x` |
>
> — [github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d…](https://github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d69517b7a473303be/README.md)

> | Sage wrapper, 11 listed operations | geometric mean `0.965x` Rust/Sage-C | Sage's packaged `liblrcalc` | `0.965x` |
>
> — [github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d…](https://github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d69517b7a473303be/README.md)

> `8705a16e1575351684ed692f88552f97da3724f4` from `2025-04-16`.
>
> — [github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d…](https://github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d69517b7a473303be/README.md)

> The non-FFI sections compare Rust algorithm choices directly.
>
> — [github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d…](https://github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d69517b7a473303be/notes/LRCOEF_BENCHMARK_REPORT.md)

> | Total wall time | `1.597s` | `1.515s` | `1.054x` |
>
> — [github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d…](https://github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d69517b7a473303be/notes/LRCOEF_BENCHMARK_REPORT.md)

> | Total wall time | `133.948us` | `121.938us` | `1.098x` |
>
> — [github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d…](https://github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d69517b7a473303be/notes/LRCOEF_BENCHMARK_REPORT.md)

> | Metric | Direct Kostka DP | LR-translation path | Direct/LR |
>
> — [github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d…](https://github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d69517b7a473303be/notes/LRCOEF_BENCHMARK_REPORT.md)

> | Upstream direct cap | `5s` |
>
> — [github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d…](https://github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d69517b7a473303be/notes/LRCOEF_BENCHMARK_REPORT.md)

> opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d…](https://github.com/PerAlexandersson/lrcalc-rs/blob/ec64e50e37c17f083b6b8c3d69517b7a473303be/Cargo.toml)

</details>

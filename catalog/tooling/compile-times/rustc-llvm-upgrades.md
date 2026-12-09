# LLVM major-version updates in rustc (LLVM 15 to 23, Rust 1.65 to 1.99)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Ships with Rust · `C++` · 🟢 active

> Each LLVM major update in rustc has trimmed about 1-3% of compile-time instructions on average, so staying on a current stable toolchain is a free compile-time win.

| | |
|---|---|
| **Beats** | The same rustc built against the previous LLVM major version (the stable release before each update) |
| **Claimed result** | Mean instruction-count change across rustc-perf primary benchmarks when rustc moved to each LLVM version: LLVM 15 -0.9% (140 benchmarks, bootstrap time ~4% better), LLVM 16 +0.2% (range -2.9% to 3.6%), LLVM 17 -2.2% (range -5.6% to -0.8%), LLVM 18 -2.4% (up to -14.1%), LLVM 19 -2.9% (up to -15.8%), LLVM 20 -1.1% (up to -4.2%, one regression of 35.1%), LLVM 21 -1.3% (up to -23.1%), LLVM 22 -0.6% (up to -2.8%, cycle counts slightly worse), LLVM 23 -2.4% (up to -16.8%), with -6.9% run time on the raytracer benchmark, 7.7% shorter bootstrap and 0.2% smaller binaries. |
| **Workload** | rustc-perf's compile-time suite: primary benchmarks are popular real-world crates built in check, debug, opt and doc profiles, with full, incremental and patched-incremental scenarios; each LLVM update PR's merge compared with its parent commit, plus rustc's own bootstrap time and the runtime benchmark suite for LLVM 23. |
| **Metric** | instructions:u per compilation (lower is better); bootstrap wall time; runtime benchmark time |
| **OS** | Linux (x86_64) |
| **Toolchain** | x86_64-unknown-linux-gnu nightly rustc at each LLVM update's merge commit vs its parent (PRs #99464, #109474, #114048, #120055, #127513, #135763, #143684, #150722, #158734) |
| **Measured** | 2026-08 |
| **Platforms** | All rustc hosts using the LLVM backend; the measurements are x86_64 Linux only |
| **Install** | rustup update: LLVM 23 has been in stable since Rust 1.99.0 (2026-10-01) |
| **Links** | [repository](https://github.com/rust-lang/rustc-perf) · [documentation](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md) · [benchmark](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-08-09.md) |

## Verdict

rustc-perf measured each LLVM update on its compile-time suite: eight of the nine updates from LLVM 15 to LLVM 23 lowered mean instruction counts across the primary benchmarks, by 0.6% (LLVM 22) to 2.9% (LLVM 19), and only LLVM 16 was a small net regression (+0.2%). Individual benchmarks still regress (up to 35.1% on one release-incremental case with LLVM 20), and the gains are in instructions, not always wall time. Staying on a current stable rustc collects them; LLVM 23 shipped in Rust 1.99.0.

**Why tier B:** The Rust compiler performance triage measured each update with the public rustc-perf suite on its benchmark server and published the summary tables; the reports state the metric (instructions:u) but not the hardware, and the project is measuring its own toolchain.

## Use it when

- You pin an old toolchain for no specific reason: moving to a current stable picks up several of these updates at once
- Release builds of large crates, where LLVM optimization is most of the compile time

## Skip it when

- A specific crate hits one of the regressions (each update slowed a handful of benchmarks, up to 35.1% in one LLVM 20 case); compare before and after on your own build
- You need a fixed toolchain for reproducibility or MSRV reasons; the gain per update is small

## How it is fast

rustc hands code generation to LLVM, and the official rustc binaries are themselves built with LLVM. A new LLVM release speeds up both sides: its optimization passes and code generator do less work on the IR rustc emits, and the compiler binary (rustc_driver and libLLVM) is compiled by the newer optimizer. Optimized and debug builds, where LLVM dominates, gain most; check builds gain mainly from the faster rustc binary.

## What it costs

- New LLVM versions occasionally bring codegen regressions or miscompilations in specific code, which the rustc release notes list as compatibility notes

## Problems with the evidence

- The triage tables count instructions, not wall time; for LLVM 22 the reviewers noted that cycle counts got slightly worse even as instructions fell
- Each table compares one merge with its parent on the rustc-perf benchmark server, whose hardware the reports do not state
- Gains are not additive by construction: other compiler changes between releases also move compile times, in both directions
- LLVM 17 also grew libLLVM.so by 50 MB

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> Update to LLVM 15 [#99464]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2022-08-16.md)

> | All ❌✅ (primary) | -0.9% | 7.5% | 140   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2022-08-16.md)

> For wall time metrics the improvement here looks particularly nice, with bootstrap times improved by ~4%
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2022-08-16.md)

> Upgrade to LLVM 16, again [#109474]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2023-03-28.md)

> | All ❌✅ (primary)                 | 0.2%  | [-2.9%, 3.6%]  | 113   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2023-03-28.md)

> Update to LLVM 17 [#114048]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2023-08-08.md)

> | All ❌✅ (primary)                 | -2.2% | [-5.6%, -0.8%]  | 173   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2023-08-08.md)

> Unfortunately it also regresses artifact sizes for libLLVM.so by 50MB.
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2023-08-08.md)

> Update to LLVM 18 [#120055]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2024-02-20.md)

> | All ❌✅ (primary)                 | -2.4% | [-14.1%, -0.5%] | 233   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2024-02-20.md)

> Update to LLVM 19 [#127513]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2024-08-06.md)

> | All ❌✅ (primary)                 | -2.9% | [-15.8%, 3.6%]  | 185   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2024-08-06.md)

> Update to LLVM 20 [#135763]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2025-02-18.md)

> | All ❌✅ (primary)                 | -1.1% | [-4.2%, 35.1%] | 259   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2025-02-18.md)

> The single large regression was on a release (optimized) incremental build, which is not a configuration used much in practice.
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2025-02-18.md)

> Update to LLVM 21 [#143684]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2025/2025-08-12.md)

> | All ❌✅ (primary)                 | -1.3% | [-23.1%, 0.9%]  | 221   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2025/2025-08-12.md)

> Update to LLVM 22 [#150722]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-02-02.md)

> | All ❌✅ (primary)                 | -0.6% | [-2.8%, 7.4%]   | 241   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-02-02.md)

> As @nnethercote notes, the cycle counts are a little red
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-02-02.md)

> Update to LLVM 23 [#158734]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-08-09.md)

> | All ❌✅ (primary)                 | -2.4% | [-16.8%, 0.7%]  | 222   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-08-09.md)

> it also seriously improves run-time performance (-6.9% on the raytracer benchmark), it reduces bootstrap time by 7.7%, and reduces binary size by 0.2%.
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-08-09.md)

> Version 1.99.0 (2026-10-01)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> - [Update to LLVM 23](https://github.com/rust-lang/rust/pull/158734)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> - [Update to LLVM 15](https://github.com/rust-lang/rust/pull/99464/)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

</details>

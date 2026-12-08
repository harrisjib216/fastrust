# MIR inlining in optimized builds (Rust 1.65)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Ships with Rust · `Rust` · 🟢 active

> Since Rust 1.65, rustc inlines small functions in MIR before handing code to LLVM, making optimized builds of real-world crates 3-10% faster to compile.

| | |
|---|---|
| **Beats** | rustc before Rust 1.65, which left all inlining in optimized builds to the LLVM backend |
| **Claimed result** | 3-10% improvement in compile times for real-world crates; up to 10% on rustc-perf primary benchmarks and 8.8% less rustc bootstrap time; with the Cranelift backend, a compiled rustc builds the standard library in 8 min instead of 22 min |
| **Workload** | rustc-perf benchmark suite (real-world crates, optimized builds) and bootstrapping rustc, before and after enabling the MIR inliner; runtime of a Cranelift-compiled rustc building the standard library |
| **Metric** | build time |
| **Toolchain** | rustc nightly of mid-2022 with and without the MIR inliner; applies to -C opt-level=2 or 3 without incremental compilation (the release profile) |
| **Measured** | 2022-07 |
| **Platforms** | All targets |
| **Install** | Built into rustc since Rust 1.65; runs automatically in release builds (opt-level 2 or 3, incremental off) |
| **Links** | [documentation](https://blog.rust-lang.org/2022/11/03/Rust-1.65.0/) · [benchmark](https://nnethercote.github.io/2022/07/20/how-to-speed-up-the-rust-compiler-in-july-2022.html) |

## Verdict

The Rust 1.65 release notes give a 3-10% compile-time improvement for real-world crates, and a compiler team member's progress report has gains of up to 10% on rustc-perf's primary benchmarks and 8.8% off rustc's own bootstrap, with a few crates getting slower. It has been on by default for optimized, non-incremental builds since Rust 1.65.0 (2022-11-03), so current toolchains already have it.

**Why tier B:** The rust-lang project measuring its own change on the rustc-perf suite; the release notes link the perf comparison, but the posts quote only a summary range.

## Use it when

- Always on for release builds; nothing to enable
- Cranelift-compiled code, whose run time benefits from inlining the Cranelift backend doesn't do itself

## Skip it when

- Debug builds and incremental builds: the inliner skips them, so they see no change

## How it is fast

MIR is rustc's own intermediate representation, before generic functions are copied for each type they are used with. Inlining small functions there does the work once per generic function instead of once per copy, and hands LLVM less and simpler IR, so LLVM spends less time on call overhead it would otherwise inline itself. Backends with weaker inliners, such as Cranelift, also get faster generated code.

## What it costs

- Some crates compile slower: the progress report calls the effect mostly, not uniformly, positive
- None to configure for users; nightly's -Zinline-mir flag can turn it off or force it on

## Problems with the evidence

- The 3-10% range is a summary; the per-benchmark results are on a linked perf.rust-lang.org comparison, and the progress report says the change was mostly, not uniformly, for the better
- The linked perf comparison reports instruction counts (stat=instructions:u), which track wall time but are not the same thing
- Measured in 2022; rustc has changed a lot since, so the size of the gain on today's compiler is not re-measured

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-05</summary>

> MIR inlining is now enabled for optimized compilations. This provides a 3-10% improvement in compiletimes for real world crates.
>
> — [blog.rust-lang.org/2022/11/03/Rust-1.65.0/](https://blog.rust-lang.org/2022/11/03/Rust-1.65.0/)

> This change affected compile times for many crates, mostly for the better, with improvements of up to 10% for primary benchmarks. It cut rustc bootstrap time by 8.8%.
>
> — [nnethercote.github.io/2022/07/20/how-to-speed-up-the-rust-compiler-…](https://nnethercote.github.io/2022/07/20/how-to-speed-up-the-rust-compiler-in-july-2022.html)

> For example rustc compiled using cg_clif now builds the standard library in 8 min instead of 22 min.
>
> — [nnethercote.github.io/2022/07/20/how-to-speed-up-the-rust-compiler-…](https://nnethercote.github.io/2022/07/20/how-to-speed-up-the-rust-compiler-in-july-2022.html)

> Enable MIR inlining for optimized compilations](https://github.com/rust-lang/rust/pull/91743) This provides a 3-10% improvement in compiletimes for real world crates. See [perf results](https://perf.rust-lang.org/compare.html?start=aedf78e56b2279cc869962feac5153b6ba7001ed&end=0075bb4fad68e64b6d1be06bf2db366c30bc75e1&stat=instructions:u).
>
> — [github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e8…](https://github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e80f2f/RELEASES.md)

> // Only inline for `-Copt-level >= 2`, and don't inline // in incremental mode to increase incremental effectiveness.
>
> — [github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e8…](https://github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e80f2f/compiler/rustc_mir_transform/src/inline.rs)

</details>

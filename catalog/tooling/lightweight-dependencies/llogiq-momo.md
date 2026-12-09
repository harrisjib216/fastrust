# momo (de-monomorphizing proc macro, run on watt)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Lightweight dependencies for faster builds](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (proc macro shipped as precompiled WebAssembly, run by watt)` · `Apache-2.0` · 🟢 active

> Proc macro that splits generic functions into a thin generic shell and a non-generic body; shipped on watt, which halved its clean build time in a tiny 2019 test.

| | |
|---|---|
| **Beats** | The same momo macro built as an ordinary proc macro on syn and quote, compiled from source |
| **Claimed result** | Clean build of momo's check example (time cargo run --example check), wall time: debug 10,714s with syn vs 5,786s with watt, release 18,081s vs 6,510s (the page writes decimals with commas); with the wasm blob stripped and optimized, 1,998s debug and 0,597s release |
| **Workload** | Clean compile and run of momo's small check example, with and without --release |
| **Metric** | build time (wall clock, real) |
| **Measured** | 2019-10 |
| **Last commit** | 2026-06-28 |
| **Platforms** | Any host that can build watt |
| **Install** | cargo add momo |
| **Links** | [repository](https://github.com/llogiq/momo) · [documentation](https://docs.rs/momo) · [benchmark](https://llogiq.github.io/2019/10/28/momo-fast.html) |

## Verdict

Switching momo from syn to a precompiled watt WebAssembly macro cut a clean build of its small example from 10.7 s to 5.8 s (debug) and from 18.1 s to 6.5 s (release), and to about 2 s and 0.6 s once the wasm blob was stripped and optimized. That measures a project whose only proc macro is momo; almost every real project already compiles syn for serde_derive, thiserror or tokio-macros, so the syn cost momo avoids is paid anyway and watt's runtime is added on top. The author also expected the effect to shrink with more dependencies.

**Why tier C:** First-party; the command (time cargo run --example check, clean build) is given, but not the machine or rustc version, and each cell is one run.

## Use it when

- Your dependency tree has no other syn-based proc macros and clean build time matters
- You want to cut monomorphization bloat in generic library functions without writing the inner-function split by hand

## Skip it when

- You already depend on serde_derive, thiserror, tokio-macros or another syn-based macro: syn is compiled anyway
- You need to debug or modify the macro without rebuilding the wasm blob on nightly

## How it is fast

The macro is compiled once to WebAssembly and executed at build time by dtolnay's watt interpreter, so downstream builds compile watt instead of syn, quote and proc-macro2. Separately, the macro itself reduces monomorphized code by moving everything except the Into/AsRef/AsMut conversion into a non-generic inner function.

## What it costs

- watt interprets the macro, so expansion itself is slower than a native proc macro
- Changing the macro means rebuilding the wasm blob with a nightly toolchain

## Problems with the evidence

- Numbers use decimal commas and come from one run per cell on an unstated machine in October 2019
- Measured on a tiny example where syn's compile time dominates

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> The following table shows the output of time cargo run --example check (with or without --release) measuring a clean compile:
>
> — [llogiq.github.io/2019/10/28/momo-fast.html](https://llogiq.github.io/2019/10/28/momo-fast.html)

> profile debug+syn release+syn debug+watt release+watt real 10,714s 18,081s 5,786s 6,510s
>
> — [llogiq.github.io/2019/10/28/momo-fast.html](https://llogiq.github.io/2019/10/28/momo-fast.html)

> So this roughly halves the compile time, though the effect might be less pronounced if you have more dependencies (because of parallelism wins) or use momo more than I do in the example.
>
> — [llogiq.github.io/2019/10/28/momo-fast.html](https://llogiq.github.io/2019/10/28/momo-fast.html)

> profile debug+watt release+watt real 1,998s 0,597s
>
> — [llogiq.github.io/2019/10/28/momo-fast.html](https://llogiq.github.io/2019/10/28/momo-fast.html)

> This new updated version uses D. Tolnay's [watt] runtime to speed up the compile time, which was negatively affected with proc macro baggage.
>
> — [github.com/llogiq/momo/blob/b98390d8239390d6a38c989cc825c59a84ccaf0…](https://github.com/llogiq/momo/blob/b98390d8239390d6a38c989cc825c59a84ccaf0d/README.md)

> watt = "0.5"
>
> — [github.com/llogiq/momo/blob/b98390d8239390d6a38c989cc825c59a84ccaf0…](https://github.com/llogiq/momo/blob/b98390d8239390d6a38c989cc825c59a84ccaf0d/Cargo.toml)

</details>

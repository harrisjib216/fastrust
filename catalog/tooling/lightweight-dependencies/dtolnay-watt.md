# watt (proc macros precompiled to WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Lightweight dependencies for faster builds](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Runtime for proc macros shipped as precompiled WebAssembly, so users skip compiling the macro and syn; one independent 2019 test cut a small clean build about 2-3x.

| | |
|---|---|
| **Beats** | A natively compiled proc macro that every downstream build compiles from source along with syn, quote and proc-macro2 |
| **Claimed result** | Downstream users compile a shared Wasm runtime (~3 seconds) plus a shim per macro crate (~0.3 seconds) instead of the 20+ seconds it can take to compile complex procedural macros and their dependencies |
| **Workload** | Not stated; an estimate of the compile cost of a macro crate such as serde_derive with its dependencies against the Watt runtime plus a shim. |
| **Metric** | build time |
| **Last commit** | 2026-07-18 |
| **Platforms** | Any host; the macro is compiled to wasm32-unknown-unknown ahead of time |
| **Install** | Macro authors build the macro for wasm32-unknown-unknown with a patched proc-macro2, then publish a shim crate that depends on watt = "0.5" and embeds the .wasm file |
| **Links** | [repository](https://github.com/dtolnay/watt) · [documentation](https://docs.rs/watt) · [benchmark](https://github.com/dtolnay/watt/blob/8f16788f649efcfb6c1995d5c7357e2504d426fb/README.md) |

## Verdict

The README's figures are round estimates, not a benchmark: about 3 seconds for the shared Wasm runtime and 0.3 seconds per macro shim against 20+ seconds for complex macros and their dependencies. Expansion runs in an unoptimized interpreter that the author says may be slower than a native macro, and few macro crates ship this way.

**Why tier B:** The README's figures are first-party approximations with no hardware, toolchain or workload, but an independent user (llogiq, porting his momo macro to watt) measured clean-build times with and without watt and published the timings.

## Use it when

- You publish a heavy proc macro and its compile time dominates your users' clean builds
- You want a sandboxed, deterministic macro: the Wasm module can only consume and produce tokens

## Skip it when

- Macros invoked many times on large inputs: the interpreter is unoptimized and expansion may be slower than native
- Users who need to audit or rebuild the macro from source: there is no standard tooling for reproducible .wasm builds
- Trees where syn is compiled anyway for other macros

## How it is fast

The macro author compiles the macro, syn and its other dependencies to a .wasm file once, in release mode. Downstream builds compile only Watt's small dependency-free interpreter, shared by every Watt macro, and a thin shim per macro that feeds tokens into the interpreter, so the macro's own dependency tree drops out of every user's build.

## What it costs

- Users run a binary blob instead of source they can read
- Building the .wasm needs a hacky patched proc-macro2 and extra steps
- Expansion runs in an interpreter compiled in the user's debug profile

## Problems with the evidence

- No first-party measured benchmark: the 3, 0.3 and 20+ second figures are approximations in the README
- serde_derive briefly shipped a precompiled native binary in 2023 (with a proc-macro2 protocol adapted from watt) and dropped it within weeks after objections to shipping binaries in crates; rustc and Cargo still have no built-in support for Wasm proc macros
- The last release, 0.5.0, is from September 2023
- Independently, Andre Bogus (llogiq) moved his momo proc macro onto watt in October 2019 and timed a clean build of a small example whose compile time is dominated by syn or watt: 10.714 s debug and 18.081 s release with syn against 5.786 s and 6.510 s with watt, and 1.998 s and 0.597 s once the Wasm blob was stripped and run through wasm-opt -Os (about 1.9x to 2.8x, and 5.4x to 30x, derived from page data); he notes the effect may be smaller in projects with more dependencies, where compilation runs in parallel, or with heavier use of the macro.

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-10</summary>

> By compiling macros ahead-of-time to Wasm, we   save all downstream users of the macro from having to compile the macro logic   or its dependencies themselves.
>
> — [github.com/dtolnay/watt/blob/8f16788f649efcfb6c1995d5c7357e2504d426…](https://github.com/dtolnay/watt/blob/8f16788f649efcfb6c1995d5c7357e2504d426fb/README.md)

> Instead, what they compile is a small self-contained Wasm runtime (~3 seconds,   shared by all macros) and a tiny proc macro shim for each macro crate to hand   off Wasm bytecode into the Watt runtime (~0.3 seconds per proc-macro crate you   depend on). This is much less than the 20+ seconds it can take to compile   complex procedural macros and their dependencies.
>
> — [github.com/dtolnay/watt/blob/8f16788f649efcfb6c1995d5c7357e2504d426…](https://github.com/dtolnay/watt/blob/8f16788f649efcfb6c1995d5c7357e2504d426fb/README.md)

> Watt compiles pretty fast, but so far I have not put any   effort toward optimizing the runtime. That means macro expansion can   potentially take longer than with a natively compiled proc macro.
>
> — [github.com/dtolnay/watt/blob/8f16788f649efcfb6c1995d5c7357e2504d426…](https://github.com/dtolnay/watt/blob/8f16788f649efcfb6c1995d5c7357e2504d426fb/README.md)

> Ideally this would all be more straightforward, including easy tooling for   doing reproducible builds of the Wasm artifact for confirming that it was   indeed compiled from the publicly available sources.
>
> — [github.com/dtolnay/watt/blob/8f16788f649efcfb6c1995d5c7357e2504d426…](https://github.com/dtolnay/watt/blob/8f16788f649efcfb6c1995d5c7357e2504d426fb/README.md)

> To measure this, I have my check example which is quite small, so the compile time is dominated by compiling either syn or watt.
>
> — [llogiq.github.io/2019/10/28/momo-fast.html](https://llogiq.github.io/2019/10/28/momo-fast.html)

> profile debug+syn release+syn debug+watt release+watt real 10,714s 18,081s 5,786s 6,510s
>
> — [llogiq.github.io/2019/10/28/momo-fast.html](https://llogiq.github.io/2019/10/28/momo-fast.html)

> So this roughly halves the compile time, though the effect might be less pronounced if you have more dependencies (because of parallelism wins) or use momo more than I do in the example.
>
> — [llogiq.github.io/2019/10/28/momo-fast.html](https://llogiq.github.io/2019/10/28/momo-fast.html)

> Furthermore, through the use of wasm-strip I was able to reduce it to 760K, and using wasm-opt -Os brought it down to 670K. This also massively reduced compile time, even more so with --release
>
> — [llogiq.github.io/2019/10/28/momo-fast.html](https://llogiq.github.io/2019/10/28/momo-fast.html)

> profile debug+watt release+watt real 1,998s 0,597s
>
> — [llogiq.github.io/2019/10/28/momo-fast.html](https://llogiq.github.io/2019/10/28/momo-fast.html)

</details>

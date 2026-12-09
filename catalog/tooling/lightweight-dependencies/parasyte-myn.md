# myn (minimal proc-macro parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Lightweight dependencies for faster builds](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Tiny parser for #[derive] macros on structs and enums; a derive built on it compiles cold about 3.3x faster than the same derive on syn.

| | |
|---|---|
| **Beats** | syn 2 (with quote and proc-macro2) as the parser behind a #[derive] macro |
| **Claimed result** | Building the parser crate alone, Ryzen 9 5900X: full debug 331.1 ms vs 2.933 s for syn (8.9x), incremental debug 232.8 ms vs 786.5 ms. Building an app with the onlyargs derive: full debug 859.7 ms with myn vs 2.866 s with syn (3.3x), incremental debug 524.7 ms vs 611.3 ms (1.17x); on an i7-7920HQ laptop 2.008 s vs 6.931 s full (3.5x) and 969.0 ms vs 1.080 s incremental (1.11x) (ratios derived from page data) |
| **Workload** | hyperfine (one warm-up) timing cargo build after cargo clean (full) or after touching a source file (incremental), for the parser crate on its own and for a small app whose #[derive] macro (onlyargs_derive) was written once on myn and once on syn 2.0.12. |
| **Metric** | build time |
| **Hardware** | AMD Ryzen 9 5900X (32 GB DDR4); Intel Core i7-7920HQ laptop (16 GB LPDDR3) |
| **OS** | Windows 11 Home 22H2; macOS 13.2.1 |
| **Toolchain** | rustc 1.70.0-nightly (2023-03-29 and 2023-04-01); rust-lld on Windows, zld on macOS; debug and release profiles |
| **Measured** | 2023-04 |
| **Last commit** | 2024-05-29 |
| **Platforms** | Any host that builds proc macros |
| **Install** | cargo add myn (in the proc-macro crate, in place of syn and quote) |
| **Links** | [repository](https://github.com/parasyte/myn) · [documentation](https://docs.rs/myn) · [benchmark](https://github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730fd/benchmarks.md) |

## Verdict

The author's hyperfine runs show the parser crate building in 331.1 ms against 2.933 s for syn, and an application using a myn-based derive building cold in 859.7 ms against 2.866 s. The gain is in clean builds: once the parser is compiled, an incremental rebuild is only 1.11x-1.17x faster.

**Why tier A:** First-party, but with pinned commits of both parsers and of the derive crate in each variant, hyperfine settings, rustc nightly versions, linkers, OS and CPUs stated for two machines.

## Use it when

- Writing a #[derive] macro on structs or enums and you want it to add almost nothing to downstream clean builds
- Your dependency tree would otherwise not contain syn at all

## Skip it when

- syn is already in your build through serde_derive, clap_derive, thiserror or similar: removing it from one macro saves little
- Attribute or function-like macros that need to parse expressions, items or arbitrary Rust: out of scope for myn
- Incremental rebuilds are what you wait on: the gain there was 1.11x-1.17x

## How it is fast

myn parses only the subset of Rust a derive needs (struct and enum declarations, attributes, generics) and works directly on proc_macro token streams, without syn's full Rust grammar, its AST types, or the proc-macro2 and quote crates. Less code to compile means a shorter critical path in clean builds.

## What it costs

- Supports only what a derive on structs and enums needs
- Less polished error messages and spans than syn
- Small user base (about 38,000 crates.io downloads)

## Problems with the evidence

- First-party benchmarks from April 2023 on syn 2.0.12 and a 1.70 nightly; syn and rustc have changed since
- The parser-alone comparison counts all of syn's build, including features a small derive would not enable
- No commits since May 2024

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> Write `#[derive]` macros with extremely fast compile times. See benchmarks.
>
> — [github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730…](https://github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730fd/README.md)

> `myn` exists to support a very small subset of the entire Rust language syntax. Just enough to implement `#[derive]` macros on `struct`s and `enum`s, and that's about it.
>
> — [github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730…](https://github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730fd/README.md)

> | `myn` | **331.1 ms ±   5.1 ms** | **334.9 ms ±   9.9 ms** | **232.8 ms ± 10.8 ms** | **301.8 ms ±   8.5 ms** |
>
> — [github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730…](https://github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730fd/benchmarks.md)

> | `syn` |   2.933 s  ± 0.013 s    |   3.063 s  ± 0.018 s    |   786.5 ms ± 10.3 ms   |   2.388 s  ± 0.022 s    |
>
> — [github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730…](https://github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730fd/benchmarks.md)

> | `myn` | **859.7 ms ±  36.1 ms** | **785.1 ms ±   8.3 ms** | **524.7 ms ±  6.1 ms** | **614.9 ms ± 5.3 ms** |
>
> — [github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730…](https://github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730fd/benchmarks.md)

> | `syn` |   2.866 s  ± 0.009 s    |   2.907 s  ± 0.012 s    |   611.3 ms ± 11.1 ms   |   722.4 ms ± 5.8 ms   |
>
> — [github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730…](https://github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730fd/benchmarks.md)

> | `myn` | **2.008 s ± 0.032 s** | **1.982 s ± 0.069 s** | **969.0 ms ±  41.5 ms** | **1.258 s ± 0.012 s** |
>
> — [github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730…](https://github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730fd/benchmarks.md)

> | `syn` |   6.931 s ± 0.150 s   |   6.935 s ± 0.088 s   |   1.080 s  ± 0.030 s    |   1.486 s ± 0.027 s   |
>
> — [github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730…](https://github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730fd/benchmarks.md)

> This compares build times between an application using a `#[derive]` macro built on `myn` and `syn`-family crates. The incremental builds in this setup do not rebuild the dependencies (`myn`, `syn`, etc.) at all.
>
> — [github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730…](https://github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730fd/benchmarks.md)

> AMD Ryzen 9 5900X @ 3.70 GHz (32GB DDR4)
>
> — [github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730…](https://github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730fd/benchmarks.md)

> Intel Core i7-7920HQ CPU @ 3.10GHz (16GB LPDDR3)
>
> — [github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730…](https://github.com/parasyte/myn/blob/ba6980a9edd3c13cca6e1d643fae8c43fea730fd/benchmarks.md)

</details>

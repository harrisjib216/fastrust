# vue-tsc-rs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> Rust front end for Vue type checking that still runs tsc underneath; its '10-100x faster than vue-tsc' has no benchmark behind it.

| | |
|---|---|
| **Beats** | vue-tsc (Vue's official type checker, built on the TypeScript compiler) |
| **Claimed result** | Cold start ~15s vs ~1.5s; incremental ~5s vs ~0.5s; headline 10-100x |
| **Workload** | Type-check a 'medium-sized Vue project (100 components)' |
| **Metric** | wall time (seconds, approximate) |
| **Last commit** | 2026-01-06 |
| **Platforms** | Native CLI distributed through npm; needs a TypeScript install (tsc) or tsgo |
| **Install** | npm install -D vue-tsc-rs |
| **Links** | [repository](https://github.com/productdevbook/vue-tsc-rs) · [documentation](https://www.npmjs.com/package/vue-tsc-rs) · [benchmark](https://github.com/productdevbook/vue-tsc-rs/blob/924458532d2f6b53df76a4e1572030f0862a8cd3/README.md) |

## Verdict

'10-100x faster than vue-tsc' is backed by one table of rounded figures (~15s vs ~1.5s cold) for an unnamed 100-component project, with no harness, machine or versions. The type checking itself is not in Rust: the tool generates virtual TypeScript files and then runs tsc (or tsgo with a flag), so a 10x cold-start gain with the default tsc is not explained by the code.

**Why tier D:** Rounded, unsourced numbers; no benchmark code or project in the repository.

## Skip it when

- You need vue-tsc's exact diagnostics: this reimplements the SFC transform and remaps tsc output
- You need a measured speedup: none is published

## How it is fast

Parsing .vue files and generating virtual TypeScript runs in Rust with Rayon, then the TypeScript compiler does the checking. Only the SFC transform is faster; tsc's checking time is unchanged unless tsgo is used.

## What it costs

- Diagnostics depend on a separate SFC code generator rather than Volar's

## Problems with the evidence

- No benchmark code, project, hardware or vue-tsc version
- Type checking is delegated to tsc by default (tsgo behind --use-tsgo)

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | vue-tsc | ~15s | ~5s | | vue-tsc-rs | ~1.5s | ~0.5s |  *Benchmarked on a medium-sized Vue project (100 components)*
>
> — [github.com/productdevbook/vue-tsc-rs/blob/924458532d2f6b53df76a4e15…](https://github.com/productdevbook/vue-tsc-rs/blob/924458532d2f6b53df76a4e1572030f0862a8cd3/README.md)

> - **Fast**: 10-100x faster than vue-tsc thanks to Rust's performance
>
> — [github.com/productdevbook/vue-tsc-rs/blob/924458532d2f6b53df76a4e15…](https://github.com/productdevbook/vue-tsc-rs/blob/924458532d2f6b53df76a4e1572030f0862a8cd3/README.md)

> //! - Running the TypeScript compiler (tsc) or tsgo
>
> — [github.com/productdevbook/vue-tsc-rs/blob/924458532d2f6b53df76a4e15…](https://github.com/productdevbook/vue-tsc-rs/blob/924458532d2f6b53df76a4e1572030f0862a8cd3/crates/ts-runner/src/lib.rs)

> let mut cmd = Command::new(&tsc);
>
> — [github.com/productdevbook/vue-tsc-rs/blob/924458532d2f6b53df76a4e15…](https://github.com/productdevbook/vue-tsc-rs/blob/924458532d2f6b53df76a4e1572030f0862a8cd3/crates/ts-runner/src/runner.rs)

> /// Use tsgo instead of tsc     #[arg(long)]     pub use_tsgo: bool,
>
> — [github.com/productdevbook/vue-tsc-rs/blob/924458532d2f6b53df76a4e15…](https://github.com/productdevbook/vue-tsc-rs/blob/924458532d2f6b53df76a4e1572030f0862a8cd3/crates/vue-tsc-rs/src/cli.rs)

</details>

# sasso (SCSS compiler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust SCSS compiler byte-exact with dart-sass 1.104.1: 19-30x faster than the dart-sass CLI, about 6x faster than its native daemon.

| | |
|---|---|
| **Beats** | dart-sass, the reference Sass compiler: its JS CLI (what npx sass runs) and, as the fastest form, the native-VM daemon behind sass-embedded; grass, the existing Rust Sass compiler, as a second comparison |
| **Claimed result** | Cold single large file 11.7 ms vs dart-sass JS bin 354 ms; batch of 40 files 49.0 ms vs 916 ms ("19–30×" end-to-end); pure compile 9.8–10.4 ms vs 63.8 ms for the sass-embedded native-VM daemon (about 6×); one Linux entry point 4.3 ms vs 20.7 ms; vs grass ~2.3–2.9× |
| **Workload** | Compile SCSS to CSS: a 1-rule file (startup), one large generated file (~25k lines of CSS out), a batch of 40 medium files in one process, and in-process loops with startup removed. |
| **Metric** | wall time per compile (hyperfine, 12 runs after 3 warmups) |
| **Hardware** | arm64 macOS, 12 cores |
| **OS** | macOS 26.3.0 (arm64) |
| **Measured** | 2026-06-13 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Native CLI and library; wasm32 (npm package sasso) and a Node native addon |
| **Install** | cargo add sasso, or npm install sasso |
| **Links** | [repository](https://github.com/momiji-rs/sasso) · [documentation](https://docs.rs/sasso) · [benchmark](https://github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7da3987/bench/three_way.md) |

## Verdict

sasso beats every dart-sass form measured: 11.7 ms against 354 ms for the dart-sass JS CLI on one large file, and 49.0 ms against 916 ms for a 40-file batch. The 19-30x headline is against the dart2js CLI; against dart-sass's fastest native-VM daemon the project's own report gives about 6x on large files, and on one real Linux entry point the binary took 4.3 ms against 20.7 ms.

**Why tier C:** First-party, with a public hyperfine harness (bench/scripts/run_bench.sh) and a correctness diff, but hardware is only "arm64 macOS, 12 cores" and no rustc version is given.

## Use it when

- Builds that compile many stylesheets through npx sass or sass-embedded
- Compiling Sass where no Node or Dart toolchain is available

## Skip it when

- Your pipeline already keeps a warm sass-embedded daemon and large files dominate: the gap is about 6x, not 30x

## How it is fast

Native in-process compiler with no Dart VM or Node start-up, a scoped bump-arena allocator per compile, and reference-counted values so passing a list or map is a refcount bump rather than a copy.

## What it costs

- Tracks one dart-sass version (1.104.1); about 99% of sass-spec passes

## Problems with the evidence

- The 19-30x figures are against the dart-sass JS CLI; the native-VM daemon is about 6x slower on large files and faster than the JS library on small ones
- The native-VM and sass-embedded rows come from an earlier run of the report, kept as a historical snapshot
- One machine and one corpus

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> beating dart-sass by 19–30× end-to-end and leading `grass` (the incumbent Rust compiler) by ~2.3–2.9×:
>
> — [github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7d…](https://github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7da3987/README.md)

> | Cold single large file | **11.7 ms** | 26.5 ms | 354 ms | 710 ms |
>
> — [github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7d…](https://github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7da3987/README.md)

> | Batch (40 files, 1 process) | **49.0 ms** | 136 ms | 916 ms | — |
>
> — [github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7d…](https://github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7da3987/README.md)

> **4.3 ms** through the binary, against 20.7 ms for dart-sass.
>
> — [github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7d…](https://github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7da3987/README.md)

> | **sasso** (`--loop`) | **9.8–10.4** | **0.27** |
>
> — [github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7d…](https://github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7da3987/bench/three_way.md)

> | sass-embedded `initCompiler()` (native VM daemon) | 63.8 (6.1×) | 3.49 (13×) |
>
> — [github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7d…](https://github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7da3987/bench/three_way.md)

> ~6× against its fastest deployable form (native-VM daemon, large files); 10–24× against the forms most pipelines actually run
>
> — [github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7d…](https://github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7da3987/bench/three_way.md)

> | Machine | arm64 macOS, 12 cores |
>
> — [github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7d…](https://github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7da3987/bench/three_way.md)

> | OS | macOS 26.3.0 (arm64) |
>
> — [github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7d…](https://github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7da3987/bench/three_way.md)

> full run and are retained as a historical snapshot; the README's headline
>
> — [github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7d…](https://github.com/momiji-rs/sasso/blob/926faf136cc587c96b8c7dd7f5b21721a7da3987/bench/three_way.md)

</details>

# svgtrim (SVG optimizer, against svgo)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of svgo's default preset with byte-identical output; 5.5x-12x faster than svgo on large SVGs and about 4.7x faster per icon once Node start-up is taken out.

| | |
|---|---|
| **Beats** | svgo 4.1.0 (preset-default) on Node.js 24, the standard SVG optimizer in web build pipelines |
| **Claimed result** | hyperfine on a 4-core ubuntu-latest runner, svgtrim vs svgo 4.1.0: one 822 B icon 1.9 ms vs 214.7 ms (113x); 4.2 MB computer-laptop.svg 80.9 ms vs 998.0 ms (12.3x); 23.6 MB map 1.702 s vs 9.371 s (5.5x); 3472 icons, all cores 182.7 ms vs 2222.2 ms (12.2x), one thread 487.9 ms vs 2222.2 ms (4.6x); same icons in-process 374.0 ms vs 1740.3 ms (4.7x) |
| **Workload** | svgo's preset-default pipeline on files from svgo's own test suite, Oxygen icons, a Wikimedia map and the simple-icons set, from the command line and in-process |
| **Metric** | wall time (hyperfine mean), peak memory |
| **Hardware** | GitHub-hosted ubuntu-latest runner, 4 cores (CPU model only in the workflow run summary) |
| **OS** | Linux |
| **Toolchain** | Release profile with LTO and codegen-units = 1, toolchain pinned by the repository's Nix flake; svgo 4.1.0 on Node.js 24 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Single static binary (Linux, macOS, Windows via cargo-dist) and a Rust library |
| **Install** | cargo install svgtrim |
| **Links** | [repository](https://github.com/balx/svgtrim) · [documentation](https://docs.rs/svgtrim) · [benchmark](https://github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a4168/README.md) |

## Verdict

With output checked byte-identical to svgo on every file, svgtrim was 5.5x-12.3x faster on multi-megabyte SVGs and 4.6x-4.7x faster on a folder of 3,472 icons on one thread, in-process or from the CLI. The 113x headline is one tiny file where Node start-up is most of svgo's time, and the README says so.

**Why tier A:** First-party, but the benchmark is a scripted GitHub Actions workflow (scripts/bench.sh under a pinned Nix flake) that checks output parity before timing, with release flags in Cargo.toml; the hardware is only a 4-core GitHub-hosted runner.

## Use it when

- You run svgo from the command line, in pre-commit hooks or CI, where Node start-up dominates
- You optimize very large SVGs or whole icon folders and can use several cores

## Skip it when

- You need svgo plugins or presets other than preset-default (only the default preset is implemented in v0.1)
- You already call svgo's optimize() in a warm Node process; the README expects about 5x there, and integrating a native binary may not be worth it

## How it is fast

A single native binary with hand-written XML, CSS and path parsers and no runtime start-up, so small files avoid Node.js loading svgo's modules; on large files it parses and rewrites paths in compiled code, and folders are processed on all cores where svgo uses one.

## What it costs

- Only svgo's default preset; custom plugin configurations are not supported
- A separate native binary rather than an npm package that bundlers load in-process

## Problems with the evidence

- Shared GitHub runners are noisy and the CPU model is not in the README
- Version 0.1 by a single author; parity is proven on svgo's test suite and the benchmark corpora, not on every SVG
- The 113x figure is mostly Node.js start-up on an 822-byte file
- The all-cores folder row compares multi-threaded svgtrim with single-threaded svgo

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> **Same output as [svgo](https://github.com/svg/svgo) 4.1.0, 5-113x faster per file from the command line.**
>
> — [github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a41…](https://github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a4168/README.md)

> Measured on a GitHub-hosted runner (`ubuntu-latest`, 4 cores, Linux)
>
> — [github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a41…](https://github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a4168/README.md)

> with `hyperfine -N` and svgo 4.1.0 on Node.js 24. Before timing anything, the workflow checks that svgtrim's output is byte-identical to svgo's on every corpus
>
> — [github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a41…](https://github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a4168/README.md)

> | One 822 B icon (`github.svg`), CLI | 1.9 ms ± 0.0 | 214.7 ms ± 4.8 | 113x | 4.4 / 96.8 MiB | | 4.2 MB `computer-laptop.svg` (oxygen icons), CLI | 80.9 ms ± 0.3 | 998.0 ms ± 18.8 | 12.3x | 27.4 / 367.0 MiB | | 4.2 MB `weather-mist.svg` (oxygen icons), CLI | 272.9 ms ± 0.9 | 1884.3 ms ± 23.6 | 6.9x | 33.5 / 380.0 MiB | | 3.8 MB `camera-photo.svg` (oxygen icons), CLI | 319.1 ms ± 3.9 | 1943.3 ms ± …
>
> — [github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a41…](https://github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a4168/README.md)

> If you already call svgo's `optimize()` in a warm Node process (bundler plugins), expect about 5x, not 100x. Most of the CLI speedup on small files is Node startup and module loading.
>
> — [github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a41…](https://github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a4168/README.md)

> svgo processes a folder on one thread; svgtrim uses all cores by default. On one thread (`-j 1`) it is 4.6x faster.
>
> — [github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a41…](https://github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a4168/README.md)

> lto = true codegen-units = 1
>
> — [github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a41…](https://github.com/balx/svgtrim/blob/de19bf5c7b8ae7f61181c9d53a6bd4b71f3a4168/Cargo.toml)

</details>

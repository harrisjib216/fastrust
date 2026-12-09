# ponysay-rust

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> Native Rust rewrite of ponysay (cowsay with ponies) with the artwork compiled in; about 22x faster per invocation than the Python original.

| | |
|---|---|
| **Beats** | ponysay 3.0.3 (Python), as installed by Homebrew (3.0.3_7 on Python 3.14.7) |
| **Claimed result** | Median of 30 alternating runs after two warmups, macOS ARM64, Python vs Rust: shell greeting 60.61 ms vs 2.77 ms (21.9x), multiline stdin 61.51 ms vs 2.78 ms (22.1x), wrapped paragraph 64.86 ms vs 2.86 ms (22.7x) |
| **Workload** | Complete ponysay processes (startup, pony lookup, balloon rendering) on three inputs: a short greeting, multiline stdin and a wrapped paragraph; warm cache. |
| **Metric** | time (process wall clock, median) |
| **Hardware** | macOS ARM64 machine (model not stated) |
| **OS** | macOS (Darwin 25.5.0) |
| **Toolchain** | rustc 1.93.1, cargo build --release --locked |
| **Measured** | 2026-09-26 |
| **Last commit** | 2026-09-26 |
| **Platforms** | macOS and Linux terminals |
| **Install** | Clone the repository and run ./install-rust.sh (builds with the committed lockfile into ~/.local/bin) |
| **Links** | [repository](https://github.com/jcpsimmons/ponysay-rust) · [benchmark](https://github.com/jcpsimmons/ponysay-rust/blob/23c42a2cd79fe569a0c847dd3bfc6c95d6b8b439/README.md) |

## Verdict

Whole-process timings with alternating runs show the native binary at 2.8 ms against about 61-65 ms for the Python original, about 22x, on every workload. The gain is almost entirely interpreter startup and module loading, which is what a shell-greeting tool pays on every call.

**Why tier A:** The benchmark script, raw samples, flags, rustc version, OS and baseline version are published in the repository.

## Use it when

- ponysay runs in a shell startup file or prompt, where 60 ms per call is noticeable
- You want ponysay without Python or Homebrew

## Skip it when

- You rely on Python extension hooks, PNG conversion, KMS palette programming, spelling correction or the metadata restriction language, which the native CLI does not implement

## How it is fast

No Python interpreter start or module import: one executable with the ponies, quotes and balloon styles compiled in renders the output directly.

## What it costs

- Some features of the Python original are missing
- An independent fork rather than the upstream project

## Problems with the evidence

- Measured by the port author on one Mac
- The timing is dominated by Python startup; it does not compare rendering code
- Wrapping uses native Unicode rules and is not byte-identical to every historical Python edge case

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Measured on macOS ARM64, 30 alternating runs per workload after two warmups. These are warm-cache process medians, including startup and rendering.
>
> — [github.com/jcpsimmons/ponysay-rust/blob/23c42a2cd79fe569a0c847dd3bf…](https://github.com/jcpsimmons/ponysay-rust/blob/23c42a2cd79fe569a0c847dd3bfc6c95d6b8b439/README.md)

> | shell greeting | 60.61 ms | 2.77 ms | 21.9x | | multiline stdin | 61.51 ms | 2.78 ms | 22.1x | | wrapped paragraph | 64.86 ms | 2.86 ms | 22.7x |
>
> — [github.com/jcpsimmons/ponysay-rust/blob/23c42a2cd79fe569a0c847dd3bf…](https://github.com/jcpsimmons/ponysay-rust/blob/23c42a2cd79fe569a0c847dd3bfc6c95d6b8b439/README.md)

> "os": "Darwin 25.5.0",   "machine": "arm64",   "runs": 30,   "warmups": 2,   "rustc": "rustc 1.93.1 (01f6ddf75 2026-02-11)",   "baseline_version": "Homebrew ponysay 3.0.3_7 / Python 3.14.7",
>
> — [github.com/jcpsimmons/ponysay-rust/blob/23c42a2cd79fe569a0c847dd3bf…](https://github.com/jcpsimmons/ponysay-rust/blob/23c42a2cd79fe569a0c847dd3bfc6c95d6b8b439/rust/benchmarks/startup.json)

</details>

# avdl (Rust port of Apache Avro's avro-tools idl and idl2schemata)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (ANTLR-generated parser)` · `Apache-2.0` · 🟢 active

> A native replacement for avro-tools idl that converts typical Avro IDL files in about 6 ms instead of 270 ms, mostly by skipping JVM startup.

| | |
|---|---|
| **Beats** | Java avro-tools 1.12.1 idl (OpenJDK 21) |
| **Claimed result** | 5.6 ms vs 267 ms on a 52 KB file (48×); 72.1 ms vs 407 ms on 1 MB (5.7×) |
| **Workload** | Convert an Avro IDL (.avdl) protocol to JSON: CDM20.avdl (52 KB) and 5x, 10x and 20x synthetic copies (up to 1 MB) |
| **Metric** | wall time per invocation (hyperfine, --warmup 3, --min-runs 10) |
| **OS** | Linux |
| **Toolchain** | rustc 1.94.0-beta.2, OpenJDK 21.0.10, avro-tools 1.12.1 |
| **Measured** | 2026-02-08 |
| **Last commit** | 2026-11-15 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install avdl |
| **Links** | [repository](https://github.com/jonhoo/avdl) · [documentation](https://github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f5/README.md) · [benchmark](https://github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f5/BENCHMARKING.md) |

## Verdict

BENCHMARKING.md gives hyperfine results on a real 52 KB IDL file (CDM20, ~40 named types) and synthetic 5x/10x/20x multiples of it: 5.6 ms vs 267 ms (48x), 19.9 vs 320 ms (16x), 37.2 vs 351 ms (9.4x) and 72.1 vs 407 ms (5.7x). That backs the README's 'roughly 50x for typical inputs, narrowing to ~6x' on 1 MB files. As the document itself says, the Java time is dominated by about 260 ms of JVM startup; the marginal cost per extra copy is about 2x lower in Rust (66.5 ms vs 140 ms from 1x to 20x, derived from page data). So the win is real for build steps that invoke the tool per file, and shrinks for large files or a warm JVM.

**Why tier C:** First-party hyperfine runs with documented inputs and stated rustc/OpenJDK versions on Linux, but the CPU is not stated and the run dates from February 2026.

## Use it when

- Build pipelines or codegen steps that run avro-tools idl or idl2schemata once per file

## Skip it when

- You already run Avro IDL conversion inside a long-lived JVM, where startup is paid once

## How it is fast

A native binary with no JVM to start; per-input work is also about 2x cheaper, with ~97% of the remaining time in the ANTLR parser runtime and allocation.

## What it costs

- LLM-assisted port; tracks avro-tools 1.12.1 behaviour

## Problems with the evidence

- Speedup is mostly JVM startup and falls to 5.7x at 1 MB
- CPU not stated; numbers from February 2026
- Output is semantically, not byte-for-byte, equal to Java (e.g. key ordering differences noted in the README)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> On real-world `.avdl` files it completes in single-digit   milliseconds — roughly 50× faster than `avro-tools idl` for   typical inputs, narrowing to ~6× on unusually large (1 MB) files   where JVM startup is a smaller fraction of the total.
>
> — [github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f…](https://github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f5/README.md)

> Measured on `rustc 1.94.0-beta.2`, `openjdk 21.0.10`, Linux, using CDM20.avdl as the base input:
>
> — [github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f…](https://github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f5/BENCHMARKING.md)

> | 1× (52 KB)   | 5.6 ms  | 267 ms | 48×     | | 5× (251 KB)  | 19.9 ms | 320 ms | 16×     | | 10× (502 KB) | 37.2 ms | 351 ms | 9.4×    | | 20× (1 MB)   | 72.1 ms | 407 ms | 5.7×    |
>
> — [github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f…](https://github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f5/BENCHMARKING.md)

> Java's cost is dominated by JVM startup (~260 ms), so its marginal per-type cost is comparable to Rust's — but Rust avoids the startup entirely.
>
> — [github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f…](https://github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f5/BENCHMARKING.md)

> ~97% of time is in the ANTLR parser/runtime and libc allocation.
>
> — [github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f…](https://github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f5/BENCHMARKING.md)

> ## Baseline results (2026-02-08)
>
> — [github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f…](https://github.com/jonhoo/avdl/blob/4c9a91101b9efff7ff1e563c1a250d6544b8f6f5/BENCHMARKING.md)

</details>

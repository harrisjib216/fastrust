# Weavon (Pandoc-compatible document converter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust reimplementation of Pandoc's readers and writers whose own benchmarks convert documents 24x to 119x faster than Pandoc 3.14 with byte-identical output.

| | |
|---|---|
| **Beats** | Pandoc 3.14 (the official arm64 macOS release binary, Haskell) |
| **Claimed result** | Median wall time on 1 MB inputs, Weavon 0.3.0 vs Pandoc 3.14: JSON to JSON 4.98 ms vs 119.3 ms (24.0x), DOCX (106 KB) to JSON 22.19 ms vs 1,336.6 ms (60.2x), Markdown to HTML 23.07 ms vs 2,643.2 ms (114.6x), Markdown to HTML without highlighting 20.37 ms vs 2,423.7 ms (119.0x); peak RSS 32.3 MiB vs 291.1 MiB on Markdown to HTML; cold start 5.04 ms vs 34.28 ms |
| **Workload** | 11 conversions (CommonMark, Markdown, HTML, LaTeX and DOCX readers; Pandoc JSON, HTML and LaTeX writers, with and without syntax highlighting) of 1 MB text inputs and one 106 KB DOCX, run by the project's harness; 21 timed Weavon runs and 7 interleaved Pandoc runs per workload after 2 warm-ups. |
| **Metric** | time (median wall clock per conversion) and peak RSS |
| **Hardware** | Apple M1 |
| **OS** | macOS (Darwin 27.0.0, arm64) |
| **Toolchain** | Weavon v0.3.0 stripped dist profile: opt-level z, fat LTO, one codegen unit, panic abort (rust-toolchain.toml pins rustc 1.99.1) |
| **Measured** | 2026-12-07 |
| **Last commit** | 2026-12-08 |
| **Platforms** | macOS, Linux (glibc and static musl) and Windows binaries; C ABI, Python and Node.js (WASM) bindings |
| **Install** | cargo install weavon-cli |
| **Links** | [repository](https://github.com/weavon/weavon) · [documentation](https://weavon.org/) · [benchmark](https://weavon.org/benchmarks.html) |

## Verdict

On the project's 11 conversions of 1 MB text inputs and a 106 KB DOCX, Weavon 0.3.0's median wall time is 24.0x to 119.0x lower than Pandoc 3.14's, with byte-identical output in all 11 cases under its Pandoc-compatibility mode, and the harness and raw results are in the repository. The gap includes Pandoc's 34 ms start-up on every run, and the inputs are the project's own.

**Why tier A:** First-party, but the harness (tools/bench/run.py, benchmarks/*.toml), inputs and raw JSON results are in the repository, and the page states the machine, build profile and flags, run counts and that outputs were checked byte-for-byte.

## Use it when

- You convert many documents in batch or in a request path, where Pandoc's start-up and per-document time dominate
- You want PDF output without installing a TeX distribution

## Skip it when

- You depend on Pandoc Lua filters, custom templates or formats Weavon doesn't cover yet
- You need the reference behaviour Pandoc's own users and tests expect: Weavon is a young reimplementation

## How it is fast

A native single binary with no Haskell runtime to start (5 ms against Pandoc's 34 ms cold start), readers and writers that work on byte buffers with few allocations, and an embedded syntax highlighter and PDF engine instead of external processes. Hot code is split into crates compiled for speed and cold code into crates compiled for size.

## What it costs

- Not every Pandoc format, extension and filter mechanism is implemented
- A second implementation to track as Pandoc changes

## Problems with the evidence

- First-party numbers on the project's own 1 MB inputs, on one Apple M1 laptop with a 1-minute load average of 4 to 5 during the run
- Every run includes process start-up, which favours a native binary on small inputs; per-document throughput on very large inputs isn't separated
- Byte-identical output is shown only for these 11 workloads under --compat=pandoc-3.14; the project's coverage of the rest of Pandoc is reported separately
- The project is days old: version 0.1.0 was released on 2026-12-02

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> JSON to JSON 4.98 ms 119.3 ms 24.0x 5.1 MiB 138.2 MiB
>
> — [weavon.org/benchmarks.html](https://weavon.org/benchmarks.html)

> Markdown to HTML 23.07 ms 2,643.2 ms 114.6x 32.3 MiB 291.1 MiB
>
> — [weavon.org/benchmarks.html](https://weavon.org/benchmarks.html)

> Markdown to HTML, no highlighting 20.37 ms 2,423.7 ms 119.0x 31.3 MiB 259.4 MiB
>
> — [weavon.org/benchmarks.html](https://weavon.org/benchmarks.html)

> DOCX (106 KB) to JSON 22.19 ms 1,336.6 ms 60.2x 15.2 MiB 360.3 MiB
>
> — [weavon.org/benchmarks.html](https://weavon.org/benchmarks.html)

> The computer is an Apple M1 (Darwin 27.0.0, arm64), with a 1-minute load average of 5.12 at the start and 4.09 at the end, with macOS (arm64).
>
> — [weavon.org/benchmarks.html](https://weavon.org/benchmarks.html)

> with opt-level z by default, fat LTO, one codegen unit, and panic abort
>
> — [weavon.org/benchmarks.html](https://weavon.org/benchmarks.html)

> Each of the 11 workloads has 21 timed Weavon runs and 7 interleaved Pandoc 3.14 runs after 2 warm-up runs.
>
> — [weavon.org/benchmarks.html](https://weavon.org/benchmarks.html)

> The --compat=pandoc-3.14 output is byte-equal to Pandoc 3.14 in all 11 conversion cases. Cold start (--version) takes 5.04 ms and 2.8 MiB RSS for Weavon 0.3.0, and 34.28 ms and 36.8 MiB for Pandoc 3.14.
>
> — [weavon.org/benchmarks.html](https://weavon.org/benchmarks.html)

> channel = "1.99.1"
>
> — [github.com/weavon/weavon/blob/1ef62b14a999644363fffe4b7f1d2cd9bcbea…](https://github.com/weavon/weavon/blob/1ef62b14a999644363fffe4b7f1d2cd9bcbea0e3/rust-toolchain.toml)

</details>

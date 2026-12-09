# fast-yaml (YAML parser for Python and Node.js, against PyYAML and js-yaml)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (PyO3 and NAPI-RS bindings)` · `MIT OR Apache-2.0` · 🟢 active

> YAML 1.2.2 parser for Python and Node.js: on par with PyYAML's C backend (slower on large files), 2-4x faster than pure-Python PyYAML and 1.2-1.4x faster than js-yaml.

| | |
|---|---|
| **Beats** | PyYAML 6.0.3 with its LibYAML C loader/dumper (CSafeLoader/CSafeDumper), and pure-Python PyYAML; js-yaml 4.1.1 and yamlfmt 0.21.0 alongside |
| **Claimed result** | Python, per process: parse 502B 15.5 ms vs PyYAML C 20.2 ms (1.30x) vs pure 20.8 ms; 44KB 26.3 ms vs 26.4 ms (1.00x) vs 61.2 ms (2.33x); 449KB 130.3 ms vs 79.3 ms (0.61x) vs 429.6 ms (3.30x). Dump 449KB 177.6 ms vs 131.1 ms (0.74x). Node: 1.15-1.42x faster than js-yaml. CLI batch, 500 files: 15.5 ms parallel vs yamlfmt 244.7 ms sequential (15.77x) |
| **Workload** | Loading and dumping 502 B, 44 KB and 449 KB YAML files, one process per run (startup included), and formatting batches of 50-1,000 files from the CLI |
| **Metric** | wall time per process (hyperfine, 3 warm-ups, 10 runs) |
| **Hardware** | Apple M3 Pro (12 cores) |
| **OS** | macOS 14 |
| **Toolchain** | fast-yaml 0.6.4 built with LTO, codegen-units = 1, opt-level 3; PyYAML 6.0.3, js-yaml 4.1.1, Node.js 25.2.1, yamlfmt 0.21.0 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Python and Node.js packages, plus the fy CLI |
| **Install** | pip install fastyaml-rs; npm install fastyaml-rs; cargo install fast-yaml-cli |
| **Links** | [repository](https://github.com/bug-ops/fast-yaml) · [documentation](https://docs.rs/fast-yaml-core) · [benchmark](https://github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af6ee91a6/README.md) |

## Verdict

The README's own tables put fast-yaml on par with PyYAML's C LibYAML backend, which is what most PyYAML users already run: 1.3x faster on a 502-byte file, where each ~15-20 ms run is mostly interpreter startup, 1.00x at 44 KB, and 0.61x (parse) and 0.74x (dump) at 449 KB. The 2-4x wins are against PyYAML's pure-Python fallback, and the 6-16x CLI figures compare parallel batch formatting with sequential yamlfmt.

**Why tier A:** First-party, but the hyperfine scripts and corpus are in the repository, every competitor version and the machine are stated, and the release profile (LTO, codegen-units = 1) is in Cargo.toml; the weak results are published alongside the strong ones.

## Use it when

- Environments where PyYAML runs without LibYAML and falls back to pure Python
- Formatting or linting many YAML files at once with the fy CLI
- You want YAML 1.2.2 semantics (yes/no stay strings) rather than PyYAML's YAML 1.1

## Skip it when

- Loading large single documents in Python when PyYAML's CSafeLoader is available: it was faster at 449 KB
- Code that relies on YAML 1.1 behaviour or on safe_dump's width/allow_unicode arguments

## How it is fast

Parsing and emitting happen in Rust (built on a Rust YAML parser) and only the finished objects cross into Python or JavaScript; the CLI formats files in parallel worker threads and can stream events without building a DOM.

## What it costs

- YAML 1.2.2 semantics differ from PyYAML's YAML 1.1, so it is a near rather than exact drop-in

## Problems with the evidence

- Per-process timings: interpreter startup dominates the small-file numbers
- The batch speedups compare parallel fast-yaml with sequential yamlfmt
- One machine

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | Small (502B) | **15.5 ms** | 20.2 ms | 20.8 ms | **1.30x** | **1.34x** | | Medium (44KB) | **26.3 ms** | 26.4 ms | 61.2 ms | **1.00x** | **2.33x** | | Large (449KB) | 130.3 ms | **79.3 ms** | 429.6 ms | 0.61x | **3.30x** |
>
> — [github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af…](https://github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af6ee91a6/README.md)

> | Large (449KB) | 177.6 ms | **131.1 ms** | 653.8 ms | 0.74x | **3.68x** |
>
> — [github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af…](https://github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af6ee91a6/README.md)

> Process startup overhead (~15ms for Python, ~20-25ms for Node.js) affects small file benchmarks.
>
> — [github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af…](https://github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af6ee91a6/README.md)

> - **Consistent advantage**: fast-yaml 1.15-1.42x faster across all scenarios
>
> — [github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af…](https://github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af6ee91a6/README.md)

> | 500 files (1 MB) | **15.5 ms** | 244.7 ms | **15.77x faster** |
>
> — [github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af…](https://github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af6ee91a6/README.md)

> | Workload | fast-yaml (parallel) | yamlfmt (sequential) | Speedup |
>
> — [github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af…](https://github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af6ee91a6/README.md)

> **Test environment:** macOS 14, Apple M3 Pro (12 cores), fast-yaml 0.6.4, PyYAML 6.0.3, js-yaml 4.1.1, Node.js 25.2.1, yamlfmt 0.21.0
>
> — [github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af…](https://github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af6ee91a6/README.md)

> from yaml import CSafeLoader as Loader
>
> — [github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af…](https://github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af6ee91a6/benches/comparison/scripts/run_python_benchmark.sh)

> [profile.release] lto = true codegen-units = 1 opt-level = 3
>
> — [github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af…](https://github.com/bug-ops/fast-yaml/blob/2aaa3f072cae628a56bd45677820c51af6ee91a6/Cargo.toml)

</details>

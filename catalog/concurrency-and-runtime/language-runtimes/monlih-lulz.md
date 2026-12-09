# lulz (LOLCODE on LuaJIT, against lci and CPython)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (embedding LuaJIT)` · `MIT` · 🔴 abandoned

> LOLCODE 1.3 implementation that transpiles to Lua and runs on LuaJIT: 220x faster than lci on recursive Fibonacci.

| | |
|---|---|
| **Beats** | lci, the reference LOLCODE interpreter (C), and CPython for the same program |
| **Claimed result** | Recursive Fibonacci: about 220x faster than lci and 13x faster than CPython, startup included |
| **Workload** | Naive recursive Fibonacci in LOLCODE (and the equivalent Python), timed with hyperfine at several input sizes |
| **Metric** | wall time including interpreter startup |
| **Hardware** | AMD Ryzen 7 5700U |
| **Measured** | 2021-11 |
| **Last commit** | 2021-11-17 |
| **Platforms** | Platforms supported by LuaJIT |
| **Install** | cargo install lulz |
| **Links** | [repository](https://github.com/MonliH/lulz) · [benchmark](https://github.com/MonliH/lulz/blob/2fa58df8440b32477d2bc6e5a3d645a4eff8d3bf/readme.md) |

## Verdict

The 220x over lci and 13x over CPython come from one recursive-Fibonacci micro-benchmark, shown as a chart, and the speed is LuaJIT's: lulz compiles LOLCODE to Lua and runs it on an embedded LuaJIT via mlua. Plausible for that kernel, but one benchmark says little about other programs, and the project has had no commits since November 2021.

**Why tier D:** First-party; the harness and Fibonacci programs are in the repo and the CPU is named, but results are only a chart plus two rounded ratios, with no versions of lci or Python.

## Use it when

- You want to run LOLCODE programs quickly and without lci's crashes

## Skip it when

- You need a maintained or fully spec-compliant implementation

## How it is fast

Parses LOLCODE in Rust, emits Lua source and hands it to LuaJIT's tracing JIT, instead of lci's tree-walking interpreter.

## What it costs

- Depends on LuaJIT (via mlua) and its platform support

## Problems with the evidence

- One micro-benchmark, chart only
- Speed is LuaJIT's, not the Rust front end's
- Unmaintained since 2021

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> it performs about **220x** faster than lci, and **13x** faster than CPython
>
> — [github.com/MonliH/lulz/blob/2fa58df8440b32477d2bc6e5a3d645a4eff8d3b…](https://github.com/MonliH/lulz/blob/2fa58df8440b32477d2bc6e5a3d645a4eff8d3bf/readme.md)

> Note: The startup times of each implementation is included in the timings. Benchmarks performed on a AMD Ryzen 7 5700U.
>
> — [github.com/MonliH/lulz/blob/2fa58df8440b32477d2bc6e5a3d645a4eff8d3b…](https://github.com/MonliH/lulz/blob/2fa58df8440b32477d2bc6e5a3d645a4eff8d3bf/readme.md)

> mlua = { version = "0.6", features = ["luajit"] }
>
> — [github.com/MonliH/lulz/blob/2fa58df8440b32477d2bc6e5a3d645a4eff8d3b…](https://github.com/MonliH/lulz/blob/2fa58df8440b32477d2bc6e5a3d645a4eff8d3bf/Cargo.toml)

</details>

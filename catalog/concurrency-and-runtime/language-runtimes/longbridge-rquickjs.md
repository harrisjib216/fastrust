# quickjs-jit (JIT for QuickJS-NG with rquickjs bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust and C (QuickJS-NG)` · `MIT` · 🟢 active

> Longbridge's JIT for rquickjs: up to 49x faster than the QuickJS-NG interpreter on scalar, numeric and call-heavy loops, level on strings, JSON and regexp, and slower than Bun throughout.

| | |
|---|---|
| **Beats** | The QuickJS-NG interpreter: the same candidate binary with the JIT detached, so engine version and harness are identical (Bun 1.4.0 as an external reference) |
| **Claimed result** | Latency in ms per ten workload calls, QuickJS vs quickjs-jit: scalar-control-flow 2.13 vs 0.0434 (49.2x), fibonacci-recursive 9.91 vs 0.361 (27.1x), strings-json 1.91 vs 2 (0.96x, slower), json-codec 78.6 vs 81.5 (0.96x, slower). Across 35 scenarios: 23 faster, 5 slower, 7 tied. Against Bun all 35 are slower, from 0.73x Bun speed (fibonacci-recursive) to 0.012x (methods-dynamic). |
| **Workload** | 35 JavaScript micro and mixed workloads (scalar loops, calls, property access, typed arrays, strings, JSON, regexp, collections, exceptions, promises), each warmed for 640 calls with the JIT polled after every batch, then timed as ten workload calls per batch. |
| **Metric** | latency (ms per ten workload calls; paired geometric-mean speed ratio) |
| **Hardware** | 13th Gen Intel Core i7-13700KF, CPU 8 pinned, powersave governor |
| **OS** | Linux 7.2.5 x86_64 |
| **Toolchain** | rustc 1.98.1 / LLVM 22.1.8; QuickJS-NG fd0a0210 runtime in both columns; Bun 1.4.0 with default flags |
| **Measured** | 2026-09-30 |
| **Last commit** | 2026-11-04 |
| **Platforms** | Published measurements are Linux x86_64 only; check the README for which targets the JIT compiler supports |
| **Install** | Cargo.toml: rquickjs = { package = "quickjs-jit", version = "=0.14.2" } plus quickjs-jit-runtime with the compiler feature |
| **Links** | [repository](https://github.com/longbridge/rquickjs) · [documentation](https://docs.rs/quickjs-jit) · [benchmark](https://github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b988fba494a/README.md) |

## Verdict

Against the same-version QuickJS-NG interpreter, 23 of 35 scenarios are faster with 95% confidence intervals, by up to 49x (18x to 49x on scalar, numeric, call-heavy and array-traversal loops); 5 are slightly slower (0.96x to 0.99x) and 7 tied, mostly strings, JSON, regexp, collections and closures where the JIT falls back to the interpreter. The README publishes every losing scenario, the raw records and the host, and it is clear that all 35 remain slower than Bun.

**Why tier A:** First-party, but measured with paired processes and 95% confidence intervals on a stated host (Intel Core i7-13700KF, Linux 7.2.5, pinned CPU) with a stated toolchain (rustc 1.98.1, LLVM 22.1.8), and the raw process records and machine-readable comparisons are committed.

## Use it when

- You embed JavaScript in Rust through rquickjs and the scripts are numeric, loop- or call-heavy
- You need QuickJS's small footprint and embeddability but its interpreter is too slow for your hot paths

## Skip it when

- Scripts are dominated by string building, JSON, regexp, Map/Set or exceptions: those ran at 0.96x to 1.02x of the interpreter
- You can embed V8 or run Bun/Node instead: Bun was faster on all 35 workloads, by up to about 80x
- You need stability over speed: the README documents a tiering regression and its fix within the last release cycle

## How it is fast

A tiered JIT bolted onto QuickJS-NG: a Tier 1 baseline compiler and a profitability-gated Tier 2 compile hot functions to native code, keeping values unboxed in scalar and typed-array loops; opcodes the JIT does not handle (or does not find profitable) stay in the interpreter.

## What it costs

- The JIT ABI depends on internal QuickJS structure layouts, so every crate in a release must be pinned to the exact same version
- Compile time and memory for JIT tiers, and a larger attack surface than the interpreter

## Problems with the evidence

- Measured on revision 8fa2a48 (0.12.11); the current release is 0.14.2 on a newer QuickJS-NG and the matrix was not rerun for it
- The harness warms 640 calls and polls the JIT after every batch, so it does not measure tier-up latency or host-call overhead; the README measures that separately with gpui-shell renders
- One x86_64 host

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> **Complete 35-scenario Linux x86_64 matrix, measured 2026-09-30: 0.12.11 gpui-shell tiering fixes.**
>
> — [github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b9…](https://github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b988fba494a/README.md)

> QuickJS is the candidate binary with the JIT detached, so the profitability comparison uses the same QuickJS-NG `fd0a0210b7be00957751871e7e01b8291268fc29` runtime and benchmark harness.
>
> — [github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b9…](https://github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b988fba494a/README.md)

> Relative to same-version QuickJS, 23 are faster, 5 are slower (`collections`, `strings-json`, `json-codec`, `map-set-bigint`, `exceptions-promises-async`), and 7 are tied. Relative to Bun, all 35 are slower: the closest are `fibonacci-recursive` (0.73x Bun speed)
>
> — [github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b9…](https://github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b988fba494a/README.md)

> the widest gaps are `methods-dynamic` (0.012x)
>
> — [github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b9…](https://github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b988fba494a/README.md)

> **QuickJS / Bun / quickjs-jit**: latency in ms per ten workload calls (lower is better)
>
> — [github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b9…](https://github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b988fba494a/README.md)

> | scalar‑control‑flow | 2.13 | 0.0238 | 0.0434 | 49.2x (faster) | 0.53x (slower) |
>
> — [github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b9…](https://github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b988fba494a/README.md)

> | fibonacci‑recursive | 9.91 | 0.266 | 0.361 | 27.1x (faster) | 0.73x (slower) |
>
> — [github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b9…](https://github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b988fba494a/README.md)

> | strings‑json | 1.91 | 0.0713 | 2 | 0.96x (slower) | 0.038x (slower) |
>
> — [github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b9…](https://github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b988fba494a/README.md)

> | json‑codec | 78.6 | 7.77 | 81.5 | 0.96x (slower) | 0.098x (slower) |
>
> — [github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b9…](https://github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b988fba494a/README.md)

> Host: 13th Gen Intel Core i7-13700KF, Linux 7.2.5 x86_64, CPU 8 pinned, `powersave` governor. Toolchain: rustc 1.98.1 / LLVM 22.1.8. Bun 1.4.0, default flags.
>
> — [github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b9…](https://github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b988fba494a/README.md)

> The JIT ABI includes internal QuickJS structure layouts, so mixing runtime, core, or sys crates from different releases may compile but is rejected during JIT startup.
>
> — [github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b9…](https://github.com/longbridge/rquickjs/blob/c4d75b659ee2ef3e510e222203607b988fba494a/README.md)

</details>

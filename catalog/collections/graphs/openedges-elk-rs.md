# elk-rs (@openedges/elk-layout)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Graph data structures and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `EPL-2.0 OR GPL-3.0-or-later` · 🟢 active

> Rust port of the Eclipse Layout Kernel with an elkjs-compatible API: about 140x-185x faster than elkjs and 11x-15x faster than Java ELK on 26 layouts.

| | |
|---|---|
| **Beats** | elkjs 0.12.2 (Eclipse Layout Kernel compiled to JavaScript with GWT, the standard npm graph-layout engine) and Java ELK 0.12.2 |
| **Claimed result** | Apple M1, 26 synthetic scenarios, mean: NAPI 7.877 ms, 14.64x Java ELK and 184.45x elkjs 0.12.2; WASM 10.513 ms, 10.97x and 138.20x; Java ELK mean 115.283 ms, elkjs 1,452.949 ms. README for 0.12.4: ~12x-21x Java ELK and ~153x-263x elkjs |
| **Workload** | 26 synthetic layouts (layered, force, stress, radial, mrtree, rect packing, routing) through the elkjs-compatible ELK.layout API; also 1,447 real-world elk-models graphs |
| **Metric** | mean wall time per layout (ms), arithmetic mean across scenarios |
| **Hardware** | Mac mini (Macmini9,1), Apple M1, 8 cores (4P+4E), 8 GB RAM |
| **OS** | macOS 27.2 |
| **Toolchain** | Rust 1.97.1; Temurin OpenJDK 21.0.13.1; Node 24; elkjs 0.12.2; NAPI with mimalloc and fat LTO; wasm-pack 0.15.1 with simd128 |
| **Measured** | 2026-11-30 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Node.js native addon (napi-rs) for macOS, Linux glibc/musl and Windows, with a WebAssembly fallback for browsers and other targets; also the elk-layout crate |
| **Install** | npm install @openedges/elk-layout |
| **Links** | [repository](https://github.com/openedges/elk-rs) · [documentation](https://www.npmjs.com/package/@openedges/elk-layout) · [benchmark](https://github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b13f5f55/tests/upgrade_0_12_2.md) |

## Verdict

Across 26 synthetic layouts on an Apple M1, the napi-rs build averages 7.877 ms against 1,452.949 ms for elkjs (184x) and 115.283 ms for Java ELK (14.6x); the WebAssembly build is 138x faster than elkjs. Output parity with Java ELK is checked on 1,989 models. Ratios are means of per-scenario means, so the large force and stress layouts dominate.

**Why tier A:** Public harness and pinned upstream commits, stated Rust/Java/Node versions, build flags, machine and OS, alternating A/B rounds with warm-up; run by the porting authors.

## Use it when

- You lay out large graphs with elkjs (diagrams, flow editors, Mermaid-style renderers) and layout time is visible
- You need identical output to ELK, not just a faster approximate layout

## Skip it when

- Your licence policy excludes EPL-2.0/GPL-3.0
- Your graphs are tiny: on small layered graphs the absolute saving is a few milliseconds

## How it is fast

elkjs is Java ELK translated to JavaScript by GWT, with emulated Java collections and boxed numbers; elk-rs is a line-by-line port to Rust with native data structures, mimalloc, and streaming JSON in and out of the addon. The gap to Java is mainly algorithm-level optimizations the authors made after reaching parity (layered, force and stress phases dropped 50-80% in 0.12.3).

## What it costs

- A 5.4 MB WebAssembly binary for the fallback build
- Copyleft-compatible licence inherited from ELK

## Problems with the evidence

- First-party numbers; Java ELK timings come from the same harness with a few warm-up iterations, so JIT warm-up may weigh on Java
- Means of per-scenario means are dominated by the xlarge force and stress cases (Java 1,059 ms and 1,122 ms there)
- The README's 0.12.4 ranges (12x-21x, 153x-263x) come from a later run than the table quoted here

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Compared against same-machine Java ELK `0.12.2` (`115.283 ms` mean) and `elkjs 0.12.2` (`1,452.949 ms` mean):
>
> — [github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b1…](https://github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b13f5f55/tests/upgrade_0_12_2.md)

> | **NAPI** (`darwin-arm64`, `mimalloc`, `fat LTO`) | 30.138 | **7.877** | **-73.86%** (`3.83x`) | **26 / 26** / **0** | **14.64x** (26/26 faster) | **184.45x** | | **WASM** (`layout_json`, `simd128` + `WasmSmallBinAlloc` + `fat LTO`) | 43.056 | **10.513** | **-75.58%** (`4.10x`) | **26 / 26** / **0** | **10.97x** (26/26 faster) | **138.20x** |
>
> — [github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b1…](https://github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b13f5f55/tests/upgrade_0_12_2.md)

> | Measurement machine | Mac mini (`Macmini9,1`), Apple M1, 8 cores (4P+4E), 8 GB RAM, macOS `27.2` (`26B123`) |
>
> — [github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b1…](https://github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b13f5f55/tests/upgrade_0_12_2.md)

> | Java / Maven | Temurin OpenJDK `21.0.13.1`, Maven `3.9.16`, `-Ddash.skip=true` |
>
> — [github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b1…](https://github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b13f5f55/tests/upgrade_0_12_2.md)

> **~12x–21x faster** than Java ELK `0.12.2` and **~153x–263x faster** than `elkjs 0.12.2`.
>
> — [github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b1…](https://github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b13f5f55/README.md)

> `1,989 / 1,989` comparable models match on the full `elk-models` corpus (`0` drift)
>
> — [github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b1…](https://github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b13f5f55/README.md)

> | `force_xlarge` | 150.137 -> 30.742 (**-79.52%**) | 152.352 -> 32.012 (**-78.99%**) | 153.400 -> 32.630 (**-78.7%**) | 237.994 -> 44.529 (**-81.3%**) | 43.587 | 1059.444 | **32.47x / 23.79x** |
>
> — [github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b1…](https://github.com/openedges/elk-rs/blob/aa8f9b7b2d0ddfa71729b634bcfdf248b13f5f55/tests/upgrade_0_12_2.md)

</details>

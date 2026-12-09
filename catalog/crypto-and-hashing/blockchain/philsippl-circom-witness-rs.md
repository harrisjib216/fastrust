# circom-witness-rs (Circom witness generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT (runtime crate); GPL-3.0-only for the separate graph-builder crate` · 🟢 active

> A drop-in Circom witness generator that runs a precompiled circuit graph: about 25x faster than Circom's WASM generator and 10x faster than its C++ one on Semaphore depth 30.

| | |
|---|---|
| **Beats** | Circom's WASM witness generator, run through arkworks' circom-compat (ark-circom) WitnessCalculator, and Circom's native C++ witness generator |
| **Claimed result** | Semaphore circuit, depth 30: circom-witness-rs 996.62 µs, WASM generator from circom-compat 24.693 ms, native C++ generator 9.640ms. README: "~25x faster than wasm and ~10x faster than native c++ version". Ratios 24.8x and 9.7x (derived from page data). Graph file 350KB vs 1.3MB semaphore.wasm. |
| **Workload** | Generating the full witness for the Semaphore identity-proof circuit at Merkle depth 30, via semaphore-rs's criterion bench (cargo bench --bench=criterion --features=bench,depth_30). |
| **Metric** | time |
| **Measured** | 2023-11 |
| **Last commit** | 2026-08-24 |
| **Platforms** | Any target the runtime compiles for, including ARM and mobile (the C++ generator needs x86 assembly) |
| **Install** | cargo add circom-witness-rs (graphs built once with circom-witness-graph-builder) |
| **Links** | [repository](https://github.com/philsippl/circom-witness-rs) · [documentation](https://docs.rs/circom-witness-rs) · [benchmark](https://github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c228644d0b29132e47/README.md) |

## Verdict

On the Semaphore depth-30 circuit the README measures 996.62 µs against 24.693 ms for the WASM generator and 9.640 ms for Circom's C++ generator, about 25x and 10x. It is a single circuit measured in 2023, but the mechanism (precompiling the circuit into an optimized static graph instead of interpreting generated code) explains the gap, and worldcoin's semaphore-rs uses it in production.

**Why tier C:** First-party, one circuit, criterion output for two of the three generators and a single figure for C++, with no hardware or toolchain stated; the benchmark lives in semaphore-rs and can be rerun.

## Use it when

- You generate witnesses for a fixed Circom circuit at runtime, on a server or on mobile, and the WASM generator is the bottleneck
- You need to cross-compile to ARM, where Circom's C++ generator (x86 assembly for field operations) does not work

## Skip it when

- Your circuit uses operations the graph builder does not support yet (check the supported ops and black-box function sections)
- You only generate a handful of witnesses and the one-off graph build is not worth it

## How it is fast

The circuit is compiled once (with the Circom 2.2.2 compiler source) into a static execution graph, which is optimized and serialized; at runtime the witness is computed by evaluating that graph with native field arithmetic, with no WASM runtime and no interpretation of Circom's generated code.

## What it costs

- An extra build step per circuit, and the graph builder is GPL-3.0 (the runtime crate is MIT)
- Unconstrained control flow needs black-box functions or the newer extension mechanism rather than working automatically

## Problems with the evidence

- One circuit (Semaphore, depth 30), measured in November 2023; the README has not republished numbers since the 2025-2026 changes
- The C++ figure is a single number with no description of how it was timed
- Hardware and toolchain are not stated

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> **TLDR: For semaphore circuit (depth 30) `circom-witness-rs` is ~25x faster than wasm and ~10x faster than native c++ version.**
>
> — [github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c…](https://github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c228644d0b29132e47/README.md)

> With `circom-witness-rs`: ``` witness_30              time:   [993.84 µs 996.62 µs 999.42 µs] ```
>
> — [github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c…](https://github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c228644d0b29132e47/README.md)

> witness_30              time:   [24.630 ms 24.693 ms 24.759 ms]
>
> — [github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c…](https://github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c228644d0b29132e47/README.md)

> With native c++ witness generator from circom: `9.640ms`
>
> — [github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c…](https://github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c228644d0b29132e47/README.md)

> In the example of Semaphore the binary size is reduced from `1.3MB` (`semaphore.wasm`) to `350KB` (`graph.bin`).
>
> — [github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c…](https://github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c228644d0b29132e47/README.md)

> The native C++ generator, though faster, depends on x86 assembly for field operations, rendering it impractical for use on other platforms
>
> — [github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c…](https://github.com/philsippl/circom-witness-rs/blob/5121bdc66d25052e58bf92c228644d0b29132e47/README.md)

</details>

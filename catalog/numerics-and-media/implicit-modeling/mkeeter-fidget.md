# Fidget (implicit surface JIT and interpreter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Implicit surfaces and solid modeling](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Implicit-surface evaluation with tape simplification and a hand-written JIT; it rendered a model 2.7x-2.8x faster than libfive on an M1 Max (2023 numbers).

| | |
|---|---|
| **Beats** | libfive (C++ interpreter by the same author), with MPR on a GTX 1080 Ti GPU as a reference point |
| **Claimed result** | Rasterizing one model, libfive vs Fidget VM vs Fidget JIT on an M1 Max CPU: 1024³ 66.8 ms, 61.7 ms, 23.6 ms; 1536³ 127 ms, 112 ms, 45.4 ms; 2048³ 211 ms, 184 ms, 77.4 ms; MPR on a GTX 1080 Ti GPU 22.6, 39.3 and 60.6 ms. The JIT is 2.8x, 2.8x and 2.7x faster than libfive and the VM 1.08x to 1.15x (derived from page data) |
| **Workload** | Rasterizing a depth-and-normals image of one complex closed-form implicit model at 1024³, 1536³ and 2048³ resolution |
| **Metric** | time |
| **Hardware** | Apple M1 Max CPU (libfive and Fidget); NVIDIA GTX 1080 Ti (MPR) |
| **Measured** | 2023-01 |
| **Last commit** | 2026-12-06 |
| **Platforms** | JIT on aarch64 and x86_64 (macOS, Linux, Windows); interpreter only on wasm32 |
| **Install** | cargo add fidget |
| **Links** | [repository](https://github.com/mkeeter/fidget) · [documentation](https://docs.rs/fidget) · [benchmark](https://github.com/mkeeter/fidget/blob/127def231c87d0e66d0726a0c300b5b2f424442a/README.md) |

## Verdict

Rasterizing the same model, Fidget's JIT was 2.7x-2.8x faster than libfive on an M1 Max and close to the GPU renderer MPR, and its interpreter was 1.08x-1.15x faster than libfive. The README calls them rough numbers, and they date from January 2023.

**Why tier C:** First-party (Fidget and libfive share an author); CPU and GPU are named, but there is no benchmark script for the comparison, no toolchain and no date beyond the January 2023 commit.

## Use it when

- Rendering or meshing complex closed-form implicit models (CAD, SDF art) on the CPU
- You want libfive-style tape simplification from Rust with a faster evaluator

## Skip it when

- You need a mature modeling toolkit: the README says Fidget's meshing is much less battle-tested than libfive's and it has only a debug GUI
- Targets without the JIT (wasm32), where only the interpreter, about libfive's speed, is available

## How it is fast

Expressions are flattened into straight-line tapes, and interval evaluation over regions of space prunes branches (min/max) that cannot matter there, so most of the image is evaluated with much shorter tapes. The JIT emits aarch64 and x86_64 machine code directly from the tape, with SIMD evaluation of 4 (ARM) or 8 (x86) f32 values at a time, instead of dispatching each operation through an interpreter loop as libfive does.

## What it costs

- The JIT is hand-written for two architectures and uses unsafe generated code
- A research-driven project: APIs still change between 0.x releases

## Problems with the evidence

- Numbers from January 2023, described by the author as rough; Fidget has changed substantially since
- No published script for the libfive comparison, no toolchain, OS or build flags
- MPR runs on a different machine (GPU), so the JIT-vs-MPR comparison is only indicative

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Fidget's native JIT makes it _blazing fast_. For example, here are rough benchmarks rasterizing
>
> — [github.com/mkeeter/fidget/blob/127def231c87d0e66d0726a0c300b5b2f424…](https://github.com/mkeeter/fidget/blob/127def231c87d0e66d0726a0c300b5b2f424442a/README.md)

> Size  | `libfive` | MPR     | Fidget (VM) | Fidget (JIT) ------|-----------|---------|-------------|--------------- 1024³ | 66.8 ms   | 22.6 ms | 61.7 ms     | 23.6 ms 1536³ | 127 ms    | 39.3 ms | 112 ms      | 45.4 ms 2048³ | 211 ms    | 60.6 ms | 184 ms      | 77.4 ms
>
> — [github.com/mkeeter/fidget/blob/127def231c87d0e66d0726a0c300b5b2f424…](https://github.com/mkeeter/fidget/blob/127def231c87d0e66d0726a0c300b5b2f424442a/README.md)

> `libfive` and Fidget are running on an M1 Max CPU; MPR is running on a GTX 1080 Ti GPU.  We see that Fidget's interpreter is slightly better than `libfive`, and Fidget's JIT is _nearly_ competitive with the GPU-based MPR.
>
> — [github.com/mkeeter/fidget/blob/127def231c87d0e66d0726a0c300b5b2f424…](https://github.com/mkeeter/fidget/blob/127def231c87d0e66d0726a0c300b5b2f424442a/README.md)

> A _very fast_ JIT compiler, with hand-written `aarch64` and `x86_64` routines
>
> — [github.com/mkeeter/fidget/blob/127def231c87d0e66d0726a0c300b5b2f424…](https://github.com/mkeeter/fidget/blob/127def231c87d0e66d0726a0c300b5b2f424442a/README.md)

> For example, it only includes a debug GUI, and its meshing is much less battle-tested than `libfive`.
>
> — [github.com/mkeeter/fidget/blob/127def231c87d0e66d0726a0c300b5b2f424…](https://github.com/mkeeter/fidget/blob/127def231c87d0e66d0726a0c300b5b2f424442a/README.md)

</details>

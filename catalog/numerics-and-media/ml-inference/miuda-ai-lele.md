# lele (ahead-of-time ONNX-to-Rust inference)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Compiles ONNX models to Rust ahead of time; beats single-threaded ONNX Runtime on Apple Silicon (1.3-3x) but wins only 2 of 7 models on an AVX-512 EPYC.

| | |
|---|---|
| **Beats** | ONNX Runtime 1.x on the CPU execution provider, restricted to one thread (intra_op_num_threads=1) |
| **Claimed result** | Newest same-machine table, real-time factor or seconds per image, lower is better, ORT vs lele: silero x86 0.0025 vs 0.0012, arm 0.0029 vs 0.0015; sensevoice int8 x86 0.0202 vs 0.028 steady (lele slower), arm 0.1249 vs 0.054; supertonic 2 x86 0.078 vs 0.078, arm 0.151 vs 0.065; tiny-voca x86 0.011 vs ~0.05 (lele slower); yolo26 int8 x86 15.8 vs 42.1 (lele slower); yolo26n-seg x86 2.18 vs 1.03. README: on Apple Silicon 'lele's AOT fused kernels win every measured model (2.3x on sensevoice, 2.3x on supertonic, 1.9x on silero)'. Older Apple M2 Pro table: Silero VAD 1.31x, SenseVoice 1.15x, Supertonic 2 3.03x, Yolo26 1.32x, Yolo26n-Seg 1.95x, PP-OCRv6 DET 1.02x. The forum post: '1.7x faster inference than ONNX Runtime for Silero VAD' |
| **Workload** | Steady-state inference of speech (Silero VAD, SenseVoice, Zipformer), text-to-speech (Supertonic, MOSS-TTS-Nano), OCR (PP-OCR) and detection (YOLO26) models compiled by lele into Rust, against the same ONNX models in ONNX Runtime, single thread on both sides; speech models report real-time factor after warm-up, vision models time per image. |
| **Metric** | real-time factor and latency |
| **Hardware** | An AMD EPYC host (x86) and Apple Silicon (Apple M2 Pro for the reference table; the aarch64 machine in the newer table is not named) |
| **Toolchain** | Nightly rustc (rust-toolchain.toml), release profile with thin LTO, codegen-units 1, opt-level 3; ONNX Runtime 1.x with one intra-op and one inter-op thread |
| **Measured** | 2026-12-07 |
| **Last commit** | 2026-12-09 |
| **Platforms** | x86_64 (AVX2), aarch64 (NEON) and WebAssembly SIMD128 |
| **Install** | Build from the repository; models are compiled to Rust code ahead of time |
| **Links** | [repository](https://github.com/miuda-ai/lele) · [benchmark](https://github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87278/README.md) |

## Verdict

Against single-threaded ONNX Runtime, lele wins on ARM: Silero VAD at about 1.3-1.9x, and the README's M2 Pro table has it ahead on all eight models it compares (1.02x to 3.03x). On the x86 EPYC host it wins two of seven models, ties two and loses three, by up to about 4.5x on tiny-voca, because ORT's MLAS uses AVX-512/VNNI there. The README's two ARM tables also disagree with each other, and ORT was held to one thread, which is not how it is usually deployed.

**Why tier C:** First-party; the generated examples, run scripts and benches are in the repository, but the ORT version is only '1.x', the x86 host is just 'this EPYC host', the aarch64 machine behind the newer table is unnamed, and the two ARM tables can't both describe the same setup.

## Use it when

- Small speech and vision models on ARM or in the browser, where a pure-Rust, dependency-free binary matters more than peak x86 throughput
- Deployments that run one inference thread per stream and can't ship the ONNX Runtime C++ library

## Skip it when

- x86 servers with AVX-512/VNNI: ORT's MLAS kernels were faster on sensevoice, tiny-voca and yolo26 int8
- Models outside the handful of supported examples: each needs the compiler to support its operators
- You run ORT multi-threaded; no multi-threaded comparison is published

## How it is fast

Each ONNX graph is turned into specialised Rust code at build time, with shapes pinned, operators fused (Conv+Add bias, Conv+Relu, GELU) and buffers allocated statically, and hand-written NEON, AVX2 and WASM SIMD kernels (including int8 SDOT GEMV on ARM); there is no graph interpreter or operator dispatch at run time.

## What it costs

- Ahead-of-time compilation per model: a model change means regenerating and rebuilding Rust code
- Hand-written kernels per ISA; x86 currently tops out at AVX2 (plus AVX-VNNI for one layout)

## Problems with the evidence

- Two README tables for ARM disagree: Silero VAD is 1.31x on the M2 Pro table and 1.9x in the newer table, where ORT's SenseVoice RTF is 0.1249 against 0.0294 in the older one
- ONNX Runtime was pinned to one thread; its default uses all cores
- The forum headline (1.7x on Silero VAD) has since been replaced by other figures
- Recent notes in the README mention silent mis-execution bugs fixed in convolution codegen, so older numbers may have come from incorrect outputs

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> All example packages build and run on both platforms (single thread, release, steady-state). Wall-clock sweeps and same-machine ORT 1.x baselines (intra_op=1) below.
>
> — [github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87…](https://github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87278/README.md)

> | model | ORT x86 | lele x86 | ORT arm | lele arm | |---|---|---|---|---| | silero | 0.0025 | **0.0012** ✅ | 0.0029 | **0.0015** ✅ | | sensevoice (int8) | **0.0202** ❌ | 0.083 single / 0.028 steady | 0.1249 | **0.054** ✅ | | supertonic 2 | **0.078** ❌ | 0.078 ≈parity | 0.151 | **0.065** ✅ | | tiny-voca | **0.011** ❌ | ~0.05 | — | — | | yolo26 (int8) | **15.8** ❌ | 42.1 | — | — | | yolo26n-seg | **…
>
> — [github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87…](https://github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87278/README.md)

> Where lele loses today, it loses on **x86 only**, and the pattern is consistent: ORT's MLAS dispatches AVX-512 / VNNI on this EPYC host while lele's portable-SIMD kernels are AVX2-only, so int8 QDQ graphs (sensevoice, yolo26) and f32 transformer GEMMs (tiny-voca) fall behind. On Apple Silicon — where both runtimes ride plain NEON — lele's AOT fused kernels win every measured model (2.3x on sensevo…
>
> — [github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87…](https://github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87278/README.md)

> Reference measurements, single thread, Apple M2 Pro, against ONNX Runtime (CPU, `intra_op_num_threads=1`, `inter_op_num_threads=1`).
>
> — [github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87…](https://github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87278/README.md)

> | **Silero VAD** | RTF 0.002882 | RTF 0.0022 | **1.31x** | | **SenseVoice** | RTF 0.0294 | RTF 0.0256 | **1.15x** | | **Supertonic 2** | RTF 0.1667 | RTF 0.0550 | **3.03x** |
>
> — [github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87…](https://github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87278/README.md)

> | **Yolo26** | 704.50 ms | 534.97 ms | **1.32x** | | **Yolo26n-Seg** | 126.51 ms | 64.82 ms | **1.95x** |
>
> — [github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87…](https://github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87278/README.md)

> | **PP-OCRv6 DET** | 47.78 ms | 46.83 ms | **1.02x** |
>
> — [github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87…](https://github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87278/README.md)

> Two silent-execution bugs fixed this pass affected any conv run on the mis-compiled shapes
>
> — [github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87…](https://github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87278/README.md)

> On Apple Silicon, lele achieves 1.7x faster inference than ONNX Runtime for Silero VAD.
>
> — [users.rust-lang.org/t/lele-bare-metal-ml-inference-engine-in-pure-r…](https://users.rust-lang.org/t/lele-bare-metal-ml-inference-engine-in-pure-rust-compile-onnx-into-rust/138195)

> channel = "nightly"
>
> — [github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87…](https://github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87278/rust-toolchain.toml)

> [profile.release] debug = true lto = "thin" codegen-units = 1 opt-level = 3
>
> — [github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87…](https://github.com/miuda-ai/lele/blob/7867e560b4fc540cda6e46374c2a782e3bf87278/Cargo.toml)

</details>

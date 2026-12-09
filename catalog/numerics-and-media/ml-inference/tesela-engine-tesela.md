# Tesela (Rust CPU inference engine for ONNX models and document OCR, PyPI: tesela)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (AVX-512/AVX2 kernels; PyO3 extension)` · `Apache-2.0` · 🟢 active

> A Rust CPU ONNX/OCR engine that edges ONNX Runtime on 8 threads, loses to OpenVINO, and wins whole OCR pages through a native pipeline.

| | |
|---|---|
| **Beats** | ONNX Runtime 1.31 and OpenVINO 2026.4 per model; LegereOCR's Python pipeline on ONNX Runtime/OpenVINO and PaddleOCR for full pages |
| **Claimed result** | per model (Tesela/rival, <1 faster): ORT f32 0.978 (1 thread), 0.871 (8 threads); OpenVINO f32 1.096 / 1.220 (slower); full page 0.294 vs 0.739 s/page (LegereOCR + ONNX Runtime) and 0.650 (OpenVINO) |
| **Workload** | Inference on 18 public ONNX models; full OCR page (detection, recognition, orientation, unwarping) |
| **Metric** | geometric-mean time ratio; median seconds per page |
| **Hardware** | AMD Ryzen 9 9900X (Zen 5), 96 GB |
| **OS** | Windows |
| **Toolchain** | Rust 1.89+; ONNX Runtime 1.31, OpenVINO 2026.4 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Windows x64 and Linux x64 wheels; CPU only |
| **Install** | pip install tesela |
| **Links** | [repository](https://github.com/tesela-engine/tesela) · [documentation](https://pypi.org/project/tesela/) · [benchmark](https://github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a9010d9ef3c5b5/README.md#results) |

## Verdict

The per-model table is a geometric mean of Tesela time divided by rival time over 18 public ONNX models, so below 1 means Tesela is faster. It shows a modest edge over ONNX Runtime: 0.978 on 1 thread (9/18 models) and 0.871 on 8 threads (15/18) with both in f32. It shows a clear loss to OpenVINO: 1.096 and 1.220 in f32, 1.188 and 1.303 in bf16. The 0.619 against ONNX Runtime compares Tesela in bf16 with ORT in f32, a precision mismatch. The headline full-page figure, 0.294 s against 0.739 s for LegereOCR on ONNX Runtime, sets the all-native Tesela binary against LegereOCR's Python pipeline. It therefore includes pipeline and Python overhead, not just the engine, and the pages come from a partly private corpus. Rounds are interleaved with pinned CPU affinity, but the README says the machine was not idle and no result files are committed (evidencia/ is git-ignored). The authors spell out these limits themselves, including that LegereOCR's own run gives Tesela more memory, not less.

**Why tier C:** First-party; per-model scripts and pinned public models with stated hardware, but no committed results, a non-idle machine and a private page corpus for the headline.

## Use it when

- You need CPU document OCR without Python, ONNX Runtime or Paddle at run time

## Skip it when

- You run general ONNX models and can use OpenVINO, which was faster on most models

## How it is fast

Compiles ONNX graphs into a plan with fused convolution, MatMul, attention and elementwise kernels on AVX-512/AVX2, and runs the full OCR page natively.

## What it costs

- Early 0.0.2 release; CLI must be built from source; partial INT8 support

## Problems with the evidence

- Machine not idle
- bf16 vs f32 rows mix precisions
- Full-page pages partly private; results not committed

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Measured on a Ryzen 9 9900X (Zen 5), 96 GB, Windows, against ONNX Runtime 1.31 and OpenVINO 2026.4, all classes in the same run.
>
> — [github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a901…](https://github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a9010d9ef3c5b5/README.md)

> machine was not idle, so timings are indicative
>
> — [github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a901…](https://github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a9010d9ef3c5b5/README.md)

> | ONNX Runtime, both f32 | 0.978 | 9/18 | 0.871 | 15/18 |
>
> — [github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a901…](https://github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a9010d9ef3c5b5/README.md)

> | ONNX Runtime f32, Tesela bf16 | 0.619 | 18/18 | 0.596 | 17/18 |
>
> — [github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a901…](https://github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a9010d9ef3c5b5/README.md)

> | OpenVINO, both f32 | 1.096 | 4/17 | 1.220 | 4/17 |
>
> — [github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a901…](https://github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a9010d9ef3c5b5/README.md)

> | OpenVINO, both bf16 | 1.188 | 4/17 | 1.303 | 3/17 |
>
> — [github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a901…](https://github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a9010d9ef3c5b5/README.md)

> | Latency, s/page | 0.294 | 0.344 | 0.650 | 0.739 | 0.799 |
>
> — [github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a901…](https://github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a9010d9ef3c5b5/README.md)

> The 0.294 s above is the `tesela` binary alone
>
> — [github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a901…](https://github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a9010d9ef3c5b5/README.md)

> so there Tesela uses more memory, not less
>
> — [github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a901…](https://github.com/tesela-engine/tesela/blob/fae42e98ea9341faf2b76c9e07a9010d9ef3c5b5/README.md)

</details>

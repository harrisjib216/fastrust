# RustO! (pure-Rust OCR on PaddleOCR models, against Python PaddleOCR)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT (model weights under their own licences)` · 🟢 active

> Pure-Rust OCR on PaddleOCR models: far smaller binary and memory, but with the same model its published latency is 1.8x Python PaddleOCR's.

| | |
|---|---|
| **Beats** | Python PaddleOCR running the same PP-OCRv6 Tiny models in-process (and RapidOCR on ONNX Runtime, Tesseract 5) |
| **Claimed result** | Intel Core i7-1185G7, OmniDocBench, mean latency per page: RustO NN + PP-OCRv6 Tiny 1,127.7 ms vs Python PaddleOCR + PP-OCRv6 Tiny 628.7 ms vs RapidOCR 1,030.1 ms; RustO NN + Indra OCR 582.9 ms; full pipeline RustO + Indra Order 599.9 ms vs PaddleOCR + PP-Structure 20,676.5 ms. Peak RSS 307.9 MB vs 696.2 MB |
| **Workload** | Text detection and recognition, and full layout plus reading-order pipelines, over OmniDocBench pages (papers, textbooks, newspapers, slides, exams) |
| **Metric** | mean latency per page, peak RSS, 1 - normalized edit distance |
| **Hardware** | 11th Gen Intel Core i7-1185G7 @ 3.00GHz (8 logical cores), 37.9 GB RAM |
| **OS** | Linux 7.0.0-43-generic (x86_64) |
| **Toolchain** | Python 3.12.13 for the Python engines |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Rust crate and CLI with Python, Node, React Native, Dart/Flutter, .NET, Swift and Android bindings; WASM |
| **Install** | cargo add rusto-rs, or pip install rusto |
| **Links** | [repository](https://github.com/byrizki/rusto-rs) · [documentation](https://docs.rs/rusto-rs) · [benchmark](https://github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c85ab738/benchmarks/omnidocbench/OMNIDOCBENCH_EVALUATION_REPORT.md) |

## Verdict

With the same PP-OCRv6 Tiny models on OmniDocBench, RustO's default rusto-nn runtime averaged 1,127.7 ms per page against Python PaddleOCR's 628.7 ms, about 1.8x slower (derived from page data). Its faster rows change the model (Indra OCR, 582.9 ms) or compare its heuristic reading order with PaddleOCR's much heavier PP-Structure layout pipeline (599.9 ms vs 20,676.5 ms). The harness also handicaps RustO, launching its CLI as a new process for every page while the Python engines keep their models loaded, so the true like-for-like gap is unknown; what the data supports is much smaller binaries and memory, not speed.

**Why tier C:** First-party; the evaluation scripts, CPU, memory and Python version are published, but RustO is timed per page as a fresh process while the Python engines are timed in-process, so the latency columns do not measure the same thing.

## Skip it when

- You expect it to be faster than PaddleOCR on the same model: the published numbers show the opposite
- You need the highest accuracy on complex layouts

## How it is fast

It runs PaddleOCR detection and recognition networks on its own pure-Rust MNN-format runtime with AVX-512/AVX2/NEON kernels (or RTen), with no Python, PaddlePaddle or OpenCV; the speed it shows over PaddleOCR comes from a different, lighter model (Indra OCR) or a lighter layout pipeline.

## Problems with the evidence

- RustO rows include process start and model load per page; Python rows do not
- Indra OCR weights carry a modified OpenRAIL-M licence

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | **RustO NN + PP-OCRv6 Tiny (FP32, Default)** | `rusto-nn` | **2.9 MB** | 5.9 MB | 1,127.7 ms | 307.9 MB | **46.53%** |
>
> — [github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c8…](https://github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c85ab738/README.md)

> | Python PaddleOCR + PP-OCRv6 Tiny | PaddlePaddle | 120.1 MB | 6.1 MB | 628.7 ms | 696.2 MB | 45.33% | | Python RapidOCR + PP-OCRv6 Tiny | ONNX Runtime | 22.7 MB | 6.1 MB | 1,030.1 ms | 395.8 MB | 44.84% |
>
> — [github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c8…](https://github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c85ab738/README.md)

> | **RustO NN + Indra OCR** *(opt-in)* | `rusto-nn` | **2.9 MB** | 5.4 MB | **582.9 ms** | 188.0 MB | 45.70% |
>
> — [github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c8…](https://github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c85ab738/README.md)

> | **RustO NN + Indra Order** *(opt-in)* | **599.9 ms** | **184.6 MB** | **63.90%** |
>
> — [github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c8…](https://github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c85ab738/README.md)

> | Python PaddleOCR + PP-Structure (PicoDet) | 20,676.5 ms | 929.6 MB | 57.18% |
>
> — [github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c8…](https://github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c85ab738/README.md)

> (`11th Gen Intel Core i7-1185G7 @ 3.00GHz`, 8 logical cores, 37.9 GB RAM, Linux x86_64)
>
> — [github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c8…](https://github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c85ab738/README.md)

> t0 = time.perf_counter()             res = subprocess.run(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)             elapsed_ms = (time.perf_counter() - t0) * 1000.0
>
> — [github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c8…](https://github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c85ab738/benchmarks/omnidocbench/run_full_benchmark.py)

> t0 = time.perf_counter()             try:                 res = ocr.ocr(str(img_path), cls=False)
>
> — [github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c8…](https://github.com/byrizki/rusto-rs/blob/b9143728a81bb1f55bbabea995ba7324c85ab738/benchmarks/omnidocbench/run_full_benchmark.py)

</details>

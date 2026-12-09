# ftfy-rs (Rust port of ftfy's text-repair pipeline for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, abi3)` · `Apache-2.0` · 🟢 active

> ftfy's mojibake repair and normalization reimplemented in Rust, about 11-14x faster per document with identical output.

| | |
|---|---|
| **Beats** | ftfy 6.3.1 (pure Python) |
| **Claimed result** | Clean ASCII 100 KB: 4.50 ms vs 0.14 ms (31.8x); mojibake 500 KB: 276.96 ms vs 19.68 ms (14.1x); multilingual UTF-8: 16.64 ms vs 1.18 ms (14.1x); heavy multi-layer mojibake: 11.77 ms vs 1.06 ms (11.1x); 2,000-doc batch: 14.6x as a fix_text loop, 33.5x with threaded fix_text_batch |
| **Workload** | fix_text on synthetic clean, multilingual and mojibake documents (50-500 KB) and a batch of 2,000 short mixed documents |
| **Metric** | median of 9 runs after warm-up |
| **Hardware** | Apple Silicon (Darwin arm64; model not stated) |
| **OS** | macOS |
| **Toolchain** | --release fat-LTO build; Python 3.14.10 |
| **Last commit** | 2026-12-06 |
| **Platforms** | abi3 wheels for CPython 3.9-3.14 |
| **Install** | pip install ftfy-rs |
| **Links** | [repository](https://github.com/brixtonpham/ftfy-rs) · [documentation](https://pypi.org/project/ftfy-rs/) · [benchmark](https://github.com/brixtonpham/ftfy-rs/blob/856d4bf83b4738cea07d507f6452c8706fbd45d2/README.md) |

## Verdict

Single-call fix_text is 11.1x-14.1x faster on mojibake and multilingual documents and 31.8x on clean ASCII, with every timed workload asserting identical output and upstream ftfy's tests passing. The 33.5x batch figure uses fix_text_batch on Rust worker threads against a single-threaded ftfy loop; the same batch through a plain fix_text loop is 14.6x. Corpora are synthetic and repetitive, so real-document gains may differ somewhat.

**Why tier A:** First-party, but the benchmark script is public, asserts output equality, and the README states ftfy 6.3.1, Python 3.14.10, a fat-LTO release build and Apple Silicon arm64 (chip model not named).

## Use it when

- Cleaning scraped text or RAG ingestion corpora at volume

## Skip it when

- You clean small amounts of text where ftfy's milliseconds don't matter
- You depend on ftfy features outside the ported pipeline

## How it is fast

Badness scoring, charmap probing, entity unescaping, control-character stripping and Unicode normalization run as Rust passes over the string, avoiding Python's per-line regex match objects, segment slices and repeated allocations; the batch API releases the GIL across worker threads.

## What it costs

- Young port (0.1.x) of a heuristic library; behaviour tracks ftfy 6.3.1

## Problems with the evidence

- 33.5x batch figure is multi-threaded against a single-threaded loop
- Synthetic, repetitive benchmark corpora

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Measured against upstream `ftfy` v6.3.1 on Apple Silicon (`Darwin arm64`, Python 3.14.10, `--release` fat-LTO build). Every workload asserts exact output equality (`rs_out == py_out`) before timing.
>
> — [github.com/brixtonpham/ftfy-rs/blob/856d4bf83b4738cea07d507f6452c87…](https://github.com/brixtonpham/ftfy-rs/blob/856d4bf83b4738cea07d507f6452c8706fbd45d2/README.md)

> | Clean ASCII corpus (fast path) | 100.0 KB | 4.50 ms | **0.14 ms** | **31.8x** | | Batch 2,000 mixed RAG docs (`fix_text_batch`) | 257.1 KB | 48.83 ms | **1.46 ms** | **33.5x** | | Batch 2,000 mixed RAG docs (loop `fix_text`) | 257.1 KB | 48.05 ms | **3.30 ms** | **14.6x** | | Clean multilingual UTF-8 corpus | 99.8 KB | 16.64 ms | **1.18 ms** | **14.1x** | | Mojibake web/RAG document (500 KB) | 4…
>
> — [github.com/brixtonpham/ftfy-rs/blob/856d4bf83b4738cea07d507f6452c87…](https://github.com/brixtonpham/ftfy-rs/blob/856d4bf83b4738cea07d507f6452c8706fbd45d2/README.md)

> | Heavily corrupted multi-layer mojibake | 50.0 KB | 11.77 ms | **1.06 ms** | **11.1x** |
>
> — [github.com/brixtonpham/ftfy-rs/blob/856d4bf83b4738cea07d507f6452c87…](https://github.com/brixtonpham/ftfy-rs/blob/856d4bf83b4738cea07d507f6452c8706fbd45d2/README.md)

> lambda: [ftfy.fix_text(d) for d in batch_2k],             lambda: ftfy_rs.fix_text_batch(batch_2k),
>
> — [github.com/brixtonpham/ftfy-rs/blob/856d4bf83b4738cea07d507f6452c87…](https://github.com/brixtonpham/ftfy-rs/blob/856d4bf83b4738cea07d507f6452c8706fbd45d2/benchmarks/bench.py)

> | Upstream `rspeer/python-ftfy` v6.3.1 (`test_bytes`, `test_characters`, `test_cli`, `test_encodings`, `test_entities`, `test_examples_in_json`) | **336 / 336 passed (100%)**
>
> — [github.com/brixtonpham/ftfy-rs/blob/856d4bf83b4738cea07d507f6452c87…](https://github.com/brixtonpham/ftfy-rs/blob/856d4bf83b4738cea07d507f6452c8706fbd45d2/README.md)

</details>

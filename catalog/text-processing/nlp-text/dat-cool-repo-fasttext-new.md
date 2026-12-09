# fasttext-new (pure-Rust drop-in replacement for the fasttext Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, based on the fasttext crate)` · `MIT OR Apache-2.0` · 🟢 active

> A maintained, pure-Rust replacement for the archived fasttext package with bit-identical predictions, 1.2x faster on one thread and up to ~4x with batch threads.

| | |
|---|---|
| **Beats** | The C++ fastText Python package (fasttext-numpy2 0.10.4, predict(list), single-threaded) |
| **Claimed result** | lid.176.bin, 672,499 web documents: 7,870 docs/s on 1 thread vs C++ 6,454 (1.2x); 18,230 docs/s on 4 threads (2.8x); lid.176.ftz: 11,640 on 4 threads vs 2,803 (4.2x, 1 thread not measured) |
| **Workload** | Language identification (lid.176.bin / .ftz) over 2.9 GB of FineWeb / FineWeb-2 documents in 17 languages, 4.4 KB average |
| **Metric** | documents per second; peak RSS of the Python process |
| **Hardware** | GitHub-hosted ubuntu-latest runner, 4 vCPUs |
| **OS** | Ubuntu (GitHub Actions) |
| **Toolchain** | fasttext-numpy2 0.10.4 as the C++ reference |
| **Last commit** | 2026-10-07 |
| **Platforms** | abi3 wheels for Linux x86_64/aarch64, macOS x86_64/arm64, Windows x86_64; free-threaded 3.14t |
| **Install** | pip install fasttext-new |
| **Links** | [repository](https://github.com/dat-cool-repo/fasttext-new) · [documentation](https://pypi.org/project/fasttext-new/) · [benchmark](https://github.com/dat-cool-repo/fasttext-new/blob/e33f88cfb23979dae5b9ff9509629cdfe967115e/README.md#benchmarks) |

## Verdict

The README separates single-thread and multi-thread results. On one thread fasttext-new's predict_batch is 1.2x faster than the C++ package on 672,499 real web documents with lid.176.bin (7,870 vs 6,454 docs/s), with bit-identical top-1 labels and probabilities. The bigger figures (2.8x on .bin, 4.2x on .ftz) use 4 threads against C++'s single-threaded predict, and the .ftz single-thread case was not measured. Memory is the same (603 / 594 MB).

**Why tier A:** First-party, with a public script on a named GitHub runner (4 vCPUs), a pinned C++ reference version, a large real corpus and exact parity checks; no date is given and the short-line benchmark is left to the reader.

## Use it when

- You depend on the archived fasttext package and need maintained wheels (NumPy 2, Python 3.14t)
- You score large batches of documents for language ID and can use several cores

## Skip it when

- You need a big single-thread speedup: it is 1.2x

## How it is fast

The same model math in Rust, plus predict_batch that scores a list of texts across cores with the GIL released.

## What it costs

- New 0.1.0 package; training speed is not benchmarked in the README

## Problems with the evidence

- 2.8x and 4.2x compare 4 threads with single-threaded C++ predict

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | lid.176.bin | 6,454 (28 MB/s) | 7,870 (34 MB/s) | **18,230** (80 MB/s) | 603 / 594 MB | | lid.176.ftz | 2,803 (12 MB/s) | not measured | **11,640** (51 MB/s) | 435 / 431 MB |
>
> — [github.com/dat-cool-repo/fasttext-new/blob/e33f88cfb23979dae5b9ff95…](https://github.com/dat-cool-repo/fasttext-new/blob/e33f88cfb23979dae5b9ff9509629cdfe967115e/README.md)

> `bench/real_agreement.py` on a GitHub-hosted `ubuntu-latest` runner (4 vCPUs). C++ is `fasttext-numpy2` 0.10.4 `predict(list)`; fasttext-new is `predict_batch`.
>
> — [github.com/dat-cool-repo/fasttext-new/blob/e33f88cfb23979dae5b9ff95…](https://github.com/dat-cool-repo/fasttext-new/blob/e33f88cfb23979dae5b9ff9509629cdfe967115e/README.md)

> On real web documents, faster than the C++ package on a single thread (1.2x with `lid.176.bin`), plus `predict_batch`, which scores a list of texts on all cores with the GIL released (2.8x with 4 threads on `.bin`, 4.2x on `.ftz`).
>
> — [github.com/dat-cool-repo/fasttext-new/blob/e33f88cfb23979dae5b9ff95…](https://github.com/dat-cool-repo/fasttext-new/blob/e33f88cfb23979dae5b9ff9509629cdfe967115e/README.md)

> the top-1 label and probability are bit-identical on 672,499 real web documents (2.9 GB of FineWeb / FineWeb-2 text in 17 languages).
>
> — [github.com/dat-cool-repo/fasttext-new/blob/e33f88cfb23979dae5b9ff95…](https://github.com/dat-cool-repo/fasttext-new/blob/e33f88cfb23979dae5b9ff9509629cdfe967115e/README.md)

</details>

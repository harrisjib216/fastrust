# zlib-rs (Python bindings to the zlib-rs crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3) with a Python wrapper` · `MIT` · 🟢 active

> PyO3 bindings to the pure-Rust zlib-rs crate with a zlib-module API, whose up-to-22x headline is repetitive-text compression against Python 3.12's classic zlib on Windows.

| | |
|---|---|
| **Beats** | CPython's built-in zlib module (Python 3.12 on Windows, which bundled classic zlib) |
| **Claimed result** | Compression, level 6: 1 MB 6.45 ms vs 401.4 us (16.1x), 10 MB 94.60 ms vs 4.22 ms (22.4x); 64 KB 4.6x, 1 KB 3.1x; level 1: 1 KB 1.2x, 64 KB 2.5x. Decompression 1.8x-3.4x (10 MB level 1: 11.99 ms vs 5.86 ms, 2.0x). Checksums: crc32 1 MB 814.8 us vs 48.3 us (16.9x), adler32 1 MB 11.0x |
| **Workload** | One-shot zlib.compress/decompress and adler32/crc32 on 1 KB to 10 MB buffers built by repeating a four-sentence English string; median of 10 runs after 2 warmups |
| **Metric** | median time per call |
| **Hardware** | not stated |
| **OS** | Windows |
| **Toolchain** | Python 3.12; release profile lto = "fat", codegen-units = 1, plus target-cpu=native per the README; pyo3 0.28, zlib-rs 0.6 |
| **Last commit** | 2026-02-19 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install zlib-rs |
| **Links** | [repository](https://github.com/farhaanaliii/zlib-rs-python) · [documentation](https://pypi.org/project/zlib-rs/) · [benchmark](https://github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9efd43bfa7ef84728ab5/README.md) |

## Verdict

The 16-22x compression figures are level-6 compression of a 4-sentence string repeated to 1-10 MB, measured only on Windows with Python 3.12, whose bundled zlib was classic zlib; decompression is 1.8-3.4x and small-input compression 1.2-4.6x. Python 3.14 switched its Windows builds to zlib-ng, so the headline comparison no longer describes the current default there, and the README's target-cpu=native build is not what the PyPI wheels use.

**Why tier C:** First-party. The benchmark script is in the repository and the README states Windows, Python 3.12 and the release flags, but not the CPU, the zlib version CPython was linked against, or the date; no output sizes are compared.

## Use it when

- You are on Python 3.13 or older on Windows and compress or checksum large buffers in a hot loop
- You want zlib-ng-class speed through a zlib-shaped API without building zlib-ng yourself

## Skip it when

- You are on Python 3.14+ on Windows, where the built-in zlib module is already zlib-ng
- Your data is not highly repetitive text: the 16-22x figures come from a 4-sentence string repeated to megabytes
- You need byte-identical output to CPython's zlib for caching or signatures

## How it is fast

Calls into zlib-rs, the Rust port of zlib-ng's SIMD-accelerated deflate, crc32 and adler32, instead of the classic zlib that CPython's Windows builds bundled before 3.14; the bindings add little beyond buffer handling.

## What it costs

- A compiled wheel instead of a built-in module
- A separate import (zlib_rs) rather than a transparent replacement for zlib

## Problems with the evidence

- Only Windows numbers are published; Linux distributions often link CPython against a system zlib or zlib-ng, which changes the baseline
- The input is a short English passage repeated to 1-10 MB, which favours fast match finding far more than mixed real data
- The README cites target-cpu=native, but the release profile in Cargo.toml does not set it and the PyPI wheels are built without it
- Compressed sizes are not reported, so speed is not compared at equal ratio

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> A high-performance, memory-safe Python binding for the [zlib-rs](https://github.com/trifectatechfoundation/zlib-rs) Rust crate. Up to **22x faster** than CPython's built-in `zlib` module.
>
> — [github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9ef…](https://github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9efd43bfa7ef84728ab5/README.md)

> All benchmarks measured on Windows, Python 3.12, with release optimizations (`lto = "fat"`, `codegen-units = 1`, `target-cpu=native`).
>
> — [github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9ef…](https://github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9efd43bfa7ef84728ab5/README.md)

> | 1 KB | 1 | 57.2 us | 46.3 us | 1.2x faster | | 1 KB | 6 | 62.6 us | 20.0 us | 3.1x faster | | 64 KB | 1 | 155.6 us | 63.2 us | 2.5x faster | | 64 KB | 6 | 398.1 us | 86.3 us | 4.6x faster | | 1 MB | 6 | 6.45 ms | 401.4 us | **16.1x faster** | | 10 MB | 6 | 94.60 ms | 4.22 ms | **22.4x faster** |
>
> — [github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9ef…](https://github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9efd43bfa7ef84728ab5/README.md)

> | 1 KB | 1 | 4.4 us | 2.3 us | 1.9x faster | | 64 KB | 9 | 50.5 us | 15.0 us | 3.4x faster | | 1 MB | 6 | 1.18 ms | 664.0 us | 1.8x faster | | 10 MB | 1 | 11.99 ms | 5.86 ms | 2.0x faster |
>
> — [github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9ef…](https://github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9efd43bfa7ef84728ab5/README.md)

> | adler32 | 64 KB | 21.0 us | 2.0 us | 10.5x faster | | crc32 | 64 KB | 41.9 us | 3.2 us | 13.1x faster | | adler32 | 1 MB | 364.6 us | 33.1 us | 11.0x faster | | crc32 | 1 MB | 814.8 us | 48.3 us | **16.9x faster** |
>
> — [github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9ef…](https://github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9efd43bfa7ef84728ab5/README.md)

> def generate_text_data(size: int) -> bytes:     """Generate semi-realistic compressible text data."""     base = (         b"The quick brown fox jumps over the lazy dog. "         b"Lorem ipsum dolor sit amet, consectetur adipiscing elit. "         b"Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. "         b"Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris. " …
>
> — [github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9ef…](https://github.com/farhaanaliii/zlib-rs-python/blob/92569f2f6313a3c264fb9efd43bfa7ef84728ab5/benchmarks/bench_zlib.py)

> On Windows, zlib-ng is now used as the implementation of the zlib module in the default binaries.
>
> — [docs.python.org/3/whatsnew/3.14.html](https://docs.python.org/3/whatsnew/3.14.html)

</details>

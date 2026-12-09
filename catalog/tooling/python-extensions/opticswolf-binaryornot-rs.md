# binaryornot-rs (Rust port of binaryornot)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust with PyO3 bindings` · `MIT` · 🟢 active

> Rust port of the binaryornot file-type check with Python bindings; about 7x faster than the pure-Python original on its test fixtures.

| | |
|---|---|
| **Beats** | binaryornot, the pure-Python binary-vs-text file check used by Cookiecutter |
| **Claimed result** | Median speedup 7.2x overall (45 tests); file-based is_binary 5.6x median (10.4x mean); string-based is_binary_string 20.4x median (25.4x mean) |
| **Workload** | binaryornot's own test fixtures (images, fonts, encodings, source files), 10 iterations of 100 calls each |
| **Metric** | Speedup per call (median and mean over test cases) |
| **Last commit** | 2026-07-31 |
| **Platforms** | Python wheels on PyPI; Rust crate and CLI |
| **Install** | pip install binaryornot-rs (Rust CLI: cargo install binaryornot) |
| **Links** | [repository](https://github.com/opticswolf/binaryornot-rs) · [documentation](https://pypi.org/project/binaryornot-rs/) · [benchmark](https://github.com/opticswolf/binaryornot-rs/blob/834d615703ab198dbdca848ebc5138ee36b74714/README.md) |

## Verdict

A same-API port measured against the original on the original test fixtures; a median 7.2x for a small pure-Python byte-heuristic function is in line with what moving the loop to Rust gives. The numbers are small absolute times on tiny files, and no machine or versions are stated.

**Why tier C:** First-party; the benchmark script is committed but no hardware or versions are published.

## Use it when

- Scanning many files (templating, indexing, backup tools) where binaryornot sits in a loop

## Skip it when

- A handful of checks per run, where the pure-Python call is already microseconds

## How it is fast

The byte-frequency and encoding heuristics run as a compiled loop over the first chunk of the file instead of Python byte iteration and chardet-style decoding attempts.

## What it costs

- Compiled wheel instead of a pure-Python package

## Problems with the evidence

- No hardware or versions given
- Fixtures are small files, so per-call overhead weighs heavily

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> The PyO3 bindings achieve approximately **7.2x median speedup** over the original pure Python implementation (averaged across 10 runs):
>
> — [github.com/opticswolf/binaryornot-rs/blob/834d615703ab198dbdca848eb…](https://github.com/opticswolf/binaryornot-rs/blob/834d615703ab198dbdca848ebc5138ee36b74714/README.md)

> | File-based (`is_binary`) | 35 | **5.6x** | 10.4x |
>
> — [github.com/opticswolf/binaryornot-rs/blob/834d615703ab198dbdca848eb…](https://github.com/opticswolf/binaryornot-rs/blob/834d615703ab198dbdca848ebc5138ee36b74714/README.md)

> | String-based (`is_binary_string`) | 10 | **20.4x** | 25.4x |
>
> — [github.com/opticswolf/binaryornot-rs/blob/834d615703ab198dbdca848eb…](https://github.com/opticswolf/binaryornot-rs/blob/834d615703ab198dbdca848ebc5138ee36b74714/README.md)

> | **Overall** | **45** | **7.2x** | **13.7x** |
>
> — [github.com/opticswolf/binaryornot-rs/blob/834d615703ab198dbdca848eb…](https://github.com/opticswolf/binaryornot-rs/blob/834d615703ab198dbdca848ebc5138ee36b74714/README.md)

> See `tests/benchmark.py` for methodology (10 iterations, 100 calls/iteration).
>
> — [github.com/opticswolf/binaryornot-rs/blob/834d615703ab198dbdca848eb…](https://github.com/opticswolf/binaryornot-rs/blob/834d615703ab198dbdca848ebc5138ee36b74714/README.md)

</details>

# rBloom (Bloom filter, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟢 active

> A set-like Bloom filter in Rust for Python; 16-63x faster than pure-Python pybloom3 and bloom-filter2 and 1.8x faster than C-based pybloomfiltermmap3 in its own benchmark.

| | |
|---|---|
| **Beats** | Python Bloom filter packages: pybloom3 and bloom-filter2 (pure Python), Flor, and pybloomfiltermmap3 (C) |
| **Claimed result** | 10 million adds plus 10 million lookups: rBloom 1.96s, pybloomfiltermmap3 3.54s, pybloom3 32.02s, Flor 53.85s, bloom-filter2 123.08s |
| **Workload** | Create Bloom(10_000_000, 0.01), add 10,000,000 floats, then check membership of each (benchmarks/compare.py), written against each library's own API. |
| **Metric** | time |
| **Hardware** | Apple M1 Pro |
| **Measured** | 2023 |
| **Last commit** | 2026-11-25 |
| **Platforms** | abi3 CPython wheels for Linux, macOS and Windows |
| **Install** | pip install rbloom |
| **Links** | [repository](https://github.com/kenanhanke/rbloom) · [documentation](https://pypi.org/project/rbloom/) · [benchmark](https://github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded32247f725c/README.md) |

## Verdict

Adding then checking 10 million floats in a 1%-false-positive filter took 1.96 s with rBloom against 32.02 s for pybloom3 (16x), 53.85 s for Flor and 123.08 s for bloom-filter2, and 3.54 s for the C-based pybloomfiltermmap3 (1.8x). 'The fastest option for Python by a long shot' holds against the pure-Python packages; against the C one the lead is under 2x.

**Why tier B:** The README's own timings are first-party with no library versions; a competitor's December 2025 pytest-benchmark run (Apple M2, Python 3.13.7, pinned versions) independently reproduces rBloom's lead over pybloomfiltermmap3 (about 2x) and the pure-Python pybloom-live (about 27x).

## Use it when

- You need a membership pre-filter over millions of arbitrary hashable Python objects in one process

## Skip it when

- Filters must be saved and reloaded across processes without supplying your own hash function (the built-in hash is salted per process)
- Adversaries choose the items: the default hash is not cryptographic

## How it is fast

Each add or lookup is one native call that takes the object's built-in Python hash and sets or tests the bit positions in a Rust bit array; pure-Python filters compute several hashes (often cryptographic, over a byte serialization of the item) and manipulate bit arrays in the interpreter.

## What it costs

- Persistence needs a custom hash function, which is slower than the built-in hash

## Problems with the evidence

- First-party timings with no library versions; the footnote dates the comparison to January 2023, re-checked in October 2024
- The benchmark uses each library's own API, so it includes the cost of converting items to bytes where a library requires it
- An independent run by the competing abloom project (December 2025, Apple M2, Python 3.13.7, rbloom 1.5.4 against pybloomfiltermmap3 0.6.3, pybloom-live 4.0.0 and fastbloom-rs 0.5.10 per its lockfile; 1 million integers at 1% false positives) has rBloom adding in 49.0 ms against 111.5 ms for pybloomfiltermmap and 1.34 s for pybloom_live and looking up in 39.6 ms against 82.4 ms and 1.17 s, about 2.1x to 2.3x and 27x to 30x (derived from page data); the same run has abloom's C extension 3.19x faster than rBloom on adds and 1.24x on lookups, so rBloom is no longer the fastest Python Bloom filter.

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-10</summary>

> it's currently the fastest option for Python by a long shot
>
> — [github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded322…](https://github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded32247f725c/README.md)

> This resulted in the following average runtimes on an M1 Pro (confirmed to be proportional to runtimes on an Intel machine):
>
> — [github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded322…](https://github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded32247f725c/README.md)

> | [rBloom](https://pypi.org/project/rbloom/)                         | 1.96s   | works out-of-the-box                  |
>
> — [github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded322…](https://github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded32247f725c/README.md)

> | [pybloomfiltermmap3](https://pypi.org/project/pybloomfiltermmap3/) | 3.54s   | unreliable [1]                        |
>
> — [github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded322…](https://github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded32247f725c/README.md)

> | [pybloom3](https://pypi.org/project/pybloom3/)                     | 32.02s  | works out-of-the-box                  |
>
> — [github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded322…](https://github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded32247f725c/README.md)

> | [Flor](https://pypi.org/project/Flor/)                             | 53.85s  | doesn't work on arbitrary objects [2] |
>
> — [github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded322…](https://github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded32247f725c/README.md)

> | [bloom-filter2](https://pypi.org/project/bloom-filter2/)           | 123.08s | doesn't work on arbitrary objects [2] |
>
> — [github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded322…](https://github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded32247f725c/README.md)

> bf = Bloom(10_000_000, 0.01)
>
> — [github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded322…](https://github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded32247f725c/README.md)

> [1] The official package failed to install on Python 3.11 and kept segfaulting on 3.10 (Linux, January 2023). It seems to be fine for now (October 2024).
>
> — [github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded322…](https://github.com/kenanhanke/rbloom/blob/4300497b4d89592c373098f1a46ded32247f725c/README.md)

> **Run date:** 2025-12-27
>
> — [github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2d…](https://github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2df3bc/BENCHMARKS.md)

> **CPU:** Apple M2
>
> — [github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2d…](https://github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2df3bc/BENCHMARKS.md)

> | Operation | fastbloom_rs | pybloom_live | pybloomfiltermmap | rbloom | abloom[default] | Speedup (vs rbloom) |
>
> — [github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2d…](https://github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2df3bc/BENCHMARKS.md)

> | Add | 84.9ms ± 0.2ms | 1.34s ± 0.00s | 111.5ms ± 0.2ms | 49.0ms ± 0.0ms | 15.3ms ± 0.1ms | **3.19x** |
>
> — [github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2d…](https://github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2df3bc/BENCHMARKS.md)

> | Lookup | 122.7ms ± 1.2ms | 1.17s ± 0.00s | 82.4ms ± 0.2ms | 39.6ms ± 0.1ms | 31.8ms ± 0.0ms | **1.24x** |
>
> — [github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2d…](https://github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2df3bc/BENCHMARKS.md)

> **Fastest**: 3x faster than the fastest alternative `rbloom` on add/update, 1.2x faster on lookup
>
> — [github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2d…](https://github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2df3bc/README.md)

> name = "rbloom" version = "1.5.4"
>
> — [github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2d…](https://github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2df3bc/uv.lock)

> name = "pybloomfiltermmap3" version = "0.6.3"
>
> — [github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2d…](https://github.com/ampribe/abloom/blob/a71b11b1e27d3ca5a82d78040d143e0e6c2df3bc/uv.lock)

</details>

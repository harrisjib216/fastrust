# rBloom (Bloom filter, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟢 active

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

**Why tier C:** First-party; the comparison script is public and the machine is named (M1 Pro, said to be proportional on Intel), but there are no library versions or date for the timings.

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

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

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

</details>

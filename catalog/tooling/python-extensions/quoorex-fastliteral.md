# fastliteral (Rust drop-in for Python's ast.literal_eval)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT OR Apache-2.0` · 🟢 active

> A single-pass Rust parser that replaces ast.literal_eval with the same results 6.6-21.7x faster.

| | |
|---|---|
| **Beats** | CPython's ast.literal_eval (standard library) |
| **Claimed result** | real (30.3 KiB): 13.897 ms vs 640.5 us (21.7x); nested 9.423 ms vs 492.2 us (19.1x); strings 515.2 us vs 77.8 us (6.6x); json.loads 302.8 us and pickle.loads 128.6 us are faster where usable |
| **Workload** | Parsing Python literal text (dicts, tuples, sets, bytes, big ints, complex numbers, repr() dumps) of 8.7-37.6 KiB into Python objects |
| **Metric** | pyperf mean time per call (--fast); tracemalloc peak |
| **Hardware** | AMD Ryzen 7 7840HS |
| **OS** | Linux 7.3.5 x86_64 |
| **Toolchain** | Python 3.13.18; pyperf --fast |
| **Last commit** | 2026-12-01 |
| **Platforms** | CPython 3.11-3.14 wheels, including free-threaded 3.14t |
| **Install** | pip install fastliteral |
| **Links** | [repository](https://github.com/quoorex/fastliteral) · [documentation](https://pypi.org/project/fastliteral/) · [benchmark](https://github.com/quoorex/fastliteral/blob/486b80717004d7d5a94c829f2adce3b482784616/bench/run.py) |

## Verdict

A like-for-like replacement measured with pyperf on a named CPU: 6.6x to 21.7x faster than ast.literal_eval on five literal datasets, with far lower Python heap use, and exact value/type/exception parity verified by differential fuzzing. The README also shows where to use something else: when the data could be JSON or pickle, json.loads (302.8 us) and pickle.loads (128.6 us) are faster than fastliteral on the nested dataset (492.2 us), and pickle is faster on the 'real' dataset (79.3 us vs 640.5 us). The pyperf run used --fast (fewer samples), and the date is not given.

**Why tier A:** First-party, with a public pyperf harness and datasets, the CPU, OS kernel and Python version stated; single-threaded on both sides.

## Use it when

- You parse repr()-style dumps, configs or caches with ast.literal_eval
- The data has tuples, sets, bytes or complex numbers that JSON cannot express

## Skip it when

- You can switch the format to JSON or pickle: json.loads and pickle.loads were faster still

## How it is fast

Parses the literal grammar and builds Python objects in one pass, instead of tokenizing, building a full AST and walking it in Python as ast.literal_eval does.

## What it costs

- Pre-parsed ast.AST nodes and non-str inputs fall back to ast.literal_eval

## Problems with the evidence

- pyperf --fast mode; no date stated

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | `real` | 30.3 KiB | 13.897 ms | **640.5 us** | **21.7x** | 9.158 ms | n/a | 79.3 us | 3.52 MiB -> **167.7 KiB** |
>
> — [github.com/quoorex/fastliteral/blob/486b80717004d7d5a94c829f2adce3b…](https://github.com/quoorex/fastliteral/blob/486b80717004d7d5a94c829f2adce3b482784616/README.md)

> | `nested` | 37.6 KiB | 9.423 ms | **492.2 us** | **19.1x** | 7.027 ms | 302.8 us | 128.6 us | 5.97 MiB -> **263.3 KiB** |
>
> — [github.com/quoorex/fastliteral/blob/486b80717004d7d5a94c829f2adce3b…](https://github.com/quoorex/fastliteral/blob/486b80717004d7d5a94c829f2adce3b482784616/README.md)

> | `strings` | 19.7 KiB | 515.2 us | **77.8 us** | **6.6x** | 911.4 us | n/a | n/a | 487.2 KiB -> **50.4 KiB** |
>
> — [github.com/quoorex/fastliteral/blob/486b80717004d7d5a94c829f2adce3b…](https://github.com/quoorex/fastliteral/blob/486b80717004d7d5a94c829f2adce3b482784616/README.md)

> Measured with [`pyperf`](https://pyperf.readthedocs.io/) (`python -m bench.run --fast`) and `tracemalloc` on Python 3.13.18, Linux 7.3.5 (`x86_64`), AMD Ryzen 7 7840HS:
>
> — [github.com/quoorex/fastliteral/blob/486b80717004d7d5a94c829f2adce3b…](https://github.com/quoorex/fastliteral/blob/486b80717004d7d5a94c829f2adce3b482784616/README.md)

</details>

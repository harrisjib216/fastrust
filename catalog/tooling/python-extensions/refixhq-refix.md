# ReFIX (FIX protocol engine in Rust with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT OR Apache-2.0` · 🟢 active

> A Rust FIX message reader/writer for Python, about 7x faster than QuickFIX's Python bindings and 50-80x faster than simplefix at parsing.

| | |
|---|---|
| **Beats** | simplefix 1.0.17 (pure Python) and the QuickFIX 1.16.0 Python bindings |
| **Claimed result** | Read one message (us, median): ReFIX 0.50 raw / 0.88 typed vs QuickFIX 3.46 (6.9x) / 6.67 (7.6x) and simplefix 41.46 (83x) / 44.92 (51x); write one message: ReFIX 1.83 / 2.29 vs simplefix 14.21 (7.7x) / 20.88 (9.1x) |
| **Workload** | Parsing a 30-field FIX 4.4 ExecutionReport and reading four fields; writing 4 header and 22 body fields with BodyLength and CheckSum, all from Python |
| **Metric** | median microseconds per message |
| **Hardware** | Apple M3 Max (MacBook Pro) |
| **OS** | macOS 26.3 |
| **Toolchain** | Python 3.12.13; refix 0.13.1 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Python 3.12+ wheels; Rust crates |
| **Install** | pip install refix refix-fix44 |
| **Links** | [repository](https://github.com/refixhq/refix) · [documentation](https://pypi.org/project/refix/) · [benchmark](https://github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ced11/benchmarks/README.md) |

## Verdict

Measured from Python on a 30-field ExecutionReport: reading a message and four fields takes 0.50 us raw / 0.88 us typed, 6.9-7.6x faster than QuickFIX's Python bindings and 51-83x faster than simplefix; writing is 7.7-9.1x faster than simplefix. The README flags the QuickFIX write row itself as unfair (QuickFIX reorders fields) and notes these are not numbers for QuickFIX's C++ engine. Single message type, single machine.

**Why tier A:** First-party, but the comparison harness is public and the page states the machine (Apple M3 Max), macOS and Python versions and every library version.

## Use it when

- Python tools that parse FIX logs or drop copies at volume

## Skip it when

- You need a full FIX engine with sessions and networking: not implemented yet
- You can use QuickFIX or another engine directly in C++/Java

## How it is fast

Messages are tokenized in Rust and fields are converted to Python values only when read, with generated typed message classes; writing frames and checksums in Rust instead of building strings in Python.

## What it costs

- Session and network layers missing

## Problems with the evidence

- Early development; APIs change between 0.x releases
- One message type benchmarked

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Measured on a MacBook Pro with an Apple M3 Max, running macOS 26.3 and Python 3.12.13.
>
> — [github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ce…](https://github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ced11/benchmarks/README.md)

> | refix     | 0.13.1  | | simplefix | 1.0.17  | | quickfix  | 1.16.0  |
>
> — [github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ce…](https://github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ced11/benchmarks/README.md)

> | ReFIX     | 0.50        | 0.88         | | QuickFIX  | 3.46 (6.9x) | 6.67 (7.6x)  | | simplefix | 41.46 (83x) | 44.92 (51x)  |
>
> — [github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ce…](https://github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ced11/benchmarks/README.md)

> | ReFIX     | 1.83         | 2.29         | | simplefix | 14.21 (7.7x) | 20.88 (9.1x) |
>
> — [github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ce…](https://github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ced11/benchmarks/README.md)

> The QuickFIX row is not a fair comparison.
>
> — [github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ce…](https://github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ced11/benchmarks/README.md)

> All three are called from Python, so these are not numbers for QuickFIX in C++.
>
> — [github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ce…](https://github.com/refixhq/refix/blob/ca7965ee908e034097a75810d594a4db6e5ced11/benchmarks/README.md)

</details>

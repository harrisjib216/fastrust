# nanoset (lazily allocated Python sets)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3 extension for Python)` · `MIT` · 🔴 abandoned

> Python set wrapper that allocates the real set only when the first element arrives; saves memory only when most sets stay empty, by the README's arithmetic rather than a measurement.

| | |
|---|---|
| **Beats** | Python's built-in set |
| **Claimed result** | NCBITaxon estimate: 1,595,237 * 232 = 328.6 MiB for set vs 168.7 MiB with NanoSet or 144.4 MiB with PicoSet; README: 'saved about 45% memory'. Empty-object sizes: set() 216 bytes, NanoSet 48, PicoSet 32 |
| **Workload** | Memory for one set-valued attribute per node in a 1,595,237-node taxonomy with 1,130,671 leaves |
| **Metric** | Memory (computed from per-object sizes) |
| **Toolchain** | Nightly Rust with PyO3 for source builds |
| **Last commit** | 2022-10-12 |
| **Platforms** | Prebuilt wheels for CPython 3.5 to 3.8 on Linux, macOS and Windows x86-64 |
| **Install** | pip install nanoset |
| **Links** | [repository](https://github.com/althonos/nanoset.py) · [documentation](https://pypi.org/project/nanoset/) · [benchmark](https://github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a386de97ce/README.md) |

## Verdict

The README's headline saving is arithmetic, not a measurement: for the NCBITaxon tree (1,595,237 nodes, 70.8% of them leaves with empty child sets) it computes 328.6 MiB for plain sets against 168.7 MiB with NanoSet and 144.4 MiB with PicoSet, 'about 45%'. Those totals use 216 bytes per set (sys.getsizeof(set()) above) although the formula states S = 232. The saving exists only when most sets stay empty; a non-empty NanoSet costs 264 bytes against a set's 232. PicoSet also hides its inner set from the garbage collector. Wheels were built only for CPython 3.5 to 3.8, a nightly Rust toolchain is needed otherwise, and the project has been idle since 2022.

**Why tier D:** Memory figures are computed from sys.getsizeof sizes rather than measured on the workload; the guppy3 heap dumps cover only one million singleton sets.

## Use it when

- Object graphs with millions of mostly empty set attributes on an old CPython (3.5 to 3.8)

## Skip it when

- Most of your sets are non-empty: each costs 32 to 48 extra bytes
- You are on a current CPython: there are no wheels past 3.8
- A None placeholder or a shared empty frozenset would do

## How it is fast

NanoSet holds a pointer that stays null until an element is added, so an empty instance is 48 bytes (PicoSet 32, by skipping GC support) instead of a 216-byte empty set; non-empty instances pay the wrapper on top of the real set.

## What it costs

- Extra indirection on every set operation
- Cannot be subclassed or weak-referenced

## Problems with the evidence

- The 45% saving is computed, not measured on the taxonomy
- The totals use 216 bytes per set while the formula states 232
- PicoSet hides its inner set from the garbage collector and memory profilers

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> >>> sys.getsizeof(set()) 216
>
> — [github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a…](https://github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a386de97ce/README.md)

> >>> sys.getsizeof(nanoset.NanoSet()) 48 >>> sys.getsizeof(nanoset.PicoSet()) 32
>
> — [github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a…](https://github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a386de97ce/README.md)

> Okay, so let's do some maths. With `S = 232` the size of an allocated set,
>
> — [github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a…](https://github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a386de97ce/README.md)

> **1,595,237 * 232 = 328.6 MiB** of memory simply for `set` after the whole taxonomy is loaded. If we use `NanoSet` however, we can reduce this to **168.7 MiB**, or even to **144.4 MiB** with `PicoSet`! **We just saved about 45% memory just by using `NanoSet` in place of `set`.**
>
> — [github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a…](https://github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a386de97ce/README.md)

> non-empty set will now weigh **264** bytes (**248** bytes for **`PicoSet`**).
>
> — [github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a…](https://github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a386de97ce/README.md)

> According to these, we are going to have **1,130,671** leaves for a total of **1,595,237** nodes, which means **70.8%** of empty sets.
>
> — [github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a…](https://github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a386de97ce/README.md)

> * Linux x86-64: CPython 3.5, 3.6, 3.7, 3.8
>
> — [github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a…](https://github.com/althonos/nanoset.py/blob/1450a08ceab50e29b569031a79dd57a386de97ce/README.md)

</details>

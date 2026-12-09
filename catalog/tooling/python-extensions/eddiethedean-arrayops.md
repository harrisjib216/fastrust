# arrayops (Rust kernels for Python array.array)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3) with a Python API` · `MIT` · 🟢 active

> Rust/PyO3 kernels for Python's array.array; 34-169x faster than list built-ins on sum and scale, slower than lists on map/filter and 16-62x slower than NumPy.

| | |
|---|---|
| **Beats** | Pure-Python built-ins and comprehensions over lists (sum(), [x * 2 for x in ...]); NumPy in a second comparison |
| **Claimed result** | README, 1M ints: sum ~50ms vs ~0.5ms (100x), scale ~80ms vs ~1.5ms (50x), map 20x, filter 15x, reduce 25x over pure Python. Measured against lists (macOS ARM64, Python 3.12): sum 2.762 ms vs 0.082 ms (33.7x), scale 15.051 ms vs 0.089 ms (169x), map 15.247 ms vs 62.254 ms (lists 4.1x faster), filter 16.162 ms vs 54.508 ms (lists 3.4x faster). NumPy vs arrayops: sum 0.297 ms vs 7.519 ms (25x faster), filter 3.321 ms vs 204.230 ms (62x faster). |
| **Workload** | One-million-element integer arrays: sum, scale by a constant, map and filter with Python lambdas, reduce. |
| **Metric** | time per operation |
| **Hardware** | macOS ARM64 (CPU model not stated) |
| **OS** | macOS |
| **Toolchain** | Python 3.12; Rust version not stated (release profile: opt-level 3, fat LTO, codegen-units 1) |
| **Measured** | 2026-01-01 |
| **Last commit** | 2026-01-01 |
| **Platforms** | CPython 3.8+ |
| **Install** | pip install arrayops |
| **Links** | [repository](https://github.com/eddiethedean/arrayops) · [documentation](https://arrayops.readthedocs.io) · [benchmark](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/docs/comparison-lists.md) |

## Verdict

The project's own measured table (macOS ARM64, Python 3.12) has arrayops 33.7x faster than a list for sum and 169x for scale, but lists 4.1x faster for map and 3.4x faster for filter with Python callables, the opposite of the README's rounded 20x and 15x. NumPy is 16-62x faster than arrayops in the NumPy comparison, whose arrayops sum time (7.519 ms) is about 90 times the lists table's (0.082 ms) for the same size.

**Why tier C:** First-party; the benchmark scripts are in scripts/ and the platform and Python version are stated, but no CPU model, Rust version or build mode, and the README's headline table is rounded with no method.

## Use it when

- You keep numeric data in array.array and want fast sum, scale, clip or normalize without a NumPy dependency

## Skip it when

- NumPy is available: it was 16-62x faster in the project's own comparison
- The operation is a map or filter with a Python lambda: plain list comprehensions were faster

## How it is fast

Reads array.array, 1-D NumPy arrays and memoryviews through the buffer protocol without copying and runs sum, scale and clip loops in compiled Rust (optionally across threads with rayon above 5,000-10,000 elements), avoiding boxed Python ints; map, filter and reduce still call the Python callable once per element.

## What it costs

- One-dimensional numeric buffers only; no broadcasting or multi-dimensional arrays

## Problems with the evidence

- The README's rounded table contradicts the measured lists table for map and filter
- The two comparison documents report arrayops sum timings two orders of magnitude apart for the same 1M-element size
- The scale baseline builds a new list with a comprehension while arrayops scales the buffer in place

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> 10-100x faster than pure Python loops using Rust-accelerated operations
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/README.md)

> | Sum (1M ints) | ~50ms | ~0.5ms | 100x |
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/README.md)

> | Scale (1M ints) | ~80ms | ~1.5ms | 50x |
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/README.md)

> | Map (1M ints) | ~100ms | ~5ms | 20x |
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/README.md)

> | Filter (1M ints) | ~120ms | ~8ms | 15x |
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/README.md)

> | Reduce (1M ints) | ~150ms | ~6ms | 25x |
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/README.md)

> The following are representative values from macOS ARM64, Python 3.12.
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/docs/comparison-lists.md)

> | Sum | 1M | 2.762 ms | 0.082 ms | **arrayops** (33.7x faster) |
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/docs/comparison-lists.md)

> | Scale (multiply) | 1M | 15.051 ms | 0.089 ms | **arrayops** (169x faster) |
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/docs/comparison-lists.md)

> | Map (x * 2) | 1M | 15.247 ms | 62.254 ms | **Lists** (4.1x faster) |
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/docs/comparison-lists.md)

> | Filter (even) | 1M | 16.162 ms | 54.508 ms | **Lists** (3.4x faster) |
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/docs/comparison-lists.md)

> | Sum | 1M | 0.297 ms | 7.519 ms | 25x faster |
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/docs/comparison-numpy.md)

> | Scale (multiply) | 1M | 0.300 ms | 4.763 ms | 16x faster |
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/docs/comparison-numpy.md)

> | Filter (boolean) | 1M | 3.321 ms | 204.230 ms | 62x faster |
>
> — [github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060…](https://github.com/eddiethedean/arrayops/blob/16f55ba7610d647af13d31dade060ea288b2723b/docs/comparison-numpy.md)

</details>

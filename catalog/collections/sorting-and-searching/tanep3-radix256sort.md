# radix256_sort (LSD radix sort for u32, against slice::sort)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with PyO3 bindings)` · `Apache-2.0` · 🟢 active

> Byte-wise LSD radix sort for u32: 3.6x faster than stable slice::sort on 100M values, but not compared with sort_unstable.

| | |
|---|---|
| **Beats** | std's stable slice::sort on 100M random u32 (sort_unstable is benchmarked in the repository but not reported) |
| **Claimed result** | 100,000,000 random u32: std::slice::sort 2.99s vs radix256_sort_vec 0.84s (3.56x); Python list.sort() 76.89s vs radix256_sort 7.61s (10.1x) vs numpy.sort() 5.27s |
| **Workload** | Sorting 100M random u32 values in Rust, and the same from a Python list |
| **Metric** | wall time |
| **Last commit** | 2025-12-04 |
| **Platforms** | Any Rust target; Python via maturin |
| **Install** | cargo add radix256_sort |
| **Links** | [repository](https://github.com/tanep3/radix256Sort) · [documentation](https://docs.rs/radix256_sort) · [benchmark](https://github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36c2c3faab1/README.md) |

## Verdict

A 256-bucket radix sort beating a comparison sort on random u32 is expected, but the headline 3.56x is against the stable slice::sort (which the README mislabels as pdqsort); the unstable sort, the usual choice for primitive keys, is in the Criterion bench and listed in the legend but its result is left out of the table. In Python, numpy.sort was faster (5.27 s vs 7.61 s). The figures are 'reference values from a development environment' with no machine named.

**Why tier C:** First-party; Rust and Python benchmark programs are in the repository, but no hardware, toolchain or run count is given and the most relevant baseline's number is omitted.

## Use it when

- Sorting very large arrays of u32 keys where an extra n-sized buffer is acceptable

## Skip it when

- You haven't compared against sort_unstable, which the README does not report
- Python code that can use NumPy, which was faster
- Non-u32 keys or small arrays

## How it is fast

Four counting passes over 8-bit digits with a scratch buffer, each a linear scan, instead of O(n log n) comparisons.

## What it costs

- The fastest variant allocates a second buffer the size of the input

## Problems with the evidence

- Baseline is the stable sort; sort_unstable omitted
- No hardware stated; 'reference values from a development environment'

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Performance measured on 100,000,000 (100M) random `u32` integers.
>
> — [github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36…](https://github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36c2c3faab1/README.md)

> The following figures are reference values from a development environment.
>
> — [github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36…](https://github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36c2c3faab1/README.md)

> - **`std_sort_unstable`**: Rust standard unstable sort (Reference)
>
> — [github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36…](https://github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36c2c3faab1/README.md)

> | `std::slice::sort` | 2.99s | 1.0x | | **`radix256_sort_vec`** | **0.84s** | **3.56x** |
>
> — [github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36…](https://github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36c2c3faab1/README.md)

> | `list.sort()` | 76.89s | 1.0x | | **`radix256_sort`** | **7.61s** | **10.1x** | | `numpy.sort()` | 5.27s | 14.6x |
>
> — [github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36…](https://github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36c2c3faab1/README.md)

> over the highly optimized `std::slice::sort` (pdqsort)
>
> — [github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36…](https://github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36c2c3faab1/README.md)

> |mut v| v.sort_unstable()
>
> — [github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36…](https://github.com/tanep3/radix256Sort/blob/a8741b3f050155b00ec8e74b35cef36c2c3faab1/radix256_sort/benches/benchmark.rs)

</details>

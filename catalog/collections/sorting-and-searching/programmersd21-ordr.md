# ordr (Rust sorting algorithms for Python integer lists)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, rust-numpy, rayon)` · `MIT` · 🟢 active

> Rust sorts for Python int lists; the 4x over sorted() is a parallel sort, single-threaded pdq is 1.7x, and NumPy is not compared.

| | |
|---|---|
| **Beats** | Python's built-in sorted() on a list of ints |
| **Claimed result** | 1,000,000 random integers: smart 63 ms (4.2x), par_sort 66 ms (4.0x), radix 100 ms (2.7x), pdq 160 ms (1.7x) vs builtin sorted() 267 ms |
| **Workload** | Sorting a Python list of 1,000,000 random integers, including list to int64 array to list conversion |
| **Metric** | in-process wall time |
| **Last commit** | 2026-06-11 |
| **Platforms** | CPython 3.10+ wheels; requires NumPy |
| **Install** | pip install ordr-python |
| **Links** | [repository](https://github.com/programmersd21/ordr) · [documentation](https://pypi.org/project/ordr-python/) · [benchmark](https://github.com/programmersd21/ordr/blob/bced06eb7df2281ea75e82a9660d474ae1bfcd20/README.md#benchmarking) |

## Verdict

The 4.2x for ordr.smart on 1,000,000 random integers comes from its dispatcher choosing a rayon parallel unstable sort for large inputs, against single-threaded sorted(); the single-threaded pdq sort is 1.7x. Every function first converts the list to a NumPy int64 array and back, so only 64-bit integers are supported and the natural competitor, numpy.sort on the same array, is not measured. No hardware or core count is stated.

**Why tier C:** First-party; the timing code is public but the README gives one in-process table with no machine, core count or versions.

## Use it when

- Large lists of 64-bit integers where an extra dependency on NumPy is fine and spare cores are available

## Skip it when

- Data is already in NumPy: np.sort is the baseline to beat
- Lists of strings, floats, tuples or objects with keys: only int64 is supported

## How it is fast

The list is converted to a NumPy int64 array and sorted in place in Rust on unboxed integers (pdqsort, radix, or a rayon parallel sort chosen from sampled presortedness and duplicates), then converted back.

## What it costs

- Values outside int64 or non-integers cannot be sorted

## Problems with the evidence

- Headline uses multiple threads; no hardware stated
- No comparison with numpy.sort

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Performance on **1,000,000 random integers** (in-process timing):
>
> — [github.com/programmersd21/ordr/blob/bced06eb7df2281ea75e82a9660d474…](https://github.com/programmersd21/ordr/blob/bced06eb7df2281ea75e82a9660d474ae1bfcd20/README.md)

> | `smart` | 63 ms | **4.2x faster** | | `par_sort` | 66 ms | **4.0x faster** | | `radix` | 100 ms | **2.7x faster** | | `pdq` | 160 ms | **1.7x faster** | | `builtin` | 267 ms | 1.0x (baseline) |
>
> — [github.com/programmersd21/ordr/blob/bced06eb7df2281ea75e82a9660d474…](https://github.com/programmersd21/ordr/blob/bced06eb7df2281ea75e82a9660d474ae1bfcd20/README.md)

> native = arr if was_ndarray and arr.dtype == np.int64 else np.asarray(arr, dtype=np.int64)
>
> — [github.com/programmersd21/ordr/blob/bced06eb7df2281ea75e82a9660d474…](https://github.com/programmersd21/ordr/blob/bced06eb7df2281ea75e82a9660d474ae1bfcd20/python/ordr/__init__.py)

> if n > LARGE_THRESHOLD {         par_sort_unstable_impl(arr);
>
> — [github.com/programmersd21/ordr/blob/bced06eb7df2281ea75e82a9660d474…](https://github.com/programmersd21/ordr/blob/bced06eb7df2281ea75e82a9660d474ae1bfcd20/src/adaptive/smart.rs)

</details>

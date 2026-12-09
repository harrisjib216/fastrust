# NumPack (NumPy array storage in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings, rayon, SIMD)` · `Apache-2.0` · 🟢 active

> Rust-backed NumPy array store with in-place updates and appends; its 344x 'replace' headline is against rewriting a whole .npy file, which memory-mapped NumPy avoids.

| | |
|---|---|
| **Beats** | NumPy .npy files through np.save / np.load (and np.load(mmap_mode='r') for lazy loads) |
| **Claimed result** | 1M rows × 10 columns float32 (38.1MB): Full Load 4.00ms vs 6.56ms (1.64x); Lazy Load 0.002ms vs 0.102ms (51x); Replace 100 rows 0.040ms vs 13.74ms (344x); Append 100 rows 0.054ms vs 18.26ms (338x); Random Access (100) 0.004ms vs 0.002ms (~equal); Save 11.94ms vs 6.48ms |
| **Workload** | Saving, loading, lazily opening, replacing 100 rows of and appending 100 rows to a 1M x 10 float32 array |
| **Metric** | Time per operation (ms) |
| **Hardware** | Apple Silicon Mac |
| **OS** | macOS |
| **Measured** | 2025-12-20 |
| **Last commit** | 2026-06-30 |
| **Platforms** | CPython 3.9+ wheels; Rust crate |
| **Install** | pip install numpack |
| **Links** | [repository](https://github.com/birchkwok/numpack) · [documentation](https://pypi.org/project/numpack/) · [benchmark](https://github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b20388e6/README.md) |

## Verdict

The 344x 'Row Replacement' compares NumPack's in-place update with an NPY baseline that loads the whole 38 MB array, edits 100 rows and re-saves it; np.load(path, mmap_mode='r+') can overwrite those rows in place without the rewrite. Appending is a real format difference, since .npy has no append, and NumPack's lazy load is cheaper than np.load with mmap. But the 1.64x 'Full Load' times NumPack on a handle opened outside the timed loop against np.load opening the file each time, and NumPack's own table shows its save is slower than np.save (11.94 ms vs 6.48 ms).

**Why tier C:** First-party benchmark script in the repository (unified_benchmark.py); the machine is only 'macOS Apple Silicon' and no versions are given.

## Use it when

- Arrays that grow by appends or are updated row-wise many times between reads
- Workloads that open many arrays lazily

## Skip it when

- Write-once data, where np.save is faster and .npy is universally readable
- In-place row edits of fixed-size arrays, which np.load(mmap_mode='r+') already does

## How it is fast

Arrays are stored in a mutable, memory-mapped container format managed from Rust, so replacing or appending rows writes only the affected bytes and metadata instead of rewriting a monolithic .npy file; batch modes keep the file open across many edits.

## What it costs

- Custom on-disk format that other tools can't read
- Slower saves than np.save

## Problems with the evidence

- NPY 'replace' baseline rewrites the full file instead of using an r+ memory map
- Full Load timing excludes NumPack's open() but includes np.load's file open
- Machine only described as macOS Apple Silicon

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> *Tested on macOS Apple Silicon, 1M rows × 10 columns, Float32 (38.1MB)*
>
> — [github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b…](https://github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b20388e6/README.md)

> | Full Load | 4.00ms | 6.56ms | **1.64x** |
>
> — [github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b…](https://github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b20388e6/README.md)

> | Lazy Load | 0.002ms | 0.102ms | **51x** |
>
> — [github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b…](https://github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b20388e6/README.md)

> | Replace 100 rows | 0.040ms | 13.74ms | **344x** |
>
> — [github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b…](https://github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b20388e6/README.md)

> | Append 100 rows | 0.054ms | 18.26ms | **338x** |
>
> — [github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b…](https://github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b20388e6/README.md)

> | Random Access (100) | 0.004ms | 0.002ms | ~equal |
>
> — [github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b…](https://github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b20388e6/README.md)

> | Save | 11.94ms | 6.48ms |
>
> — [github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b…](https://github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b20388e6/README.md)

> def replace_op():             arr = np.load(path)             arr[:100] = replace_data             np.save(path, arr)
>
> — [github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b…](https://github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b20388e6/unified_benchmark.py)

> _ = npk_load.load(array_name, lazy=False)
>
> — [github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b…](https://github.com/birchkwok/numpack/blob/f52f68f566627c4a46c4efc15eeb1dd2b20388e6/unified_benchmark.py)

</details>

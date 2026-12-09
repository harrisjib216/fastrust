# micro_ndarray (minimal n-dimensional array)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Dependency-free n-dimensional array that is slower than ndarray in 2D to 4D and only wins in 7D against ndarray's dynamic-dimension path with a different loop body.

| | |
|---|---|
| **Beats** | ndarray 0.15.6 (Array2/3/4 and the dynamic-dimension ArrayD for 7D) |
| **Claimed result** | Criterion, micro_ndarray vs ndarray: two-dimensional 24.602 ms vs 6.3008 ms; 3D 43.054 ms vs 25.778 ms; 4D 47.958 ms vs 39.756 ms; 7D 46.724 ms vs 1.6228 s. ndarray is 3.9x, 1.67x and 1.21x faster in two to four dimensions; micro_ndarray is 34.7x faster in 7D (derived from page data) |
| **Workload** | Allocate a zeroed array of 10 million usize elements, add the y index to elements whose x index is 1 via an indexed mutable iterator, then iterate all elements with their indices |
| **Metric** | time (Criterion) |
| **Hardware** | Intel i5-2400 (4 cores, 3.4 GHz), 16 GB RAM |
| **Toolchain** | cargo bench with Criterion 0.4 (rustc version not stated) |
| **Measured** | 2022-12 |
| **Last commit** | 2023-11-02 |
| **Platforms** | Any target with std; no dependencies |
| **Install** | cargo add micro_ndarray |
| **Links** | [repository](https://github.com/tudbut/micro_ndarray) · [documentation](https://docs.rs/micro_ndarray) · [benchmark](https://github.com/tudbut/micro_ndarray/blob/6c41a644f0ef747cdcb4f22db3d4530076cfbf46/README.md) |

## Verdict

By its own table micro_ndarray is slower than ndarray in two dimensions (24.6 vs 6.3 ms, 3.9x slower), three (1.7x slower) and four (1.2x slower); the "much, much faster" 7D result (46.7 ms vs 1.62 s) compares against ndarray's dynamic-dimension ArrayD, and the ndarray 7D closure is not the same work: it builds an array view of the index for every element and updates every element except x == 1, the inverse of the filter used for micro_ndarray.

**Why tier C:** First-party; the Criterion benchmark is in the repository and the CPU (Intel i5-2400) is stated, but no OS or rustc version, and the 7D baseline is not equivalent.

## Use it when

- You need arrays of 7 or more dimensions with per-element index access and want to avoid IxDyn
- You want a tiny dependency-free array type

## Skip it when

- Your arrays are 2D to 4D, where ndarray was 1.2x to 3.9x faster
- You need slicing, broadcasting, BLAS or the rest of ndarray's ecosystem

## How it is fast

Dimensions are a const generic array ([usize; D]), so any rank keeps a fixed-size, stack-allocated index; ndarray only has fixed-size index types up to 6D and falls back to heap-allocated IxDyn indices beyond that.

## What it costs

- Minimal API: no slicing, views or numeric operations comparable to ndarray

## Problems with the evidence

- The 7D ndarray closure calls dim.as_array_view() per element and skips x == 1 instead of selecting it, so it does about nine times as many element updates as the micro_ndarray side
- Against ndarray 0.15.6 in December 2022; no rustc version or OS

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> micro_ndarray            time:   [24.460 ms 24.602 ms 24.777 ms] ndarray                  time:   [6.2882 ms 6.3008 ms 6.3148 ms] micro_ndarray 3D         time:   [43.007 ms 43.054 ms 43.101 ms] ndarray 3D               time:   [25.750 ms 25.778 ms 25.806 ms] micro_ndarray 4D         time:   [47.875 ms 47.958 ms 48.043 ms] ndarray 4D               time:   [39.701 ms 39.756 ms 39.810 ms] micro_ndar…
>
> — [github.com/tudbut/micro_ndarray/blob/6c41a644f0ef747cdcb4f22db3d453…](https://github.com/tudbut/micro_ndarray/blob/6c41a644f0ef747cdcb4f22db3d4530076cfbf46/README.md)

> This makes it slower in smaller dimensions, but much, much faster in higher dimensions.
>
> — [github.com/tudbut/micro_ndarray/blob/6c41a644f0ef747cdcb4f22db3d453…](https://github.com/tudbut/micro_ndarray/blob/6c41a644f0ef747cdcb4f22db3d4530076cfbf46/README.md)

> CPU: Intel i5-2400 (4) @ 3.400GHz
>
> — [github.com/tudbut/micro_ndarray/blob/6c41a644f0ef747cdcb4f22db3d453…](https://github.com/tudbut/micro_ndarray/blob/6c41a644f0ef747cdcb4f22db3d4530076cfbf46/README.md)

> let mut array = ArrayD::<usize>::zeros(IxDyn(&[10; 7]));     for (dim, ele) in array.indexed_iter_mut() {         let view = dim.as_array_view();         let slice = view.as_slice().unwrap();         if slice[0] == 1 {             continue;         }
>
> — [github.com/tudbut/micro_ndarray/blob/6c41a644f0ef747cdcb4f22db3d453…](https://github.com/tudbut/micro_ndarray/blob/6c41a644f0ef747cdcb4f22db3d4530076cfbf46/benchmarking/benches/benchmarks.rs)

> ndarray = "0.15.6"
>
> — [github.com/tudbut/micro_ndarray/blob/6c41a644f0ef747cdcb4f22db3d453…](https://github.com/tudbut/micro_ndarray/blob/6c41a644f0ef747cdcb4f22db3d4530076cfbf46/benchmarking/Cargo.toml)

</details>

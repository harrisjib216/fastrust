# ferray (NumPy reimplementation in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (pulp SIMD, rayon, faer, rustfft); PyO3 bindings in ferray-python` · `MIT OR Apache-2.0` · 🟢 active

> A NumPy-compatible array library in Rust with Python bindings; its 'faster than NumPy on 40 of 55' scorecard compares an in-binary Rust loop with NumPy timed from Python.

| | |
|---|---|
| **Beats** | NumPy 2.4.4 called from Python (single-threaded ufuncs and reductions, pocketfft, OpenBLAS matmul) |
| **Claimed result** | Faster than NumPy on 40 of 55 benchmarks: var/1K 7.1 us vs 247 ns (28.8x), fft/64 2.4 us vs 138 ns (17.2x), mean/1K 1.8 us vs 133 ns (13.4x), sin/1M 8.84 ms vs 2.10 ms (4.2x); NumPy wins mean/1M (140.3 us vs 176.9 us) |
| **Workload** | Element-wise transcendental functions, sum/mean/var/std, matmul and FFT on float64 arrays of 1K to 1M elements, median of 10 runs after 3 warmups |
| **Metric** | Median wall-clock time per call |
| **Hardware** | Intel Core i7-14700K (Raptor Lake), 8-thread P-core pool |
| **OS** | Linux 6.6.87 (WSL2) |
| **Toolchain** | Rust 1.95, release, LTO, target-cpu=native; Python 3.13.12, NumPy 2.4.4 |
| **Measured** | 2026-04-30 |
| **Last commit** | 2026-06-25 |
| **Platforms** | Rust crates; Python package built with maturin |
| **Install** | cargo add ferray |
| **Links** | [repository](https://github.com/dollspace-gay/ferray) · [documentation](https://docs.rs/ferray) · [benchmark](https://github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52fedbfb0a68/BENCHMARKS.md) |

## Verdict

The NumPy column is timed from Python with time.perf_counter_ns around each call, while ferray is timed inside a separate Rust binary (ferray-bench, started by subprocess), so NumPy's per-call Python dispatch (about 1-2 us) is counted on one side only. That is most of the small-size headline: mean/1K is 1.8 us vs 133 ns and var/1K 7.1 us vs 247 ns, and those timings are not what `import ferray as np` would see through its Python bindings. At 1M elements ferray's ufuncs run on rayon's global pool (an 8-thread P-core pool) against single-threaded NumPy, which accounts for the 4.2x sin/cos; where both are bandwidth-bound NumPy still wins (mean/1M 1.3x).

**Why tier C:** First-party; the benchmark script, hardware, NumPy and Rust versions and build flags are published, but the two sides are timed in different processes and languages, so the ratios do not describe either the Rust or the Python use on its own.

## Use it when

- Rust code that wants a NumPy-shaped array API, where the in-process Rust timings apply
- Large float64 transcendental or FFT work where multi-threaded kernels pay off

## Skip it when

- Python code expecting the README ratios at small sizes: they exclude the Python call overhead the bindings add
- Bandwidth-bound reductions on large arrays, where NumPy is level or ahead

## How it is fast

Runtime-dispatched SIMD kernels (pulp) for ufuncs and reductions, rayon parallelism above about 100K elements, a hand-tuned GEMM on faer, and rustfft with plan caching; called from Rust there is no interpreter dispatch per operation.

## What it costs

- A reimplementation: numerical results differ from NumPy by a few ULP in places (the report lists the tolerances)
- Multi-threaded by default, which competes with other parallelism in the process

## Problems with the evidence

- NumPy timed from Python per call; ferray timed inside a Rust benchmark binary run as a subprocess
- Large-size wins come from rayon multi-threading against single-threaded NumPy
- The Python bindings themselves are not benchmarked

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> **Faster than NumPy** on 40 of 55 benchmarks (73 %)
>
> — [github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52…](https://github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52fedbfb0a68/README.md)

> Benchmarked against NumPy 2.4.4 on Linux (Rust 1.95, LTO, target-cpu=native, Raptor Lake 14700K with 8-thread P-core pool).
>
> — [github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52…](https://github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52fedbfb0a68/README.md)

> **Environment:** Linux 6.6.87 (WSL2), Python 3.13.12, NumPy 2.4.4, Rust 1.95 (release, LTO, target-cpu=native)
>
> — [github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52…](https://github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52fedbfb0a68/BENCHMARKS.md)

> | mean     | 1K   | 1.8 us    | 133 ns     | **13.4x** | **ferray** |
>
> — [github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52…](https://github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52fedbfb0a68/BENCHMARKS.md)

> | mean     | 1M   | 140.3 us  | 176.9 us   | 1.3x   | NumPy  |
>
> — [github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52…](https://github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52fedbfb0a68/BENCHMARKS.md)

> | var      | 1K   | 7.1 us    | 247 ns     | **28.8x** | **ferray** |
>
> — [github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52…](https://github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52fedbfb0a68/BENCHMARKS.md)

> | sin      | 1M   | 8.84 ms   | 2.10 ms    | **4.2x** | **ferray** |
>
> — [github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52…](https://github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52fedbfb0a68/BENCHMARKS.md)

> | 64     | 2.4 us   | 138 ns   | **17.2x** | **ferray** |
>
> — [github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52…](https://github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52fedbfb0a68/BENCHMARKS.md)

> t0 = time.perf_counter_ns()         func(data)         t1 = time.perf_counter_ns()
>
> — [github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52…](https://github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52fedbfb0a68/benchmarks/speed_benchmark.py)

> result = subprocess.run(         [bench_bin, "batch"],
>
> — [github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52…](https://github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52fedbfb0a68/benchmarks/speed_benchmark.py)

> /// Uses rayon's **global** pool via `par_chunks_mut`
>
> — [github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52…](https://github.com/dollspace-gay/ferray/blob/63fde06c3f6c5b4650e1f4b8c5ad52fedbfb0a68/ferray-ufunc/src/helpers.rs)

</details>

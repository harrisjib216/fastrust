# pyvolr (Black-Scholes-Merton pricing, Greeks and implied volatility in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3 abi3, rayon)` · `MIT OR Apache-2.0` · 🟢 active

> A Let's-Be-Rational Black-Scholes library in Rust: hundreds of times faster than vollib in batch and competitive with numba and opengreeks, with f64-exact deep-OTM implied vols.

| | |
|---|---|
| **Beats** | vollib 1.0.11 (pure-Python py_vollib successor, scalar loop), plus fast-vollib 0.1.6 (numba) and opengreeks 0.2.0 (Rust) |
| **Claimed result** | Implied vol, 1M: 27.1 ms vs fast-vollib 53.2 ms, opengreeks 331 ms, vollib ≈9.7 s (extrapolated); 10k: 449 µs vs vollib 97.7 ms. Price 1M: 4.2 ms vs 4.4 ms and 21.9 ms. Slower on scalar calls than opengreeks (0.25 µs vs 0.13 µs) and on 10k Greeks than fast-vollib (251 µs vs 191 µs) |
| **Workload** | Black-Scholes price, implied volatility and five Greeks: scalar calls and vectors of 10k and 1M strikes |
| **Metric** | wall time per call or per batch |
| **Hardware** | Apple M4 Pro |
| **OS** | macOS |
| **Toolchain** | pyvolr 0.1.5-0.1.7 (per row); Python 3.12 bench env with vollib 1.0.11, opengreeks 0.2.0, fast-vollib[numba] 0.1.6 |
| **Last commit** | 2026-12-03 |
| **Platforms** | abi3 wheels for Linux x86_64/aarch64, macOS Intel/Apple Silicon, Windows x86_64; CPython 3.10-3.14 and 3.14t |
| **Install** | pip install pyvolr |
| **Links** | [repository](https://github.com/yipjunkai/pyvolr) · [documentation](https://pypi.org/project/pyvolr/) · [benchmark](https://github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df311fa56/bench/compare_new_entrants.py) |

## Verdict

Against the default, vollib, the batch gap is large and real (1M implied vols: 27.1 ms vs an extrapolated ≈9.7 s; 10k: 449 µs vs 97.7 ms), though vollib is scalar-only, so part of that is batching. Against the fast alternatives the README is candid: it loses scalar calls to opengreeks (0.25 µs vs 0.13 µs price, 0.50 µs vs 0.21 µs IV) and 10k price and Greeks to fast-vollib's numba backend, and ties fast-vollib on 1M Greeks. Its 1M-row wins over opengreeks (4.2 ms vs 21.9 ms price, 27.1 ms vs 331 ms IV) come partly from rayon using all cores of an M4 Pro, which the README attributes to parallelism. Its distinguishing claim is tail accuracy for deep out-of-the-money implied vols.

**Why tier A:** First-party, with public comparison scripts, competitor versions pinned in the justfile, the machine named and the pyvolr version per row; JIT warm-up excluded and stated, vollib's 1M rows extrapolated and marked; no date stated.

## Use it when

- You price or invert option chains with vollib/py_vollib in Python loops
- You need implied vols that stay accurate deep out of the money

## Skip it when

- You make mostly single scalar calls: opengreeks is about 2x faster per call
- You already use fast-vollib's numba backend for 10k-row prices or Greeks

## How it is fast

Compiled Let's-Be-Rational and normalised-Black kernels over NumPy arrays, releasing the GIL and fanning out to rayon above per-endpoint size thresholds.

## What it costs

- Normalised-Black price engine is ~2.3x slower per core than the textbook formula, in exchange for tail accuracy

## Problems with the evidence

- 1M-row comparisons with opengreeks pit rayon on all cores against a per-core kernel
- vollib's 1M figures are extrapolated from 100k
- Rows were measured on different pyvolr versions (0.1.5-0.1.7)

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | `bs.implied_vol`, 1M          |  **27.1 ms** |             53.2 ms |           331 ms |        ≈9.7 s ³ |
>
> — [github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df3…](https://github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df311fa56/README.md)

> | `bs.implied_vol`, 10k         |   **449 µs** |              727 µs |          3.35 ms |         97.7 ms |
>
> — [github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df3…](https://github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df311fa56/README.md)

> | `bs.price`, 1M strikes        |   **4.2 ms** |              4.4 ms |          21.9 ms |          1.53 s |
>
> — [github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df3…](https://github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df311fa56/README.md)

> | `bs.price`, scalar ⁴          |      0.25 µs |               88 µs |      **0.13 µs** |          1.5 µs |
>
> — [github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df3…](https://github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df311fa56/README.md)

> | `bs.greeks` (all 5), 10k      |       251 µs |          **191 µs** |           566 µs |         47.0 ms |
>
> — [github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df3…](https://github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df311fa56/README.md)

> ³ Extrapolated ×10 from the measured 100k-row time (scalar loop).
>
> — [github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df3…](https://github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df311fa56/README.md)

> Measured on an Apple M4 Pro: `price` vector rows on pyvolr 0.1.7 (the parallel path), scalar rows on 0.1.6 (the scalar fast path), IV and Greeks rows and the accuracy chart unchanged from 0.1.5
>
> — [github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df3…](https://github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df311fa56/README.md)

> ¹ The numba backend — fast-vollib's fast CPU path (a plain `pip install fast-vollib` runs its numpy backend, 5–7× slower). One-time ~0.4 s JIT warmup per function excluded.
>
> — [github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df3…](https://github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df311fa56/README.md)

> --with 'vollib==1.0.11' --with 'opengreeks==0.2.0' --with 'fast-vollib[numba]==0.1.6'
>
> — [github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df3…](https://github.com/yipjunkai/pyvolr/blob/4fd39e3ab9f8227cac703148e4ae074df311fa56/justfile)

</details>

# frozndict (immutable dictionary in Rust for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 and napi-rs bindings)` · `MIT` · 🟢 active

> Rust-backed immutable dict for Python that copies, hashes and iterates faster than the C frozendict but looks up 1.5x and constructs 12.8x slower in its own benchmark.

| | |
|---|---|
| **Beats** | frozendict (the C-accelerated PyPI package), with Python dict and immutables.Map also measured |
| **Claimed result** | 1000-element dict, frozndict vs frozendict (C): Construction 98.72 µs vs 7.73 µs; Clone 117.24 ns vs 69.13 ns; Equality 34.92 ns vs 19.61 µs (self-comparison); Iteration 4.13 µs vs 7.19 µs; copy() 63.25 ns vs 323.22 ns ('5× faster'); hash() 45.25 ns vs 168.11 ns; Lookup 82.98 ns vs 56.03 ns (Python dict 33.33 ns) |
| **Workload** | Micro-operations on a 1,000-entry str-to-int mapping: construction, clone, equality, iteration, copy, hash, single-key lookup |
| **Metric** | Time per operation (timeit, min of 7 runs x 2,000 iterations) |
| **Hardware** | x86-64 Linux machine (unspecified) |
| **OS** | Linux |
| **Toolchain** | Python 3.12; LTO=fat, opt-level=3, codegen-units=1, panic=abort, target-cpu=native |
| **Measured** | 2026-09-19 |
| **Last commit** | 2026-11-14 |
| **Platforms** | CPython wheels (frozndict), Node.js add-on, Rust crate |
| **Install** | pip install frozndict |
| **Links** | [repository](https://github.com/wiseaidev/frozndict) · [documentation](https://docs.rs/frozendict) · [benchmark](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md) |

## Verdict

The README says frozndict heavily outperforms its C counterparts, but its own table has it 1.5x slower than frozendict on lookup (82.98 vs 56.03 ns) and 12.8x slower to construct (98.72 vs 7.73 µs) (derived from page data), the two operations most code does most. Its wins are copy (63.25 vs 323.22 ns), hash and iteration (4.13 vs 7.19 µs, 1.7x rather than the 1.9x the text states). The equality row times fd == fd, an object compared with itself, which frozndict answers by pointer identity while dict and frozendict walk every entry.

**Why tier C:** First-party timeit script in the repository with Python version and Rust build flags given, but the machine is only 'x86-64 Linux'.

## Use it when

- Immutable mappings that are copied, hashed or iterated far more often than they are built or looked up in

## Skip it when

- Lookup-heavy code: Python dict and frozendict are faster
- Mappings built frequently, where construction is an order of magnitude slower

## How it is fast

Keys and values sit in two contiguous sorted arrays behind a shared Arc, so copies are a reference-count increment, the hash is precomputed once at construction, and iteration walks contiguous memory; lookups use binary search instead of hashing, which is why they are slower at 1,000 entries.

## What it costs

- Binary-search lookups (O(log n))
- Binary wheel dependency

## Problems with the evidence

- Equality is benchmarked as an object compared with itself
- The README's 1.9x iteration figure does not match its own table (about 1.7x)
- Built with target-cpu=native for the benchmark, unlike distributed wheels; machine unspecified

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> `frozndict` operates natively at the mathematical speed limits of the hardware, heavily outperforming its C counterparts and standard dictionary data structures on several fronts.
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md)

> measured on x86-64 Linux with `LTO=fat`, `opt-level=3`, `codegen-units=1`, `panic=abort`, `target-cpu=native`.
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md)

> | Construction           | 6.41 µs 🏆  | 7.73 µs        | 244.91 µs      | 98.72 µs     |
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md)

> | Clone O(1)             | 6.37 µs     | 69.13 ns 🏆    | 411.89 ns      | 117.24 ns    |
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md)

> | Equality               | 19.18 µs    | 19.61 µs       | 24.39 ns 🏆    | 34.92 ns     |
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md)

> | Iteration              | 7.10 µs     | 7.19 µs        | 14.89 µs       | 4.13 µs 🏆   |
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md)

> | copy()                 | 6.45 µs     | 323.22 ns      | 310.04 µs      | 63.25 ns 🏆  |
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md)

> | hash()                 | N/A         | 168.11 ns      | 45.38 ns       | 45.25 ns 🏆  |
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md)

> | Lookup                 | 33.33 ns 🏆 | 56.03 ns       | 47.48 ns       | 82.98 ns     |
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md)

> > Benchmarked with `timeit` (min of 7 runs × 2 000 iterations). Python 3.12.
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md)

> At 1000 elements, `frozndict` iterates **1.9× faster than `frozendict` (C)**
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md)

> `frozndict` is **5× faster than `frozendict` (C)** on copy.
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/README.md)

> "Equality":     bench("fd == fd", globals_={"fd": fd_rs}),
>
> — [github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc1…](https://github.com/wiseaidev/frozndict/blob/bb145562b11deb22b7a77f0393cabc136edb77a8/benchmarks/bench_compare.py)

</details>

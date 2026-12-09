# wigners (Wigner 3j / Clebsch-Gordan coefficients)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer algebra](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust Wigner 3j and Clebsch-Gordan coefficients, 30x to 40x faster than wigner-symbols and far faster than SymPy for small j, but behind a C++ library at small j and behind wigxjpf at large j.

| | |
|---|---|
| **Beats** | SymPy's physics.wigner (1.11), plus wigner-symbols (Rust, GMP), WignerSymbols.jl, wigxjpf (C) and 0382/WignerSymbol (C++) |
| **Claimed result** | All 3j symbols up to max_angular 8 / 20 on an Apple M1 Max: wigners 4.60 ms / 572 ms, wigner-symbols 181 ms / -, WignerSymbols.jl 21.1 ms / 3.09 s, wigxjpf 7.65 ms / 1.24 s, 0382/WignerSymbol 2.26 ms / 320 ms, sympy 1.15 s / -. Large j (300, 100, 250): wigners 29.2 ms, wigner-symbols 13.8 ms, wigxjpf 7.45 ms, sympy 2.34 s. |
| **Workload** | Computing every Wigner 3j symbol for j1, j2, j3 up to a maximum angular momentum after clearing caches, and a large-j case with m from -10 to 10 |
| **Metric** | total time |
| **Hardware** | Apple M1 Max (10 cores) |
| **Last commit** | 2026-07-27 |
| **Platforms** | Any Rust target; Python wheels (pip install wigners) |
| **Install** | cargo add wigners |
| **Links** | [repository](https://github.com/luthaf/wigners) · [documentation](https://docs.rs/wigners) · [benchmark](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md) |

## Verdict

For all symbols up to a small maximum angular momentum, wigners is 130x to 570x faster than SymPy, 32x to 43x faster than wigner-symbols and 1.25x to 2.2x faster than wigxjpf. It is not the fastest library in its own table: the C++ 0382/WignerSymbol is 1.8x to 2.7x faster at every size. At large j it is the slowest compiled option, 3.9x behind wigxjpf and 2.1x behind wigner-symbols, as the README notes. Only integer j is supported.

**Why tier C:** First-party benchmark with the machine stated and a harness for every library in the repository (criterion, Python and Julia scripts), but no compiler versions or flags.

## Use it when

- Many 3j/CG coefficients for small to moderate integer j, from Rust or Python, without a GMP or C dependency
- WebAssembly or MSVC builds where GMP-based libraries are awkward

## Skip it when

- Large angular momenta: wigxjpf is several times faster
- Half-integer j, or 6j/9j symbols, which it does not implement
- Peak small-j speed with C++ available: 0382/WignerSymbol is about twice as fast

## How it is fast

Factorials are kept as prime factorizations so coefficients stay in exact rational-root form (sign * sqrt(s/n)) until the end, with recent results cached; this avoids GMP big-integer arithmetic for the small and moderate j typical of machine-learning descriptors.

## What it costs

- Integer j only; no 6j or 9j symbols
- Scales worse than GMP-based code as j grows

## Problems with the evidence

- Benchmarks run on one Apple M1 Max with no compiler versions or flags
- Times include clearing wigners' cache before the loop, but caching still helps within it

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Here are the results on an Apple M1 Max (10 cores) CPU, against a handful of other libraries:
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

> | wigners (this)             |  0.190 ms     | 4.60 ms | 36.5 ms | 172 ms  | 572 ms |
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

> | wigner-symbols v0.5        |  6.00 ms      | 181 ms  | 1.53 s  | 7.32 s  |   /    |
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

> | WignerSymbols.jl v2.0      |  1.09 ms      | 21.1 ms | 179 ms  | 902 ms  | 3.09 s |
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

> | wigxjpf v1.11              |  0.237 ms     | 7.65 ms | 68.3 ms | 342 ms  | 1.24 s |
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

> | 0382/WignerSymbol vf8c8dce |  0.070 ms     | 2.26 ms | 19.3 ms | 93.5 ms | 320 ms |
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

> | sympy v1.11                |  24.8 ms      | 1.15 s  | 20.8 s  |    /    |   /    |
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

> | code & version             | j1=300, j2=100, j3=250  |
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

> | wigners (this)             |  29.2 ms                |
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

> | wigner-symbols v0.5        |  13.8 ms                |
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

> | wigxjpf v1.11              |  7.45 ms                |
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

> | sympy v1.11                |  2.34 s                 |
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

> As you can see in the benchmarks above, this usage of GMP becomes an advantage for large j, where the algorithm used in this crate does not scale as well.
>
> — [github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d615179…](https://github.com/luthaf/wigners/blob/2edadf9a47322aa7d645cc3a2af32d6151799205/README.md)

</details>

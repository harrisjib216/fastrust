# astral-ini (Astral's INI parser for Python packaging, used by uv)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Astral's INI parser for Python packaging files: about 8x faster than the configparser crate.

| | |
|---|---|
| **Beats** | The configparser crate 3.2.0, which uv used before |
| **Claimed result** | Geometric speedup over configparser 3.2.0: 8.12x parse-and-drop on 11 captured files (6.75x with owned extraction), 9.58x on 12 synthetic cases; smallest case 1.77x. README: pip entry points 0.34 µs vs 2.06 µs, setuptools 3.36 µs vs 34.34 µs |
| **Workload** | Parse and drop, or parse and extract owned entry points / package name, for real entry_points.txt and setup.cfg files from nine packages plus synthetic INI cases. |
| **Metric** | time per document (geometric mean of six paired rounds) |
| **Hardware** | AMD EPYC Milan VM, pinned to one CPU |
| **OS** | Linux x86-64, glibc 2.39 |
| **Toolchain** | rustc 1.98.1-dev (LLVM 22.1.8), opt-level 3, thin LTO, one codegen unit |
| **Measured** | 2026-10-07 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target |
| **Install** | cargo add astral-ini |
| **Links** | [repository](https://github.com/astral-sh/astral-ini) · [documentation](https://docs.rs/astral-ini) · [benchmark](https://github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa561585430d5bf7787c/docs/performance.md) |

## Verdict

On 11 captured entry_points.txt and setup.cfg files astral-ini parsed 8.12x faster than configparser (geometric mean, system allocator) and 9.58x on 12 synthetic cases, and every case was faster in all six paired rounds; the smallest gain was 1.77x. Part of the gap is API: configparser returns an owned, cloned map while astral-ini borrows the input, and it made about a tenth of the allocations.

**Why tier A:** First-party, with public benchmark code and analysis script, and the page states the CPU, OS, pinning, rustc build, optimization settings, rounds and sample counts.

## Use it when

- Reading Python packaging INI files (entry_points.txt, setup.cfg) or other ConfigParser-style files read-only

## Skip it when

- You need interpolation, writing, mutation or merging files: they are out of scope

## How it is fast

Borrows names and values from the input instead of building an owned map, so it makes about a tenth of configparser's allocations, and parses line by line without the crate's clone of the result.

## What it costs

- Read-only, ConfigParser(interpolation=None) semantics only

## Problems with the evidence

- First-party, on a shared VM; small files where the absolute times are microseconds
- configparser has no API that avoids cloning its result, so part of the gain is API shape rather than parsing speed
- All code was written by an AI agent (GPT-6 Astra in Codex), per the README; version 0.0.x

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | astral-ini         | 0.34 |  1.27 |       3.36 |       1.99 |               0.97 |
>
> — [github.com/astral-sh/astral-ini/blob/9794d3815f03bc913a6d884c7c4bb0…](https://github.com/astral-sh/astral-ini/blob/9794d3815f03bc913a6d884c7c4bb0f6386e1cf9/README.md)

> | configparser 3.2.0 | 2.06 |  9.26 |      34.34 |      17.97 |               5.98 |
>
> — [github.com/astral-sh/astral-ini/blob/9794d3815f03bc913a6d884c7c4bb0…](https://github.com/astral-sh/astral-ini/blob/9794d3815f03bc913a6d884c7c4bb0f6386e1cf9/README.md)

> additional documentation were authored entirely by GPT-6 Astra in Codex.
>
> — [github.com/astral-sh/astral-ini/blob/9794d3815f03bc913a6d884c7c4bb0…](https://github.com/astral-sh/astral-ini/blob/9794d3815f03bc913a6d884c7c4bb0f6386e1cf9/README.md)

> Interpolation, writing, mutation, and merging multiple files are outside its scope.
>
> — [github.com/astral-sh/astral-ini/blob/9794d3815f03bc913a6d884c7c4bb0…](https://github.com/astral-sh/astral-ini/blob/9794d3815f03bc913a6d884c7c4bb0f6386e1cf9/README.md)

> On a Linux x86-64 AMD EPYC Milan VM with glibc 2.39, pinned to CPU 26, the 2026-10-07 run measured these geometric speedups over `configparser`.
>
> — [github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa56158543…](https://github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa561585430d5bf7787c/docs/performance.md)

> | 11 captured files | Parse and drop | 8.12× (8.06–8.17×) | 7.31× (7.23–7.39×) |
>
> — [github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa56158543…](https://github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa561585430d5bf7787c/docs/performance.md)

> | 11 captured files | Owned extraction | 6.75× (6.68–6.96×) | 6.13× (5.95–6.24×) |
>
> — [github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa56158543…](https://github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa561585430d5bf7787c/docs/performance.md)

> | 12 synthetic cases | Parse and drop | 9.58× (9.36–9.70×) | 8.76× (8.47–9.08×) |
>
> — [github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa56158543…](https://github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa561585430d5bf7787c/docs/performance.md)

> The smallest geometric speedup was 1.77× for the synthetic comment-heavy parse;
>
> — [github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa56158543…](https://github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa561585430d5bf7787c/docs/performance.md)

> rustc 1.98.1-dev (`f6270311094`, LLVM 22.1.8), optimization level 3, thin LTO, and one codegen unit.
>
> — [github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa56158543…](https://github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa561585430d5bf7787c/docs/performance.md)

> `configparser` has no public parsing API that omits that result clone.
>
> — [github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa56158543…](https://github.com/astral-sh/astral-ini/blob/8fbda71fef28a5156f30fa561585430d5bf7787c/docs/performance.md)

</details>

# astral-mail-headers (Astral's METADATA/PKG-INFO/WHEEL header parser, used by uv)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Astral's parser for Python package metadata headers: 3x to 20x faster than mailparse.

| | |
|---|---|
| **Beats** | The mailparse crate 0.16.1 |
| **Claimed result** | Dependency-metadata extraction: backcall 0.53 µs vs mailparse 2.37 µs; Apache Airflow 78.19 vs 260.62 µs; NumPy 9.67 vs 195.41 µs; pandas 25.07 vs 288.96 µs. Publication metadata, NumPy: 30.28 vs 373.59 µs. WHEEL headers: 0.53 to 0.64 µs vs 1.15 to 1.42 µs |
| **Workload** | Parse wheel METADATA, PKG-INFO and WHEEL files of nine packages, extract owned fields for dependency resolution or publishing, and drop the output. |
| **Metric** | time per document (µs, median of three session medians) |
| **Hardware** | Shared KVM VM on an AMD EPYC-Milan processor, pinned to one vCPU |
| **OS** | Linux 6.8.0, glibc 2.39 |
| **Toolchain** | rustc 1.98.1-dev (f62703110 2026-09-08), thin LTO, one codegen unit, system allocator |
| **Measured** | 2026-10-06 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Any Rust target |
| **Install** | cargo add astral-mail-headers |
| **Links** | [repository](https://github.com/astral-sh/astral-mail-headers) · [documentation](https://docs.rs/astral-mail-headers) · [benchmark](https://github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b23028f892bc11f5beecd74d/docs/performance.md) |

## Verdict

Extracting the dependency fields from wheel METADATA, astral-mail-headers took 0.53 to 78.19 µs against 2.37 to 288.96 µs for mailparse, 3.3x to 20x (derived from page data), with the largest gains on long folded license headers (NumPy 9.67 against 195.41 µs). On the tiny WHEEL files the gain is about 2x. The workloads are Python packaging metadata, not general e-mail.

**Why tier A:** First-party, with public harness and per-session CSVs, and the page states the date, mailparse version, CPU, OS, rustc build and profile settings.

## Use it when

- Reading METADATA, PKG-INFO or WHEEL files in Python packaging tools

## Skip it when

- General e-mail or MIME parsing: MIME parsing, writing and mutation are out of its scope

## How it is fast

Headers borrow the input and are decoded only when a value is asked for, and the body is left opaque, where mailparse decodes and allocates every header up front.

## What it costs

- Headers only, with Python compat32 parsing rules

## Problems with the evidence

- First-party numbers on a shared VM; the page says they describe this corpus and host
- All code was written by an AI agent (GPT-6 Astra in Codex), per the README; version 0.0.1

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | astral-mail-headers |     0.53 |     2.14 |          78.19 |   9.67 |  25.07 |
>
> — [github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b2302…](https://github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b23028f892bc11f5beecd74d/README.md)

> | mailparse           |     2.37 |     9.03 |         260.62 | 195.41 | 288.96 |
>
> — [github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b2302…](https://github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b23028f892bc11f5beecd74d/README.md)

> | astral-mail-headers |     1.62 |     5.10 |          91.48 |  30.28 |  52.62 |
>
> — [github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b2302…](https://github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b23028f892bc11f5beecd74d/README.md)

> | mailparse           |     6.20 |    19.91 |         367.20 | 373.59 | 533.58 |
>
> — [github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b2302…](https://github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b23028f892bc11f5beecd74d/README.md)

> | astral-mail-headers |     0.64 |     0.56 |           0.55 |  0.53 |   0.53 |
>
> — [github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b2302…](https://github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b23028f892bc11f5beecd74d/README.md)

> | mailparse           |     1.42 |     1.20 |           1.19 |  1.15 |   1.16 |
>
> — [github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b2302…](https://github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b23028f892bc11f5beecd74d/README.md)

> The body remains opaque; MIME parsing, writing, and mutation are outside the library's scope.
>
> — [github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b2302…](https://github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b23028f892bc11f5beecd74d/README.md)

> additional documentation were authored entirely by GPT-6 Astra in Codex.
>
> — [github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b2302…](https://github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b23028f892bc11f5beecd74d/README.md)

> Measurements were collected on October 6, 2026, from clean source at
>
> — [github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b2302…](https://github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b23028f892bc11f5beecd74d/docs/performance.md)

> using mailparse 0.16.1, the system allocator, thin LTO, and one codegen unit. The compiler was `rustc 1.98.1-dev (f62703110 2026-09-08)` from `ohm-1.98.1-1`, with Ohm's experimental Cargo defaults disabled. The shared KVM VM used an AMD EPYC-Milan processor, Linux 6.8.0, and glibc 2.39.
>
> — [github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b2302…](https://github.com/astral-sh/astral-mail-headers/blob/9674eb4c77aa66f1b23028f892bc11f5beecd74d/docs/performance.md)

</details>

# valgebra (runtime type and schema validation for Python, compiled in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Schema validation](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT OR Apache-2.0` · 🟢 active

> A membership-only runtime validator that compiles a schema to a Rust tree: 4-11x faster than strict pydantic and hundreds to thousands of times faster than jsonschema.

| | |
|---|---|
| **Beats** | jsonschema (Draft202012Validator.is_valid, pure Python) and pydantic's strict TypeAdapter (Rust core) |
| **Claimed result** | list[int], 10,000 elements: 10.4 vs 87.2 (pydantic strict) vs 25,410 us (jsonschema); closed record, 50 int fields: 0.481 vs 2.02 vs 133 us; nested list depth 25: 0.183 vs 2.04 vs 75.6 us. vs pydantic 11.2x, 8.4x, 4.2x; vs jsonschema 2,438x, 413x, 276x |
| **Workload** | Validating values that pass: a 10,000-element list[int], a closed 50-field int record (TypedDict / additionalProperties: false) and a 25-deep nested list, end to end from Python |
| **Metric** | median time per validation call |
| **Hardware** | AMD Ryzen 7 PRO 7840U (Zen 4, 8c/16t) |
| **OS** | Linux 6.18 under WSL2 |
| **Toolchain** | rustc 1.100.0; CPython 3.15.2 built with --enable-optimizations --with-lto, CC=clang, -march=native, GIL enabled; library versions pinned in uv.lock |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPython 3.11+ including free-threaded builds |
| **Install** | pip install valgebra |
| **Links** | [repository](https://github.com/ppigazzini/valgebra) · [documentation](https://ppigazzini.github.io/valgebra/) · [benchmark](https://github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a1218563063243ecb82/docs/guides/performance.md#baseline-matrix) |

## Verdict

Checking a passing 10,000-element list[int] takes 10.4 µs against 87.2 µs for strict pydantic and 25,410 µs for jsonschema; across three shapes valgebra is 4.2-11.2x faster than pydantic and 276-2,438x faster than jsonschema. The page itself says the comparison is not apples-to-apples: pydantic also constructs output, and the comparison leaves out typeguard and beartype, which by default sample instead of reading every element.

**Why tier A:** First-party but fully specified: CPU, OS, rustc 1.100.0, a PGO/LTO CPython 3.15.2 build with flags, harness and lockfile-pinned versions, medians with spreads, and a CI regression gate.

## Use it when

- Checking that values you already hold match a type, for example at function or message boundaries, many times per second
- Replacing jsonschema validation of in-memory Python data where speed matters

## Skip it when

- You need parsing with coercion into typed models, which is pydantic's job
- Validating untrusted JSON documents against an existing JSON Schema that valgebra cannot express

## How it is fast

A schema is compiled once into a Rust validator tree, and each validation crosses into Rust once and walks the object in place, with no copy, coercion or output construction, unlike pydantic which builds a new value and jsonschema which interprets the schema in Python per element.

## What it costs

- A new schema algebra to learn rather than JSON Schema or annotated models

## Problems with the evidence

- Pre-alpha (0.0.x)
- pydantic does strictly more work on the record shape (it constructs output)
- Free-threaded CPython takes 1.4-2.8x as long to walk a container, per the page

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Machine class: AMD Ryzen 7 PRO 7840U (Zen 4, 8c/16t, up to 5.1 GHz, a 2023-era mobile part) under WSL2 on Linux 6.18. Toolchain: rustc 1.100.0
>
> — [github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a121856306…](https://github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a1218563063243ecb82/docs/guides/performance.md)

> CPython 3.15.2 built from source with `--enable-optimizations --with-lto`, `CC=clang` and `CFLAGS=-march=native -mtune=native`, and **the GIL enabled**
>
> — [github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a121856306…](https://github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a1218563063243ecb82/docs/guides/performance.md)

> | `list[int]`, 10,000 elements | 10.4 +/- 0.18 us | 87.2 +/- 1.2 us | 25,410 +/- 650 us | | Closed record, 50 int fields | 0.481 +/- 0.015 us | 2.02 +/- 0.12 us | 133 +/- 3.1 us | | Nested `list[...]`, depth 25 | 0.183 +/- 0.037 us | 2.04 +/- 0.045 us | 75.6 +/- 2.4 us |
>
> — [github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a121856306…](https://github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a1218563063243ecb82/docs/guides/performance.md)

> **11.2x** faster on deep nesting, **8.4x** on the large flat array, **4.2x** on the wide record.
>
> — [github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a121856306…](https://github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a1218563063243ecb82/docs/guides/performance.md)

> It is consistently far ahead of pure-Python jsonschema — 2,438x on the array, 413x on the nesting and 276x on the record.
>
> — [github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a121856306…](https://github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a1218563063243ecb82/docs/guides/performance.md)

> - **pydantic** (`TypeAdapter.validate_python`, strict mode) validates *and   constructs* a value.
>
> — [github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a121856306…](https://github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a1218563063243ecb82/docs/guides/performance.md)

> The comparison is not apples-to-apples and is gated against regression in CI
>
> — [github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a121856306…](https://github.com/ppigazzini/valgebra/blob/e2f9390daf7bb04f4de05a1218563063243ecb82/README.md)

</details>

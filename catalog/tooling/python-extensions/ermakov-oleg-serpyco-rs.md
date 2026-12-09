# serpyco-rs (dataclass serialization and validation, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟢 active

> Rust-backed dataclass (de)serializer with validation; loads about 53x faster than marshmallow and 3x faster than pydantic or mashumaro in its own benchmark, with dump gains much smaller.

| | |
|---|---|
| **Beats** | marshmallow 4.3.0 (via marshmallow-dataclass), the common pure-Python schema library; also mashumaro 3.22 (pure-Python code generation), serpyco 1.3.13 (Cython) and pydantic 2.13.4 |
| **Claimed result** | Median latency relative to serpyco-rs, Linux ARM64: load marshmallow 53.66, serpyco 9.19, pydantic 3.55, mashumaro 3.05; dump marshmallow 17.45, pydantic 3.3, mashumaro 1.13, serpyco 1.04. Apple M4 Max: load marshmallow 53.11, mashumaro 2.96; dump marshmallow 17.94, mashumaro 1.35, serpyco 1.11 |
| **Workload** | Dump a nested dataclass instance to Python primitives, and load it back with validation, using each library's schema for the same dataclass (pytest-benchmark, medians). |
| **Metric** | latency |
| **Hardware** | Apple M4 Max (36 GB) for the macOS table; Linux table on an unnamed ARM64 machine |
| **OS** | macOS Sequoia 15.6; Debian 13 ARM64 |
| **Toolchain** | Python 3.14; marshmallow 4.3.0, mashumaro 3.22, pydantic 2.13.4, serpyco 1.3.13 (uv.lock) |
| **Last commit** | 2026-09-22 |
| **Platforms** | CPython 3.10+ wheels for Linux, macOS and Windows |
| **Install** | pip install serpyco-rs |
| **Links** | [repository](https://github.com/ermakov-oleg/serpyco-rs) · [documentation](https://pypi.org/project/serpyco-rs/) · [benchmark](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md) |

## Verdict

The README's tables show loading (deserializing with validation) a nested dataclass about 53x faster than marshmallow on both Linux ARM64 and an Apple M4 Max, and 3x faster than mashumaro and pydantic. Dumping is 17-18x faster than marshmallow and 3.3-3.5x faster than pydantic, but only 1.04-1.35x faster than mashumaro and the Cython serpyco, so the large gains are mostly on load and against marshmallow. The README omits msgspec, which the same harness also benchmarks.

**Why tier A:** First-party, but the pytest-benchmark harness and every competitor's schema are in the repository, competitor versions are pinned in uv.lock, and OS, Python version and (on macOS) CPU are stated.

## Use it when

- You load and validate dataclasses from JSON-like dicts at high volume (API payloads, message consumers)
- You are on marshmallow or serpyco and want a dataclass-native replacement

## Skip it when

- You mainly dump objects: mashumaro and serpyco were within 1.04-1.35x on dump
- You are already on msgspec or pydantic v2's compiled core and do not need dataclasses specifically

## How it is fast

The dataclass's type hints are compiled once into a tree of Rust encoders and validators; each load or dump then walks the Python objects from Rust in one call, with no per-field Python function calls. marshmallow builds field objects and runs Python-level validation and post-load hooks for every field.

## What it costs

- A compiled dependency
- Works on dataclasses and TypedDicts with its own annotations for aliases and formats, not marshmallow schemas

## Problems with the evidence

- First-party benchmark of one nested schema
- The README tables leave out msgspec, which the harness in bench/compare also runs
- The Linux table names no CPU and no date is given for either table

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> Linux Debian 13 ARM64 / Python 3.14
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | serpyco_rs | 0.05 | 18212.1 | 1 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | mashumaro | 0.17 | 5975.3 | 3.05 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | pydantic | 0.19 | 5131 | 3.55 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | serpyco | 0.51 | 1979.7 | 9.19 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | marshmallow | 2.95 | 338.4 | 53.66 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | serpyco | 0.04 | 24676.2 | 1.04 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | mashumaro | 0.04 | 22632.2 | 1.13 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | pydantic | 0.13 | 7787.2 | 3.3 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | marshmallow | 0.68 | 1475.2 | 17.45 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> macOS Sequoia 15.6 / Apple M4 Max / 36GB RAM / Python 3.14
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | mashumaro | 0.14 | 7078.3 | 2.96 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | marshmallow | 2.53 | 394.7 | 53.11 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | serpyco | 0.04 | 27437.9 | 1.11 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | mashumaro | 0.04 | 22598.9 | 1.35 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> | marshmallow | 0.59 | 1700.5 | 17.94 |
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/README.md)

> 'marshmallow': marshmallow,     'mashumaro': mashumaro,     'msgspec_struct': msgspec_struct,
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/bench/compare/test_benchmarks.py)

> name = "marshmallow" version = "4.3.0"
>
> — [github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f5…](https://github.com/ermakov-oleg/serpyco-rs/blob/8a580ec31455b7a444c25adb9f56a5cc51348568/uv.lock)

</details>

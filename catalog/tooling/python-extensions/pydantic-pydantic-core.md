# pydantic-core (Pydantic V2's validation and serialization core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust core (PyO3) with a Python API; used through the pure-Python pydantic package` · `MIT` · 🟢 active

> The Rust core behind Pydantic V2; an independent benchmark has it about 6x faster than Pydantic V1, not the 17x its README states.

| | |
|---|---|
| **Beats** | Pydantic V1, the pure-Python (optionally Cython-compiled) validator it replaced: 1.9.1 in the maintainers' 2022 figures, 1.10.13 in msgspec's independent run |
| **Claimed result** | pydantic-core README: around 17x faster than pydantic V1. Pydantic V2 plan: between 4x and 50x faster than pydantic V1.9.1, and about 17x faster when validating a model containing a range of common fields. msgspec, JSON decode and validate into nested models: Pydantic 2.5.2 3.81 ms vs 1.10.13 25.29 ms (6.6x), encode 3.47 ms vs 19.61 ms (5.7x), peak memory 16.3 MiB vs 10.0 MiB (derived from page data). msgspec's text: msgspec ~12x faster than pydantic V2 and ~85x faster than pydantic V1 |
| **Workload** | Maintainers: pydantic-core's 2022 benchmark suite validating models and individual field types against pydantic V1.9.1. msgspec: build a tree of File and Directory models, then time model_dump_json against .json() and model_validate_json against parse_raw (JSON decoding plus validation into model instances), with timeit. |
| **Metric** | time |
| **Hardware** | '~2020 x86 Linux laptop' (msgspec); not stated for the maintainers' figures |
| **OS** | Linux (msgspec) |
| **Toolchain** | msgspec run on CPython 3.11 with pydantic 2.5.2 and 1.10.13 |
| **Measured** | 2023-12 |
| **Last commit** | 2026-12-07 |
| **Platforms** | CPython and PyPy wheels for Linux, macOS and Windows; also built for WebAssembly (Pyodide) |
| **Install** | pip install pydantic (which depends on pydantic-core 2.x) |
| **Links** | [repository](https://github.com/pydantic/pydantic) · [documentation](https://pypi.org/project/pydantic-core/) · [benchmark](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst) |

## Verdict

pydantic-core's README still says it is 'around 17x faster than pydantic V1', and the V2 plan put the range at 4x to 50x. Both figures come from pydantic-core's own pre-release microbenchmarks of 2022 against V1.9.1. msgspec's independent benchmark of the released libraries, decoding and validating JSON into nested models and dumping them back, has Pydantic 2.5.2 about 6.6x faster than 1.10.13 at decoding and 5.7x at encoding, with V2 using more memory. That is a large win, but well short of 17x.

**Why tier B:** msgspec's benchmark is independent of Pydantic (though by the author of a competing library), with public code and library versions and CPython 3.11 stated, but only '~2020 x86 Linux laptop' for hardware. The 17x and 4x-50x figures are first-party, from 2022, with no hardware stated, and the benchmarks they came from no longer compare against V1.

## Use it when

- You are still on Pydantic V1: V2 decoded and validated JSON about 6.6x faster in msgspec's benchmark
- You validate JSON input: model_validate_json avoids building intermediate dicts

## Skip it when

- Validation is your bottleneck and you can choose another library: msgspec measured itself about 12x faster than Pydantic V2 on the same workload
- Memory per process matters more than speed: V2 used 16.3 MiB against V1's 10.0 MiB in msgspec's benchmark (derived from page data)

## How it is fast

Pydantic V2 compiles each model into a tree of Rust validators and serializers once, at class creation, and runs them without going back into Python for built-in types. model_validate_json parses JSON (with jiter) and validates in a single pass, building model instances directly, where V1 parsed with json and then walked the resulting dicts in Python.

## What it costs

- V2 is not API-compatible with V1; migration usually needs code changes (validators, config, method names)
- Higher memory use after loading than V1 in msgspec's measurement, and a larger install (a compiled extension)
- Custom Python validators still run in Python and lose much of the speedup

## Problems with the evidence

- The 17x in the README dates from April 2022, before V2 was released, and the README was not changed when the repository was archived in November 2025; the current benchmarks under tests/benchmarks no longer import Pydantic V1
- The 4x-50x range compares pre-release pydantic-core with V1.9.1 on microbenchmarks; no workload or hardware was published with it
- msgspec's run is from December 2023 (Pydantic 2.5.2); pydantic-core has had many releases since (2.50.0 now), so the current gap may differ
- msgspec's author makes a competing library, and only one workload (a nested directory tree) was measured

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> Pydantic-core is currently around 17x faster than pydantic V1.
>
> — [github.com/pydantic/pydantic/blob/84e14d21349f98ac68a3de7d0df7d8904…](https://github.com/pydantic/pydantic/blob/84e14d21349f98ac68a3de7d0df7d8904f591b5f/pydantic-core/README.md)

> This repository is the (archived) original home of `pydantic-core`, which is a key piece of Pydantic >= 2. It now resides inside the main `pydantic` repository.
>
> — [github.com/pydantic/pydantic-core/blob/383eb95a19433754c0cecf7025b5…](https://github.com/pydantic/pydantic-core/blob/383eb95a19433754c0cecf7025b50c26b6d97a36/README.md)

> Looking at the pydantic-core benchmarks today, pydantic V2 is between 4x and 50x faster than pydantic V1.9.1.
>
> — [pydantic.dev/articles/pydantic-v2](https://pydantic.dev/articles/pydantic-v2)

> In general, pydantic V2 is about 17x faster than V1 when validating a model containing a range of common fields.
>
> — [pydantic.dev/articles/pydantic-v2](https://pydantic.dev/articles/pydantic-v2)

> - pydantic_ (both 1.10.13 and 2.5.2)
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> {"label": "pydantic v2", "encode": 0.0034702956599994648, "decode": 0.0038069566000012854, "memory": 16.26171875},         {"label": "pydantic v1", "encode": 0.01961492505001843, "decode": 0.02528851079996457, "memory": 10.03125},
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> In this benchmark ``msgspec`` is ~6x faster than ``mashumaro``, ~10x faster than ``cattrs``, and ~12x faster than ``pydantic`` V2, and ~85x faster than ``pydantic`` V1.
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> In all cases benchmarks were run on my local development machine (a ~2020     x86 Linux laptop) using CPython 3.11.
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> return Directory.model_validate_json(msg)
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/benchmarks/bench_validation/bench_pydantic.py)

> return Directory.parse_raw(msg)
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/benchmarks/bench_validation/bench_pydantic.py)

</details>

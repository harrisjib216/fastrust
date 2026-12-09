# e-serde (one Python API for YAML, TOML, JSON, JSONC, INI and CSV with Rust codecs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [YAML and TOML](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3) codecs plus msgspec for JSON` · `MIT` · 🟢 active

> A multi-format config library for Python whose Rust codecs decode YAML about 6x faster than PyYAML's C loader and INI about 11x faster than configparser.

| | |
|---|---|
| **Beats** | PyYAML with the C loader (CSafeLoader), ruamel.yaml, rtoml, tomlkit, configparser, orjson, pyjson5 and polars |
| **Claimed result** | 100 KB config decode: YAML 2.20 ms vs pyyaml C 12–16 ms (≈6×, ruamel 66×); TOML 1.53 ms vs rtoml 2.3–2.5 ms (1.5×); INI 2.00 ms vs configparser 22 ms (11×); JSON 0.17 ms tie with orjson; JSONC 0.79 ms vs pyjson5 0.39 ms (×0.5, slower) |
| **Workload** | Decode a 100 KB configuration document in each format |
| **Metric** | median decode time |
| **Toolchain** | CPython 3.14 (release build) |
| **Last commit** | 2026-12-07 |
| **Platforms** | CPython wheels |
| **Install** | pip install e-serde |
| **Links** | [repository](https://github.com/edamlabs/e-serde) · [documentation](https://pypi.org/project/e-serde/) · [benchmark](https://github.com/edamlabs/e-serde/blob/464a19d269fb025aad70856f1cecaa8881498de6/README.md#benchmarks) |

## Verdict

The README shows ties and a loss as well as wins. Decoding a 100 KB config: YAML 2.20 ms vs PyYAML's C loader 12-16 ms (about 6×; the committed rival code uses CSafeLoader when available), TOML 1.53 ms vs rtoml 2.3-2.5 ms (1.5×, both Rust), INI 2.00 ms vs configparser 22 ms (11×). JSON ties orjson because it uses msgspec's C decoder, and JSONC is behind pyjson5 (0.79 vs 0.39 ms). The hardware is not stated and only the medians are published.

**Why tier C:** First-party with a committed pytest-benchmark rival matrix and CPython 3.14 stated, but no hardware.

## Use it when

- You load YAML, TOML or INI configs in hot paths or at startup
- You want one API across config formats

## Skip it when

- You mainly parse JSONC (pyjson5 is faster) or JSON (orjson ties)

## How it is fast

Each format is parsed by a Rust codec into a shared primitive tree, with the GIL released so async decodes can run in parallel.

## What it costs

- Delegates JSON to msgspec, which holds the GIL

## Problems with the evidence

- No hardware stated
- YAML margin given as a range against PyYAML C

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> | JSON | 0.17 ms | orjson 0.17 ms | ≈ tie — same decoder (msgspec) | | YAML | 2.20 ms | pyyaml C 12–16 ms | ≈6× — ruamel 66× | | TOML | 1.53 ms | rtoml 2.3–2.5 ms | 1.5× — tomlkit 42× | | JSONC | 0.79 ms | pyjson5 0.39 ms | the one format behind (×0.5) | | INI | 2.00 ms | configparser 22 ms | 11× |
>
> — [github.com/edamlabs/e-serde/blob/464a19d269fb025aad70856f1cecaa8881…](https://github.com/edamlabs/e-serde/blob/464a19d269fb025aad70856f1cecaa8881498de6/README.md)

> Median decode of a 100 KB config on CPython 3.14 (release build).
>
> — [github.com/edamlabs/e-serde/blob/464a19d269fb025aad70856f1cecaa8881…](https://github.com/edamlabs/e-serde/blob/464a19d269fb025aad70856f1cecaa8881498de6/README.md)

>     return yaml.load(data, Loader=getattr(yaml, "CSafeLoader", yaml.SafeLoader))  # noqa: S506
>
> — [github.com/edamlabs/e-serde/blob/464a19d269fb025aad70856f1cecaa8881…](https://github.com/edamlabs/e-serde/blob/464a19d269fb025aad70856f1cecaa8881498de6/tests/benchmark/rivals.py)

</details>

# xmltodict-rs (XML to dict, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟢 active

> An API-compatible Rust port of xmltodict; claims ~5-8x faster parse and ~7-10x faster unparse, with no published timings.

| | |
|---|---|
| **Beats** | xmltodict, the pure-Python XML-to-dict converter it mirrors (0.13.x and 0.14.x behaviour) |
| **Claimed result** | 5-10x faster than pure Python implementation. Parse: ~8x faster (0.3KB), ~6x faster (15KB), ~5x faster (150KB); unparse: ~10x, ~8x, ~7x faster |
| **Workload** | xmltodict.parse and unparse against xmltodict_rs on generated XML of about 0.3 KB, 15 KB and 150 KB. |
| **Metric** | latency |
| **Toolchain** | Rust 1.91.0 (rust-toolchain.toml) |
| **Last commit** | 2026-10-23 |
| **Platforms** | CPython 3.10+ wheels |
| **Install** | pip install xmltodict-rs |
| **Links** | [repository](https://github.com/tochka-public/xmltodict_rs) · [documentation](https://pypi.org/project/xmltodict-rs/) · [benchmark](https://github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212266b49b0f20eb911/README.md) |

## Verdict

The README says 5-10x faster than xmltodict, and its table gives approximate factors only (parse ~8x, ~6x and ~5x for 0.3 KB, 15 KB and 150 KB documents; unparse ~10x, ~8x, ~7x). No timings, machine, or versions are published, so the numbers cannot be checked beyond the fact that a benchmark script exists; the gain also shrinks as documents grow.

**Why tier D:** Directional, first-party factors (each prefixed with ~) with no raw timings, hardware or versions; only the benchmark script is public.

## Use it when

- You convert many small or medium XML documents to dicts with xmltodict and want the same output faster

## Skip it when

- Documents are large: the claimed gain falls to ~5x at 150 KB, and a streaming parser (lxml iterparse) may suit better
- You rely on xmltodict's streaming item_callback mode or on behaviour beyond the 0.13/0.14 compatibility lines

## How it is fast

Parsing runs in Rust and builds the nested dicts directly, so the per-element SAX callbacks that xmltodict handles in Python (start, characters, end, attribute dict building) are skipped; unparse writes the XML string in Rust instead of through xml.sax.saxutils.

## What it costs

- Version-pinned compatibility: each xmltodict_rs minor line matches one xmltodict minor line
- A compiled dependency

## Problems with the evidence

- Only rounded factors are published: no times, machine, Python or library versions
- First-party

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> -  **High Performance** - 5-10x faster than pure Python implementation
>
> — [github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212…](https://github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212266b49b0f20eb911/README.md)

> | Operation | Small (0.3KB) | Medium (15KB) | Large (150KB) |
>
> — [github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212…](https://github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212266b49b0f20eb911/README.md)

> | Parse     | ~8x faster    | ~6x faster    | ~5x faster    |
>
> — [github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212…](https://github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212266b49b0f20eb911/README.md)

> | Unparse   | ~10x faster   | ~8x faster    | ~7x faster    |
>
> — [github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212…](https://github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212266b49b0f20eb911/README.md)

> uv run python benches/accurate_benchmark.py
>
> — [github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212…](https://github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212266b49b0f20eb911/README.md)

> channel = "1.91.0"
>
> — [github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212…](https://github.com/tochka-public/xmltodict_rs/blob/3448cdda4b9d1b45c53c8212266b49b0f20eb911/rust-toolchain.toml)

</details>

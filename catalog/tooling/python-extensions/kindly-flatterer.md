# flatterer (nested JSON to CSV/XLSX/SQLite/Parquet tables)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3 Python bindings and a CLI)` · `MIT` · 🟢 active

> Opinionated JSON-to-tables converter with a Rust streaming core and Python bindings, claimed 10x faster than hand-written Python flattening with no numbers published.

| | |
|---|---|
| **Beats** | Hand-written Python code that flattens nested JSON into relational tables (e.g. with the json module or pandas.json_normalize) |
| **Claimed result** | 'can be 10x faster than hand written python flattening' (no measurements); changelog: multithreaded runs on nested lists 3-4x faster after switching to the jiter parser (internal) |
| **Workload** | Flattening deeply nested JSON (lists of objects within objects) into linked relational tables written as CSV, XLSX, SQLite or Parquet |
| **Metric** | unspecified (conversion time) |
| **Last commit** | 2026-06-28 |
| **Platforms** | Python wheels for Linux x64, macOS (x64 and universal) and Windows (x64, x86) |
| **Install** | pip install flatterer |
| **Links** | [repository](https://github.com/kindly/flatterer) · [documentation](https://docs.flatterer.dev/) · [benchmark](https://github.com/kindly/flatterer/blob/3e0a944accd5c13db8b52397e0857e729bb91a09/README.md) |

## Verdict

The only speed evidence is the README's 'can be 10x faster than hand written python flattening', with no benchmark, data set, hardware or baseline code. A streaming Rust parser beating a Python loop is plausible, but how much depends entirely on what the hand-written code does; the changelog's own '3-4x' for a parser switch is internal, not against Python.

**Why tier D:** A single first-party multiplier with no published measurements or harness.

## Use it when

- Exploring or converting large, deeply nested JSON (open-data exports, API dumps) into spreadsheets or SQL tables
- Memory is tight and the JSON is too big to json.load

## Skip it when

- You need a specific custom table layout that its opinionated flattening does not produce
- Small files, where conversion time does not matter

## How it is fast

Parses JSON with a streaming parser in Rust (now jiter), so long nested lists are processed without loading the document into Python objects, and writes the output tables directly from Rust, optionally multithreaded.

## What it costs

- Table layout and key generation are chosen by the tool, configurable only through its options

## Problems with the evidence

- No benchmark, data set or comparison code behind the 10x
- The baseline is unnamed 'hand written python'

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> It is fast, written in rust but with python bindings for ease of use.  It can be 10x faster than hand written python flattening.
>
> — [github.com/kindly/flatterer/blob/3e0a944accd5c13db8b52397e0857e729b…](https://github.com/kindly/flatterer/blob/3e0a944accd5c13db8b52397e0857e729bb91a09/README.md)

> Memory efficient.  Uses a custom streaming JSON parser to mean that long list of objects nested with the JSON will be streamed, so not much data needs to be loaded into memory at once.
>
> — [github.com/kindly/flatterer/blob/3e0a944accd5c13db8b52397e0857e729b…](https://github.com/kindly/flatterer/blob/3e0a944accd5c13db8b52397e0857e729bb91a09/README.md)

> For nested lists of dictionaries, multithreaded runs can be 3-4x faster because the jiter parser is much faster.
>
> — [github.com/kindly/flatterer/blob/3e0a944accd5c13db8b52397e0857e729b…](https://github.com/kindly/flatterer/blob/3e0a944accd5c13db8b52397e0857e729bb91a09/docs/changelog.md)

</details>

# hyperjson (Python JSON module on serde_json)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (PyO3 extension for Python)` · `Apache-2.0` · 🔴 abandoned

> serde_json-based drop-in for Python's json whose 'as fast as ujson' claim is contradicted by its own charts and its 'We are not fast yet' note.

| | |
|---|---|
| **Beats** | Python's json module and ujson (README claim); the charts compare simplejson, ujson, yajl and rapidjson |
| **Claimed result** | No numbers in text: the README claims 'Significantly faster than json and as fast as ujson' and then says 'We are not fast yet'; the bar charts show ujson ahead in most cases |
| **Workload** | ujson's benchmark suite: encode and decode composite objects, arrays of 256 doubles, unicode strings, ASCII strings and trues, 100 dicts and a complex object |
| **Metric** | Operations per second (timeit, best of 10 repeats) |
| **Hardware** | MacBook Pro 15-inch Mid 2015, 2.2 GHz Intel Core i7, 16 GB RAM |
| **OS** | macOS (Darwin 17.6) |
| **Toolchain** | Nightly Rust (rust-toolchain), PyO3 0.8 |
| **Last commit** | 2021-09-20 |
| **Platforms** | CPython on Linux, macOS and Windows (built with nightly Rust) |
| **Install** | pip install hyperjson |
| **Links** | [repository](https://github.com/mre/hyperjson) · [documentation](https://pypi.org/project/hyperjson/) · [benchmark](https://github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8df0/README.md) |

## Verdict

The README's feature list says hyperjson is 'significantly faster than json and as fast as ujson', but its own Benchmark section opens with 'We are not fast yet', and the two charts (ops/second from ujson's benchmark script on a 2015 MacBook Pro) show ujson ahead in most serialize and deserialize cases, sometimes by about 2x or more. The charts do not include the standard json module the claim names. hyperjson leads only on a few cases, such as the 256-doubles and 256-unicode arrays. The README now says the project is not actively maintained and that orjson is likely the better alternative.

**Why tier D:** Numbers appear only as bar charts (PNG images); first-party, with the machine stated but no Python or package versions.

## Use it when

- Rarely: orjson is the maintained Rust-backed alternative the README itself recommends

## Skip it when

- You want the fastest Python JSON: the README points to orjson
- You need a maintained package

## How it is fast

It converts between Python objects and JSON text with serde_json inside a PyO3 extension instead of pure Python, which removes interpreter overhead but still pays per-object conversion costs through the PyO3 0.8 API.

## What it costs

- Alpha software by its own description; ujson and simplejson extensions are not supported

## Problems with the evidence

- Numbers only in images; no text figures
- The standard json module named in the claim is not in the charts
- 2015 laptop, no Python or package versions

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> - **Performance**: Significantly faster than `json` and as fast as `ujson` (both written in C).
>
> — [github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8…](https://github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8df0/README.md)

> We are _not_ fast yet. That said, we haven't done any big optimizations.
>
> — [github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8…](https://github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8df0/README.md)

> MacBook Pro 15 inch, Mid 2015 (2,2 GHz Intel Core i7, 16 GB RAM) Darwin 17.6.18
>
> — [github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8…](https://github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8df0/README.md)

> !Serialization benchmarks !Deserialization benchmarks
>
> — [github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8…](https://github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8df0/README.md)

> This project is not actively maintained. [orjson](https://github.com/ijl/orjson) is likely the better alternative.
>
> — [github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8…](https://github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8df0/README.md)

> # Taken from https://raw.githubusercontent.com/esnme/ultrajson/master/tests/benchmark.py
>
> — [github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8…](https://github.com/mre/hyperjson/blob/4821e55765f4428b687fd0459de54ba672ff8df0/benchmarks/benchmark_ujson.py)

</details>

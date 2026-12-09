# bob-json-parser (hand-written JSON parser with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (hand-written tokenizer and recursive-descent parser) with PyO3 bindings` · `MIT OR Apache-2.0` · 🟢 active

> A from-scratch Rust JSON parser with Python bindings that its own benchmark shows 1.5-2.4x slower than Python's built-in json on most inputs.

| | |
|---|---|
| **Beats** | CPython's json module (C accelerated), as json.loads |
| **Claimed result** | vs json (C): Small 2.42ms vs 1.38ms (1.76x slower), Medium 21.86ms vs 8.96ms (2.44x slower), Twitter 354.47ms vs 235.75ms (1.50x slower), Citm 557.71ms vs 257.12ms (2.17x slower), Canada 765.65ms vs 940.28ms (1.23x faster); vs pure-Python simplejson 3.28-6.38x faster |
| **Workload** | Parsing six JSON inputs (260 B to 2.3 MB, including twitter.json, citm_catalog.json and canada.json) into Python objects, batches of 50 to 1,000 iterations |
| **Metric** | Total time per iteration batch |
| **Hardware** | Apple Silicon Mac (macOS arm64) |
| **OS** | macOS |
| **Toolchain** | Release build; Python 3.12 |
| **Last commit** | 2026-11-09 |
| **Platforms** | Rust crate; Python extension built with maturin |
| **Install** | cargo add bob-json-parser |
| **Links** | [repository](https://github.com/bbelderbos/json_parser) · [documentation](https://docs.rs/bob-json-parser) · [benchmark](https://github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3edeea2d6b6f6/README.md) |

## Verdict

The project's own benchmark shows the Python-facing parse_json 1.5-2.4x slower than the standard library's json.loads on five of six inputs, and faster (1.23x) only on the float-heavy canada.json. Its wins are against pure-Python simplejson with the C speedups disabled, which is not what anyone imports by default. The author reports this candidly; it is a learning project, not a json replacement.

**Why tier C:** First-party; the benchmark is built into the CLI and the platform and Python version are stated, but the exact machine and rustc version are not.

## Skip it when

- Any production JSON parsing in Python: json, orjson or msgspec are faster

## How it is fast

A hand-written tokenizer and recursive-descent parser in Rust; building the Python dicts, lists and leaves afterwards adds 1.2-1.6x on top, which is where the gap to the C json module opens.

## What it costs

- Two passes (Rust tree, then Python objects) where json.loads builds Python objects directly

## Problems with the evidence

- A cohort capstone project, not a performance library
- The only baseline it beats is simplejson with its C speedups disabled

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | Small (260 B) | 1.48ms | 0.98ms — 1.50x slower | 2.42ms (+1.64x) | 1.38ms — 1.76x slower | 12.79ms — **5.29x faster** |
>
> — [github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3…](https://github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3edeea2d6b6f6/README.md)

> | Medium (13 KB) | 14.64ms | 9.18ms — 1.60x slower | 21.86ms (+1.49x) | 8.96ms — 2.44x slower | 127.67ms — **5.84x faster** |
>
> — [github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3…](https://github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3edeea2d6b6f6/README.md)

> | Nested x100 (2.4 KB) | 9.88ms | 6.78ms — 1.46x slower | 14.55ms (+1.47x) | 6.27ms — 2.32x slower | 92.79ms — **6.38x faster** |
>
> — [github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3…](https://github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3edeea2d6b6f6/README.md)

> | Twitter (strings, 568 KB) | 252.93ms | 118.92ms — 2.13x slower | 354.47ms (+1.40x) | 235.75ms — 1.50x slower | 1574.29ms — **4.44x faster** |
>
> — [github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3…](https://github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3edeea2d6b6f6/README.md)

> | Citm (mixed, 1.7 MB) | 414.69ms | 176.82ms — 2.35x slower | 557.71ms (+1.34x) | 257.12ms — 2.17x slower | 1829.15ms — **3.28x faster** |
>
> — [github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3…](https://github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3edeea2d6b6f6/README.md)

> | Canada (floats, 2.3 MB) | 636.78ms | 230.67ms — 2.76x slower | 765.65ms (+1.20x) | 940.28ms — **1.23x faster** | 4326.15ms — **5.65x faster** |
>
> — [github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3…](https://github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3edeea2d6b6f6/README.md)

> *macOS arm64, Python 3.12, release build.
>
> — [github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3…](https://github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3edeea2d6b6f6/README.md)

> it reads as only 1.1–1.6x slower, while the end-to-end truth is 1.5–2.4x slower on every shape but the float-heavy `canada.json`.
>
> — [github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3…](https://github.com/bbelderbos/json_parser/blob/eedc4b0cfd026ef9e8d916b326f3edeea2d6b6f6/README.md)

</details>

# feedparser-rs (RSS/Atom parser with Python bindings, against Python feedparser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 and NAPI-RS bindings)` · `MIT OR Apache-2.0` · 🟢 active

> Rust RSS/Atom/JSON Feed parser with a feedparser-compatible Python API; its 90x figure is native Rust vs Python and omits binding overhead.

| | |
|---|---|
| **Beats** | Python feedparser (feedparser>=6.0.11), the library feedparser-rs's Python package replaces |
| **Claimed result** | Apple M1 Pro: parse 20 KB RSS 0.09 ms vs Python feedparser 8.5 ms (94x); 200 KB 0.94 ms vs 85 ms (90x); Python README: 2 KB 0.01 ms vs 0.9 ms (90x) |
| **Workload** | Parsing generated 2 KB, 20 KB and 200 KB RSS feeds |
| **Metric** | time per parse (Criterion in Rust; perf_counter loop of 100 parses in Python) |
| **Hardware** | Apple M1 Pro |
| **OS** | macOS |
| **Last commit** | 2026-12-02 |
| **Platforms** | Rust crate, Python wheels and npm package |
| **Install** | pip install feedparser-rs, or cargo add feedparser-rs |
| **Links** | [repository](https://github.com/bug-ops/feedparser-rs) · [documentation](https://docs.rs/feedparser-rs) · [benchmark](https://github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb651db250c02f/README.md) |

## Verdict

The 90-94x figures set Rust-native Criterion times (cargo bench on the core crate) against feedparser.parse() timed in Python, and the Python package's README repeats the same native numbers as if they were its own; the cost of building Python dicts through the binding, which a Python user pays, is never measured. The feeds are generated fixtures, not the 'real-world RSS feeds' the README describes. A large speedup over pure-Python feedparser is likely, but the published ratio overstates what the drop-in delivers.

**Why tier C:** First-party; the Criterion benches, fixture generator and Python script are in the repository and the machine (Apple M1 Pro) is named, but no Python or feedparser version is pinned and the two sides are measured in different languages.

## Use it when

- Parsing many feeds per second in Python or Node.js services
- Rust code that needs feedparser-style tolerant parsing with a bozo flag

## Skip it when

- You depend on feedparser behaviours the port has not reproduced; test against your feeds

## How it is fast

A streaming XML parser and typed Rust structures replace feedparser's SAX-and-dict Python pipeline; sanitisation and date parsing run in native code.

## What it costs

- A compiled extension in place of a pure-Python dependency

## Problems with the evidence

- Python binding cost not measured
- Synthetic fixtures despite 'real-world' wording
- No versions pinned for Python or feedparser

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> A drop-in replacement for Python [feedparser](https://github.com/kurtmckee/feedparser) that is 90-100x faster.
>
> — [github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb6…](https://github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb651db250c02f/README.md)

> Measured on Apple M1 Pro, parsing real-world RSS feeds:
>
> — [github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb6…](https://github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb651db250c02f/README.md)

> | Parse 20 KB RSS | 0.09 ms | 8.5 ms | **94x** | | Parse 200 KB RSS | 0.94 ms | 85 ms | **90x** |
>
> — [github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb6…](https://github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb651db250c02f/README.md)

> | Parse 2 KB RSS | 0.01 ms | 0.9 ms | **90x** |
>
> — [github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb6…](https://github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb651db250c02f/crates/feedparser-rs-py/README.md)

> echo "Running feedparser-rs benchmarks (Rust)..." cargo bench -p feedparser-rs
>
> — [github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb6…](https://github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb651db250c02f/Makefile.toml)

> python bench_feedparser.py
>
> — [github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb6…](https://github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb651db250c02f/Makefile.toml)

> """Generate benchmark fixture feeds"""
>
> — [github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb6…](https://github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb651db250c02f/benchmarks/generate_fixtures.py)

> feedparser>=6.0.11
>
> — [github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb6…](https://github.com/bug-ops/feedparser-rs/blob/12ca784639783511e44a8ef9f5cb651db250c02f/benchmarks/python/requirements.txt)

</details>

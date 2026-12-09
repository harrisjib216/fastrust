# sourcemap (Sentry's Rust source map crate, via the libsourcemap Python wrapper)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Sentry's Rust source map parser: one map went from over 20 s to under 0.5 s and worst-case processing fell 10x versus its pure-Python code.

| | |
|---|---|
| **Beats** | Sentry's previous pure-Python source map processing, which built one Python object per mapping token |
| **Claimed result** | One problematic map: parsing time "from >20 seconds to <0.5 sec" (over 40x, derived from page data). In production: "our worst source map times diminished to a tenth of their original time"; "the average processing time reduced to ~400ms"; end-to-end processing for all events "~300ms". The Python version grew to "~ 800mb" in memory on a 30mb source map |
| **Workload** | Parsing and querying JavaScript source maps (some with millions of tokens) to symbolicate JavaScript error stack traces in Sentry's event pipeline |
| **Metric** | time (processing time per source map) |
| **OS** | Linux (production) |
| **Toolchain** | Rust crate exposed to Python through a C ABI and cffi; versions not stated |
| **Measured** | 2016-10 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any Rust target |
| **Install** | cargo add sourcemap (the Python wrapper, libsourcemap, last released 0.8.2 on PyPI in 2017) |
| **Links** | [repository](https://github.com/getsentry/rust-sourcemap) · [documentation](https://docs.rs/sourcemap) · [benchmark](https://blog.sentry.io/fixing-python-performance-with-rust/) |

## Verdict

Sentry found its Rust parser cut one problematic source map from over 20 seconds to under 0.5 seconds, and after deploying it through a thin Python wrapper the worst processing times fell to a tenth and the average to about 400 ms. The mechanism (no per-token Python objects or GC churn) is clear, but these are 2016 production numbers against an unoptimized pure-Python baseline, with no published benchmark.

**Why tier C:** First-party 2016 blog post with one spot measurement and production averages; no hardware, input files or benchmark code published.

## Use it when

- You process JavaScript source maps in Rust (it is what Sentry's tooling builds on)
- A Python service spends its time objectifying large source maps and can call a native library instead

## Skip it when

- You need a maintained Python package: libsourcemap, the 2016 wrapper, has had no PyPI release since 2017, so you would write bindings yourself

## How it is fast

Mappings are decoded into compact Rust structs (serde for the JSON) instead of one reference-counted Python object per token, so a map with millions of tokens is a few flat allocations and no garbage-collector work; Python called into it through a thin cffi shim.

## What it costs

- The whole source map must be loaded into memory, as the README notes
- A native extension and FFI layer to build and ship for each platform

## Problems with the evidence

- 2016 numbers against Sentry's own pure-Python implementation; modern Python source map libraries and CPython are faster
- "Worst times diminished to a tenth" and the 400 ms average have no before/after distribution published

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> parsing with this library alone could cut down the processing time from >20 seconds to <0.5 sec
>
> — [blog.sentry.io/fixing-python-performance-with-rust/](https://blog.sentry.io/fixing-python-performance-with-rust/)

> our worst source map times diminished to a tenth of their original time
>
> — [blog.sentry.io/fixing-python-performance-with-rust/](https://blog.sentry.io/fixing-python-performance-with-rust/)

> The average processing time reduced to ~400ms
>
> — [blog.sentry.io/fixing-python-performance-with-rust/](https://blog.sentry.io/fixing-python-performance-with-rust/)

> reducing the end-to-end processing time for all events to ~300ms
>
> — [blog.sentry.io/fixing-python-performance-with-rust/](https://blog.sentry.io/fixing-python-performance-with-rust/)

> Handling a 30MB source map makes a single Python process expand to ~ 800MB in memory
>
> — [blog.sentry.io/fixing-python-performance-with-rust/](https://blog.sentry.io/fixing-python-performance-with-rust/)

> Each source map token yields a single Python object, and we had some source maps that expanded to a few million tokens
>
> — [blog.sentry.io/fixing-python-performance-with-rust/](https://blog.sentry.io/fixing-python-performance-with-rust/)

> That Python library is named libsourcemap and is a thin wrapper around our own rust-sourcemap
>
> — [blog.sentry.io/fixing-python-performance-with-rust/](https://blog.sentry.io/fixing-python-performance-with-rust/)

> Armin Ronacher - October 19, 2016
>
> — [blog.sentry.io/fixing-python-performance-with-rust/](https://blog.sentry.io/fixing-python-performance-with-rust/)

> Due to the nature of sourcemaps the entirety of the file must be loaded into memory which can be quite memory intensive.
>
> — [github.com/getsentry/rust-sourcemap/blob/7989b5c46afaf460141b890979…](https://github.com/getsentry/rust-sourcemap/blob/7989b5c46afaf460141b8909795620ad168beb4c/README.md)

> license = "BSD-3-Clause"
>
> — [github.com/getsentry/rust-sourcemap/blob/7989b5c46afaf460141b890979…](https://github.com/getsentry/rust-sourcemap/blob/7989b5c46afaf460141b8909795620ad168beb4c/Cargo.toml)

</details>

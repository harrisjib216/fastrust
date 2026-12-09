# django-rust-templates (Django template engine in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3) with a Django backend in Python` · `BSD-3-Clause` · 🟢 active

> Rust reimplementation of Django's template language, byte-identical to stock Django; 15x faster rendering in the author's benchmark, about 3.5x on a full page.

| | |
|---|---|
| **Beats** | Django's built-in template engine (DjangoTemplates backend), Django 6.1.2; Jinja2 3.1.6 in a second comparison |
| **Claimed result** | Linux x86_64, AMD EPYC 7601, Python 3.13.15, Django 6.1.2: render geomean 15.06×, compile geomean 11.81×; simple_var 12.4 µs vs 2.6 µs (4.74×), loop 4595.4 µs vs 133.8 µs (34.35×), realistic_page 19678.7 µs vs 1513.4 µs (13.00×); full page through the backend about 3.5× faster. Against Jinja2 3.1.6: geomean 4.93×, if_branch 1.00×. |
| **Workload** | 37 template scenarios (variables, filters, loops, includes, extends, i18n, dates, urlize and others) rendered and compiled through both engines, each in its own subprocess pinned to one core, minimum of 7 timeit repeats; plus a full page rendered through the backend with a request. |
| **Metric** | render and compile time per operation |
| **Hardware** | AMD EPYC 7601 |
| **OS** | Linux x86_64 |
| **Toolchain** | Release build (thin LTO, codegen-units 1); repository pins rustc 1.94.0 |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-27 |
| **Platforms** | CPython with Django 5.2 or 6.1 |
| **Install** | pip install django-rust-templates, then set BACKEND to django_rust_templates.RustTemplates |
| **Links** | [repository](https://github.com/MasonLyons/rust-django-template-engine) · [benchmark](https://github.com/MasonLyons/rust-django-template-engine/blob/a91c830db0805bc8836afb5e2538d77f5b7ae888/README.md) |

## Verdict

Across 37 scenarios whose output is checked byte-for-byte against stock Django, rendering was 4.74x to 58x faster (geomean 15.06x) and compiling 11.81x faster (geomean), and it beat Jinja2 by a 4.93x geomean. The README's own end-to-end page with context processors, forms and i18n is about 3.5x faster, because Python code the template calls runs at the same speed on both.

**Why tier A:** Benchmark scripts are in the repository and refuse to time mismatched output; CPU, Python and Django versions, a release build and a pinned rustc 1.94.0 toolchain are given. First-party.

## Use it when

- Template rendering is a visible share of request time in a Django app
- Pages with large loops or heavy filters (date, floatformat, urlize)

## Skip it when

- Most request time is database queries or middleware: those are unchanged
- Templates lean on custom Python tags, which run at Python speed (inclusion_tag was the weakest row)

## How it is fast

The lexer, parser, node tree, renderer and built-in tags and filters are native Rust, so loops, lookups and filters like date, floatformat and urlize avoid interpreted Python; HTML escaping and the tag scanner use portable SIMD (fearless_simd, memchr).

## What it costs

- A compiled extension to build or install per platform

## Problems with the evidence

- The 15x is a geomean of micro-scenarios; the README's realistic end-to-end page is about 3.5x
- Early project (status: early, 0.x) without wide production use
- First-party benchmark

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> | **geomean** | | | **15.06×** | | | **11.81×** |
>
> — [github.com/MasonLyons/rust-django-template-engine/blob/a91c830db080…](https://github.com/MasonLyons/rust-django-template-engine/blob/a91c830db0805bc8836afb5e2538d77f5b7ae888/README.md)

> *Linux x86_64 (AMD EPYC 7601), Python 3.13.15, Django 6.1.2, release build.*
>
> — [github.com/MasonLyons/rust-django-template-engine/blob/a91c830db080…](https://github.com/MasonLyons/rust-django-template-engine/blob/a91c830db0805bc8836afb5e2538d77f5b7ae888/README.md)

> | simple_var | 12.4 µs | 2.6 µs | **4.74×** | 23.0 µs | 1.9 µs | **12.16×** |
>
> — [github.com/MasonLyons/rust-django-template-engine/blob/a91c830db080…](https://github.com/MasonLyons/rust-django-template-engine/blob/a91c830db0805bc8836afb5e2538d77f5b7ae888/README.md)

> | loop | 4595.4 µs | 133.8 µs | **34.35×** | 96.6 µs | 5.4 µs | **17.96×** |
>
> — [github.com/MasonLyons/rust-django-template-engine/blob/a91c830db080…](https://github.com/MasonLyons/rust-django-template-engine/blob/a91c830db0805bc8836afb5e2538d77f5b7ae888/README.md)

> | realistic_page | 19678.7 µs | 1513.4 µs | **13.00×** | 1.2 µs | 0.3 µs | **3.56×** |
>
> — [github.com/MasonLyons/rust-django-template-engine/blob/a91c830db080…](https://github.com/MasonLyons/rust-django-template-engine/blob/a91c830db0805bc8836afb5e2538d77f5b7ae888/README.md)

> engines, so this page is about 3.5× faster rather than 15×.
>
> — [github.com/MasonLyons/rust-django-template-engine/blob/a91c830db080…](https://github.com/MasonLyons/rust-django-template-engine/blob/a91c830db0805bc8836afb5e2538d77f5b7ae888/README.md)

> | **geomean** | | | | **4.93×** |
>
> — [github.com/MasonLyons/rust-django-template-engine/blob/a91c830db080…](https://github.com/MasonLyons/rust-django-template-engine/blob/a91c830db0805bc8836afb5e2538d77f5b7ae888/README.md)

> | if_branch | 1653.0 µs | 52.3 µs | 52.3 µs | **1.00×** |
>
> — [github.com/MasonLyons/rust-django-template-engine/blob/a91c830db080…](https://github.com/MasonLyons/rust-django-template-engine/blob/a91c830db0805bc8836afb5e2538d77f5b7ae888/README.md)

> *Same machine as above; Jinja2 3.1.6.
>
> — [github.com/MasonLyons/rust-django-template-engine/blob/a91c830db080…](https://github.com/MasonLyons/rust-django-template-engine/blob/a91c830db0805bc8836afb5e2538d77f5b7ae888/README.md)

> pinned to one CPU core, and reports the minimum of 7 `timeit` repeats.
>
> — [github.com/MasonLyons/rust-django-template-engine/blob/a91c830db080…](https://github.com/MasonLyons/rust-django-template-engine/blob/a91c830db0805bc8836afb5e2538d77f5b7ae888/README.md)

> channel = "1.94.0"
>
> — [github.com/MasonLyons/rust-django-template-engine/blob/a91c830db080…](https://github.com/MasonLyons/rust-django-template-engine/blob/a91c830db0805bc8836afb5e2538d77f5b7ae888/rust-toolchain.toml)

</details>

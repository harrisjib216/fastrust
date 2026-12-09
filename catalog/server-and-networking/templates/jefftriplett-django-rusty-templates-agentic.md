# Django Rusty Templates (Agentic) (Rust implementation of the Django template language)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `BSD-3-Clause` · 🟢 active

> A Rust implementation of Django's template language, swapped in as a TEMPLATES backend, that renders typical pages about 7x and filter-heavy tables about 13x faster than Django.

| | |
|---|---|
| **Beats** | Django's template engine (Django 5.2.17) |
| **Claimed result** | Realistic page 2,903 µs vs 402 µs (7.2×); 200-row table with built-in filters 5,564 µs vs 429 µs (13.0×); compile table template 108 µs vs 5.3 µs (20×); compile mixed template with custom Node tag 46 µs vs 69 µs (0.66×) |
| **Workload** | Synthetic template renders (best of 7) through both Django backends with identical output: a realistic page, a 200-row filtered table, inheritance, model-style objects, humanize and urlize filters, tiny templates, plus template compilation |
| **Metric** | time per render, best of 7 runs |
| **Hardware** | Apple Silicon Mac (model not stated) |
| **OS** | macOS |
| **Toolchain** | Python 3.15, Django 5.2.17, release build (lto = "thin", codegen-units = 1) |
| **Last commit** | 2026-12-04 |
| **Platforms** | CPython 3.11+; Django 5.2, 6.0, 6.1 and main |
| **Install** | pip install django-rusty-templates-agentic |
| **Links** | [repository](https://github.com/jefftriplett/django-rusty-templates-agentic) · [documentation](https://pypi.org/project/django-rusty-templates-agentic/) · [benchmark](https://github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf27cf4ba696018e5a05e7762bda618e5e0/docs/benchmarks/what-to-expect.md) |

## Verdict

The bundled benchmarks render a realistic page (extends, 25 included cards, i18n, context processors) in 402 µs against 2,903 µs for Django (7.2x) and a 200-row filtered table 13.0x faster, with identical output. The project's own page lists where it is not faster: compiling a template with a custom Node tag is slower (0.66x) and custom Python tags gain little.

**Why tier C:** First-party; Python, Django and release build are stated and the scripts are committed, but the machine is only 'an Apple Silicon Mac' and there is no date. This is an AI-agent-developed fork of django-rusty-templates.

## Use it when

- Django pages dominated by loops, built-in filters, includes and inheritance
- Development or deploy-heavy setups without the cached loader, where faster compilation helps

## Skip it when

- Templates that lean on custom Python tags and filters
- Requests where rendering is a small share of the time: the project's own table shows a 10x faster template giving 1.10x on a request that spends 10% rendering

## How it is fast

Native templates, including extends/block inheritance, compile to Rust; built-in filters, loops and variable lookups run in Rust and a plain dict context is read lazily, so keys a template never reads cost almost nothing. Custom tags and filters still run in Python.

## What it costs

- A compiled template backend whose compatibility depends on its port of each tag and filter

## Problems with the evidence

- Synthetic template timings on one unnamed Apple Silicon Mac, not HTTP request timings
- A fork of django-rusty-templates developed with AI agents; behaviour may differ from the upstream project

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> They were measured on an Apple Silicon Mac with Python 3.15, Django 5.2.17 and a release build. Times are per render, best of 7 runs, and both engines produce the same output in every case.
>
> — [github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf…](https://github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf27cf4ba696018e5a05e7762bda618e5e0/docs/benchmarks/what-to-expect.md)

> | Realistic page: `extends`, 25 included cards, `User` objects, i18n tags, a request and 7 context processors | 2,903 µs | 402 µs | 7.2× | | Table, 200 rows: `title`, `lower`, `date`, `floatformat`, `default`, `truncatechars`, `cycle`, `if` | 5,564 µs | 429 µs | 13.0× |
>
> — [github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf…](https://github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf27cf4ba696018e5a05e7762bda618e5e0/docs/benchmarks/what-to-expect.md)

> | Table template | 108 µs | 5.3 µs | 20× |
>
> — [github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf…](https://github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf27cf4ba696018e5a05e7762bda618e5e0/docs/benchmarks/what-to-expect.md)

> | Compile a mixed template (custom `Node` tag) | 46 µs | 69 µs | 0.66× |
>
> — [github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf…](https://github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf27cf4ba696018e5a05e7762bda618e5e0/docs/benchmarks/what-to-expect.md)

> | 10% | 1.07× | 1.09× | 1.10× |
>
> — [github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf…](https://github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf27cf4ba696018e5a05e7762bda618e5e0/docs/benchmarks/what-to-expect.md)

> In the bundled benchmarks, a realistic page (`extends`, 25 included cards, i18n tags, a request and context processors) renders 7.2× faster than Django, a 200-row table with built-in filters 13×, and templates compile 8–20× faster.
>
> — [github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf…](https://github.com/jefftriplett/django-rusty-templates-agentic/blob/c6fe9bf27cf4ba696018e5a05e7762bda618e5e0/README.md)

</details>

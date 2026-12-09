# djust (LiveView-style Django framework with a Rust template engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Django framework whose Rust template backend renders variable- and filter-heavy Django templates 7-11x faster, usable for ordinary views too.

| | |
|---|---|
| **Beats** | Django's template engine (Django 5.2.16) |
| **Claimed result** | 10,000 rows: filtered list 241 ms vs 21.5 ms (11.2x); simple list 63.7 ms vs 8.96 ms (7.1x); static markup 2.85 ms vs 2.81 ms (1.0x) |
| **Workload** | Full render of the same template on both engines, parsed once on each side, at 10,000 rows: static markup, a list with 2 variables per row, and a filter-heavy list |
| **Metric** | render time |
| **Hardware** | Apple silicon laptop (model not stated) |
| **OS** | macOS |
| **Toolchain** | Django 5.2.16, Python 3.12, DEBUG=False, release build (lto = true, codegen-units = 1) |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPython 3.11+, Django 4.2+ |
| **Install** | pip install djust |
| **Links** | [repository](https://github.com/djust-org/djust) · [documentation](https://pypi.org/project/djust/) · [benchmark](https://github.com/djust-org/djust/blob/6317c79535cd0dc8bda4007c4564263bf452912e/README.md#performance) |

## Verdict

The README's benchmark renders a 10,000-row filtered list in 21.5 ms against 241 ms for Django (11.2x) and a simple list 7.1x faster, and states plainly that static markup is not faster (1.0x). The engine passes 98.57% of Django's own template_tests suite.

**Why tier C:** First-party; Django and Python versions, DEBUG setting and release build are stated and benchmarks/benchmark.py is committed, but the machine is only 'an Apple silicon laptop' and there is no date or run count.

## Use it when

- Django pages that render long loops with many variables and filters
- You want LiveView-style updates that send diffs instead of whole pages

## Skip it when

- Mostly static templates, which the README measures at 1.0x
- Admin and contrib templates, which still need Django's own backend

## How it is fast

Templates are compiled to a Rust render tree; variable lookup, filters and loops run in Rust and only cross into Python for context values, so the cost per variable and filter drops while static text, already a plain copy, does not change.

## What it costs

- Adds a compiled dependency and a second template backend to configure

## Problems with the evidence

- One unnamed Apple Silicon laptop, no date, no repetition count
- 98.57% of Django's template_tests pass, so some templates may render differently or fall back

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> `benchmarks/benchmark.py` on an Apple silicon laptop, Django 5.2.16, Python 3.12, `DEBUG=False`, release build:
>
> — [github.com/djust-org/djust/blob/6317c79535cd0dc8bda4007c4564263bf45…](https://github.com/djust-org/djust/blob/6317c79535cd0dc8bda4007c4564263bf452912e/README.md)

> | Static markup | 10,000 | 2.85 ms | 2.81 ms | **1.0x** | | Simple list (2 vars/row) | 10,000 | 63.7 ms | 8.96 ms | **7.1x** | | Filtered list (typical page) | 10,000 | 241 ms | 21.5 ms | **11.2x** |
>
> — [github.com/djust-org/djust/blob/6317c79535cd0dc8bda4007c4564263bf45…](https://github.com/djust-org/djust/blob/6317c79535cd0dc8bda4007c4564263bf452912e/README.md)

> Rendering is **7–11x faster** on variable- and filter-heavy templates; static markup is not faster, because there is nothing to accelerate.
>
> — [github.com/djust-org/djust/blob/6317c79535cd0dc8bda4007c4564263bf45…](https://github.com/djust-org/djust/blob/6317c79535cd0dc8bda4007c4564263bf452912e/README.md)

> **98.57%** of Django's own `template_tests` suite passes unmodified against this backend
>
> — [github.com/djust-org/djust/blob/6317c79535cd0dc8bda4007c4564263bf45…](https://github.com/djust-org/djust/blob/6317c79535cd0dc8bda4007c4564263bf452912e/README.md)

</details>

# docxtplrs (docxtpl reimplemented in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3 bindings; minijinja, quick-xml, zip)` · `LGPL-2.1-or-later` · 🟢 active

> Rust reimplementation of python-docx-template with the same Python API; 6-12x faster per render on small templates and about 60x on an 8.9 MB document in its own engine-vs-engine benchmark.

| | |
|---|---|
| **Beats** | docxtpl (python-docx-template, built on python-docx, lxml and jinja2) |
| **Claimed result** | ~6-12x faster than docxtpl on small templates (10/100/400 items, 30 renders each: 0.3-0.5/0.8-1.1/3.2-4.0ms vs 4.3-4.8/7.7-9.3/20-25ms per render); ~60x on an 8.9MB / 20k-paragraph document (0.3s vs ~20s for a full load-render-save cycle) |
| **Workload** | Generated templates with a title, a {%p %} paragraph loop and a {%tr %} table-row loop over 10, 100 and 400 items, plus an 8.9 MB document.xml with 20k paragraphs and nested loops; load, render and save to BytesIO |
| **Metric** | Time per full render cycle (best median over 3 interleaved rounds) |
| **Toolchain** | CPython 3.13, release build |
| **Measured** | 2026-07-28 |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | pip install docxtplrs |
| **Links** | [repository](https://github.com/yiyinzhang/docxtplrs) · [documentation](https://pypi.org/project/docxtplrs/) · [benchmark](https://github.com/yiyinzhang/docxtplrs/blob/3a1f7bee385a7d204c7cf696d891f2576cb9a9f5/README.md) |

## Verdict

The benchmark is engine-against-engine from Python on identical generated templates, timing a full load-render-save cycle, and the README gives the per-render ranges behind its ratios: 0.3-4.0 ms against 4.3-25 ms for 10-400 item loops, and 0.3 s against about 20 s on an 8.9 MB document. The ratios hold for those templates, with the caveats that the templates are synthetic, the hardware is not stated, and templating runs on minijinja rather than jinja2.

**Why tier C:** First-party benchmark script in the repository (tests/benchmark.py) run on CPython 3.13 with a release build; no hardware stated and no committed raw output.

## Use it when

- Generating many Word documents from templates, or very large ones, in Python
- You want docxtpl without the lxml/python-docx dependency chain

## Skip it when

- Templates that rely on jinja2-specific behaviour (minijinja differs in edge cases; undefined variables render empty)
- Code that passes get_docx() to third-party python-docx consumers: it returns a facade, not a python-docx Document
- Decimal or Fraction values whose exact formatting matters (they become floats)

## How it is fast

The whole pipeline (zip, XML, template preprocessing, table fixing, document model) is native Rust with minijinja, so a render no longer builds lxml trees, runs docxtpl's regex passes in Python and goes through jinja2; on large documents linear scanners replace regexes that backtrack.

## What it costs

- Binary wheel dependency
- Compatibility differences listed in the README's Limitations section
- LGPL licence

## Problems with the evidence

- Synthetic generated templates; the author advises re-measuring with your own templates
- No hardware stated
- Template engine is minijinja, not jinja2

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> - **Fast** — **~6-12x faster** than docxtpl (lxml + jinja2) on small templates   (title + paragraph loop + `{%tr %}` table-row loop over 10/100/400 items,   30 renders each: 0.3-0.5/0.8-1.1/3.2-4.0ms vs 4.3-4.8/7.7-9.3/20-25ms per   render), and **~60x** on an 8.9MB / 20k-paragraph document (0.3s vs ~20s   for a full load-render-save cycle). CPython 3.13, release build; reproduce with   `tests/ben…
>
> — [github.com/yiyinzhang/docxtplrs/blob/3a1f7bee385a7d204c7cf696d891f2…](https://github.com/yiyinzhang/docxtplrs/blob/3a1f7bee385a7d204c7cf696d891f2576cb9a9f5/README.md)

> - The engine is minijinja, not jinja2: broadly compatible, but exotic jinja2 edge   behavior is not guaranteed
>
> — [github.com/yiyinzhang/docxtplrs/blob/3a1f7bee385a7d204c7cf696d891f2…](https://github.com/yiyinzhang/docxtplrs/blob/3a1f7bee385a7d204c7cf696d891f2576cb9a9f5/README.md)

> Engine-vs-engine benchmark: docxtplrs vs python-docx-template (docxtpl).
>
> — [github.com/yiyinzhang/docxtplrs/blob/3a1f7bee385a7d204c7cf696d891f2…](https://github.com/yiyinzhang/docxtplrs/blob/3a1f7bee385a7d204c7cf696d891f2576cb9a9f5/tests/benchmark.py)

</details>

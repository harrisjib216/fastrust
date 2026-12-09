# fop (XSL-FO to PDF processor, against Apache FOP)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust XSL-FO processor whose '10-1200x faster than Java FOP' table has no Java measurement behind it.

| | |
|---|---|
| **Beats** | Apache FOP (Java), the XSL-FO formatter it reimplements |
| **Claimed result** | Simple document render ~50ms vs ~0.04ms (~1200x); parse 1000-page doc ~500ms vs <50ms (~10x); startup ~2000ms (JVM) vs <10ms (~200x); headline 10-1200x |
| **Workload** | Unspecified: rendering a simple document and parsing a 1000-page XSL-FO document |
| **Metric** | time (approximate) |
| **Last commit** | 2026-05-16 |
| **Platforms** | Any Rust target |
| **Install** | cargo add fop |
| **Links** | [repository](https://github.com/cool-japan/fop) · [documentation](https://docs.rs/fop) · [benchmark](https://github.com/cool-japan/fop/blob/053d00a5a29b4f1eac185691289498bb4c43c825/README.md) |

## Verdict

The README's 'real benchmark results' (10-1200x faster than Java FOP) are rounded approximations (~50 ms vs ~0.04 ms, <50 ms) with no machine, FOP version or method, and the repository's comparison benchmark only times the Rust crates; it says it 'can be used to compare against Java FOP' but never runs FOP. The 200x start-up row compares a JVM cold start with a native binary, which says nothing about formatting speed.

**Why tier D:** First-party, approximate figures with no published Java measurement, hardware or harness for the baseline.

## Skip it when

- Choosing it over Apache FOP for speed on the strength of these numbers

## How it is fast

A native binary avoids JVM start-up; no profile of formatting work against FOP is published.

## What it costs

- Partial XSL-FO 1.1 coverage compared with Apache FOP

## Problems with the evidence

- Approximate numbers, no hardware or FOP version
- The repository's benchmarks never run Java FOP
- Start-up row compares JVM cold start

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Real benchmark results against Java Apache FOP:
>
> — [github.com/cool-japan/fop/blob/053d00a5a29b4f1eac185691289498bb4c43…](https://github.com/cool-japan/fop/blob/053d00a5a29b4f1eac185691289498bb4c43c825/README.md)

> | Simple document render | ~50ms | ~0.04ms | **~1200×** | | Parse 1000-page doc | ~500ms | <50ms | **~10×** |
>
> — [github.com/cool-japan/fop/blob/053d00a5a29b4f1eac185691289498bb4c43…](https://github.com/cool-japan/fop/blob/053d00a5a29b4f1eac185691289498bb4c43c825/README.md)

> | Startup time | ~2000ms (JVM) | <10ms | **~200×** |
>
> — [github.com/cool-japan/fop/blob/053d00a5a29b4f1eac185691289498bb4c43…](https://github.com/cool-japan/fop/blob/053d00a5a29b4f1eac185691289498bb4c43c825/README.md)

> **10–1200× faster than Java FOP**
>
> — [github.com/cool-japan/fop/blob/053d00a5a29b4f1eac185691289498bb4c43…](https://github.com/cool-japan/fop/blob/053d00a5a29b4f1eac185691289498bb4c43c825/README.md)

> //! These benchmarks measure key operations and can be used to compare //! against Java FOP or track performance regressions.
>
> — [github.com/cool-japan/fop/blob/053d00a5a29b4f1eac185691289498bb4c43…](https://github.com/cool-japan/fop/blob/053d00a5a29b4f1eac185691289498bb4c43c825/benches/comparison_benchmarks.rs)

</details>

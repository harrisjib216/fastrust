# drf-rust (RustModelSerializer for Django REST Framework)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3, sqlx) plus Python` · `MIT` · 🟡 stale

> Replaces DRF ModelSerializer reads with generated JOIN/prefetch SQL run from Rust; the 37x headline likely reflects avoiding N+1 queries more than Rust.

| | |
|---|---|
| **Beats** | Django REST Framework's ModelSerializer on a 3-level nested serializer over PostgreSQL |
| **Claimed result** | 3-level nested serializer: 4,800 rows 10.356s vs 0.278s (37.3x); 38,400 rows 79.135s vs 4.145s (19.1x); 100 rows 0.042s vs 0.019s (2.2x) |
| **Workload** | Serializing querysets of 100 to 38,400 rows through a 3-level nested ModelSerializer |
| **Metric** | wall time per serialization (not stated how measured) |
| **Last commit** | 2026-04-01 |
| **Platforms** | CPython wheels; PostgreSQL, MySQL and SQLite |
| **Install** | pip install drf-rust |
| **Links** | [repository](https://github.com/john-tanner-dev/drf-rust) · [documentation](https://pypi.org/project/drf-rust/) · [benchmark](https://github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f91a5729a6bafbc/README.md) |

## Verdict

The '37×' compares two different query strategies as much as two languages. drf-rust rewrites the queryset into one SQL statement with LEFT JOINs for nested FK/O2O serializers plus batched prefetch queries, executed by sqlx in Rust; its own code describes the Python path it replaces as N+1 queries. The README does not say whether the DRF baseline used select_related/prefetch_related, and DRF's time grows about 21x from 100 to 400 rows (0.042s to 0.888s) for 4x the rows, which suggests per-row queries rather than serialization cost. No benchmark script, schema, hardware or versions are published, and the gain falls to 19.1x at 38,400 rows and 2.2x at 100 rows.

**Why tier D:** First-party table on an unpublished 'production PostgreSQL database' with no code, schema, hardware or library versions.

## Use it when

- Read-heavy DRF list endpoints with nested serializers that you cannot fix with select_related/prefetch_related

## Skip it when

- You have already optimized querysets with select_related/prefetch_related: the published comparison does not show that case
- You rely on custom field logic, model properties or signals that bypass a direct SQL read

## How it is fast

Flattens nested FK/O2O serializers into one JOINed SELECT and batches reverse relations into prefetch queries, then executes and converts rows in Rust (sqlx) instead of instantiating Django models.

## What it costs

- Bypasses the Django ORM for reads, opening a separate sqlx connection pool

## Problems with the evidence

- Baseline query optimization not stated; DRF timings look like N+1 queries
- No published benchmark code or environment

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Tested on a production PostgreSQL database with a **3-level nested serializer**.
>
> — [github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f…](https://github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f91a5729a6bafbc/README.md)

> |    100 |  0.042s |   0.019s |  **2.2x** | |    400 |  0.888s |   0.035s | **25.4x** |
>
> — [github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f…](https://github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f91a5729a6bafbc/README.md)

> |  4,800 | 10.356s |   0.278s | **37.3x** |
>
> — [github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f…](https://github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f91a5729a6bafbc/README.md)

> | 38,400 | 79.135s |   4.145s | **19.1x** |
>
> — [github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f…](https://github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f91a5729a6bafbc/README.md)

> Instead of falling back to Python (N+1 queries), child fields are flattened     into the parent's main SQL query with prefixed aliases
>
> — [github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f…](https://github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f91a5729a6bafbc/drf_rust/field_classifier.py)

>   2. Prefetch SQL templates: One per prefetch_field, with {ids} placeholder
>
> — [github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f…](https://github.com/john-tanner-dev/drf-rust/blob/8120607a908915d3791c101b8f91a5729a6bafbc/drf_rust/sql_generator.py)

</details>

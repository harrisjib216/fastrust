# pg_jsonschema (JSON Schema validation for PostgreSQL, built with pgrx)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A thin pgrx wrapper over the jsonschema crate for JSON Schema CHECK constraints; 3.3x faster than the PL/pgSQL postgres-json-schema on one small schema, down from the ~15x it first claimed.

| | |
|---|---|
| **Beats** | postgres-json-schema, the PL/pgSQL JSON Schema extension, through its validate_json_schema function in a CHECK constraint |
| **Claimed result** | Current README (Ryzen 9 9950X, PostgreSQL 17.2): 20k inserts validated by jsonb_matches_schema "Query Completed in 75 ms"; "the equivalent test using postgres-json-schema's `validate_json_schema` function ran in 245 ms. pg_jsonschema's ~3.3x speedup on this example JSON schema grows quickly as the schema becomes more complex." With the unreleased compiled schema type, ~19 ms, "~4x speedup" over recompiling per row. April 2026 README (M4 Max, PostgreSQL 16.13): 195 ms vs 2.0 seconds, "~10x speedup", compiled ~110 ms, "~1.8x speedup". v0.3.4 release README (M1 Max, PostgreSQL 16.2): 351 ms vs 5.54 seconds, "~15x speedup". The compiled type against postgres-json-schema on the current numbers is 12.9x (derived from page data). EDB (March 2026, aarch64, PostgreSQL 17.2, 100,000 rows): its C json_schema_validate beat pg_jsonschema 59 ms vs 348 ms (5.9x) on property checks with jsonb, 80 vs 334 ms (4.2x) with json, 48 vs 3,502 ms (73x) and 71 vs 3,518 ms (50x) with regex patterns, and 16 vs 148 ms (9x) when every row fails. |
| **Workload** | A table with a CHECK constraint validating each jsonb row against a two-property schema ({"a": number, "b": string}), filled by one INSERT ... SELECT of 20,000 generated rows; the same with postgres-json-schema's validate_json_schema. EDB's comparison validates 100,000 rows of varied data against five schemas and counts matches. |
| **Metric** | INSERT time for 20,000 rows (psql timing) |
| **Hardware** | AMD Ryzen 9 9950X, 64 GB (current README); earlier runs on an M4 Max and an M1 Max MacBook Pro; EDB's on an unnamed aarch64 Linux machine |
| **OS** | Arch Linux, kernel 7.0.9 (earlier runs macOS 26.3.1 and macOS 14.2) |
| **Toolchain** | PostgreSQL 17.2; pg_jsonschema master (pgrx 0.19.2, jsonschema crate 0.58.0); postgres-json-schema version not stated |
| **Measured** | 2026-09 |
| **Last commit** | 2026-10-28 |
| **Platforms** | PostgreSQL 13 to 18 on Linux and macOS; preinstalled on Supabase |
| **Install** | CREATE EXTENSION pg_jsonschema on Supabase; elsewhere the release .deb, PGXN, or cargo pgrx install --release |
| **Links** | [repository](https://github.com/supabase/pg_jsonschema) · [documentation](https://github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d3281f402ea67/README.md) · [benchmark](https://github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d3281f402ea67/README.md) |

## Verdict

The README's own number has shrunk with each re-measurement: ~15x faster than the PL/pgSQL validator in the v0.3.4 release README (M1 Max, 351 ms vs 5.54 s), ~10x in April 2026 (M4 Max, 195 ms vs 2.0 s) and ~3.3x now (Ryzen 9 9950X, 75 ms vs 245 ms), each on one two-property schema and 20,000 inserts with no published script. The line that the gap "grows quickly as the schema becomes more complex" has no measurement behind it, the compiled-schema speedups are on master but not in a release, and an independent March 2026 comparison found EDB's C validator 4-73x faster than pg_jsonschema, so it is faster than PL/pgSQL but not the fastest validator for Postgres.

**Why tier C:** First-party README numbers with the CPU, OS and PostgreSQL version stated and the SQL shown, but no benchmark script, no run count, no postgres-json-schema version and one trivial schema. The EDB comparison is independent of Supabase but written by the author of a competing C extension.

## Use it when

- You enforce JSON Schema in CHECK constraints and are on PL/pgSQL validators such as postgres-json-schema, or you need broad draft coverage (it inherits the jsonschema crate's spec support)
- You are on Supabase, where it is available without building anything

## Skip it when

- Validation speed on regex-heavy schemas is your bottleneck and you can run the release build: EDB measured pattern checks 50-73x slower than its C validator, which caches compiled regexes; master's compiled type addresses this but is unreleased
- Your schemas are simple enough for plain CHECK expressions on jsonb operators, which avoid schema validation entirely

## How it is fast

Validation runs in compiled Rust through the jsonschema crate instead of interpreting PL/pgSQL that walks the document with jsonb operators keyword by keyword. Master adds a jsonschema type whose validator is compiled once and cached per call site rather than rebuilt for every row, decodes the schema argument only on a cache miss, and validates jsonb instances in place instead of converting them to serde values first.

## What it costs

- Without the compiled type, the schema is parsed and the validator rebuilt on every call
- Needs a compiled extension (pgrx), which some managed Postgres services don't offer

## Problems with the evidence

- One two-property schema and one 20,000-row insert per figure, with no script and no repetition count; the README's claim that the gain grows with schema complexity is not measured
- The ratio fell from ~15x to ~10x to ~3.3x across three re-measurements on different machines, mostly because the PL/pgSQL baseline went from 5.54 s to 2.0 s to 245 ms; the pg_jsonschema time also fell from 351 ms to 75 ms
- The latest tagged release (v0.3.4) is the M1 Max README; the compiled type and the in-place validation behind the current numbers are only on master
- EDB's comparison predates the compiled type and in-place validation, used ::json schemas for pg_jsonschema, and notes its own C extension implements only a subset of the spec
- David E. Wheeler, author of the competing boon-based jsonschema extension, measured pg_jsonschema in his README (2024-2025, PostgreSQL 16, M3 Max, his eg/bench.sql, 200,000 CHECK-constrained inserts, one run each) and found it faster than his own extension (1,835 vs 2,643 ms for jsonb, against 741 ms with no validation); this does not test postgres-json-schema, and it predates pg_jsonschema's compiled schema type.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-10</summary>

> - AMD Ryzen 9 9950X (64GB) - Arch Linux, kernel 7.0.9 - PostgreSQL 17.2
>
> — [github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d…](https://github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d3281f402ea67/README.md)

> Validating the following schema on 20k unique inserts
>
> — [github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d…](https://github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d3281f402ea67/README.md)

> -- Query Completed in 75 ms
>
> — [github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d…](https://github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d3281f402ea67/README.md)

> for comparison, the equivalent test using postgres-json-schema's `validate_json_schema` function ran in 245 ms. pg_jsonschema's ~3.3x speedup on this example JSON schema grows quickly as the schema becomes more complex.
>
> — [github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d…](https://github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d3281f402ea67/README.md)

> | `jsonb_matches_compiled_schema` — compiled once, cached | ~19 ms |
>
> — [github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d…](https://github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d3281f402ea67/README.md)

> ~4x speedup; the gain grows with schema complexity since compilation cost is paid only once per callsite.
>
> — [github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d…](https://github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d3281f402ea67/README.md)

> pg_jsonschema is a (very) thin wrapper around the [jsonschema](https://docs.rs/jsonschema/latest/jsonschema/) rust crate.
>
> — [github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d…](https://github.com/supabase/pg_jsonschema/blob/d051cb025e781010cf92fa0cf04d3281f402ea67/README.md)

> - 2024 MacBook Pro M4 Max (64GB) - macOS 26.3.1 - PostgreSQL 16.13
>
> — [github.com/supabase/pg_jsonschema/blob/18223586cfd1a20e6ca187923f3f…](https://github.com/supabase/pg_jsonschema/blob/18223586cfd1a20e6ca187923f3f2c7168a70bd0/README.md)

> -- Query Completed in 195 ms
>
> — [github.com/supabase/pg_jsonschema/blob/18223586cfd1a20e6ca187923f3f…](https://github.com/supabase/pg_jsonschema/blob/18223586cfd1a20e6ca187923f3f2c7168a70bd0/README.md)

> for comparison, the equivalent test using postgres-json-schema's `validate_json_schema` function ran in 2.0 seconds. pg_jsonschema's ~10x speedup on this example JSON schema grows quickly as the schema becomes more complex.
>
> — [github.com/supabase/pg_jsonschema/blob/18223586cfd1a20e6ca187923f3f…](https://github.com/supabase/pg_jsonschema/blob/18223586cfd1a20e6ca187923f3f2c7168a70bd0/README.md)

> | `jsonb_matches_compiled_schema` — compiled once, cached | ~110 ms |
>
> — [github.com/supabase/pg_jsonschema/blob/18223586cfd1a20e6ca187923f3f…](https://github.com/supabase/pg_jsonschema/blob/18223586cfd1a20e6ca187923f3f2c7168a70bd0/README.md)

> ~1.8x speedup; the gain grows with schema complexity
>
> — [github.com/supabase/pg_jsonschema/blob/18223586cfd1a20e6ca187923f3f…](https://github.com/supabase/pg_jsonschema/blob/18223586cfd1a20e6ca187923f3f2c7168a70bd0/README.md)

> - 2021 MacBook Pro M1 Max (32GB) - macOS 14.2 - PostgreSQL 16.2
>
> — [github.com/supabase/pg_jsonschema/blob/cbe74b570d38aa0c4d42914e7a11…](https://github.com/supabase/pg_jsonschema/blob/cbe74b570d38aa0c4d42914e7a118bcb3adaee7a/README.md)

> -- Query Completed in 351 ms
>
> — [github.com/supabase/pg_jsonschema/blob/cbe74b570d38aa0c4d42914e7a11…](https://github.com/supabase/pg_jsonschema/blob/cbe74b570d38aa0c4d42914e7a118bcb3adaee7a/README.md)

> for comparison, the equivalent test using postgres-json-schema's `validate_json_schema` function ran in 5.54 seconds. pg_jsonschema's ~15x speedup on this example JSON schema grows quickly as the schema becomes more complex.
>
> — [github.com/supabase/pg_jsonschema/blob/cbe74b570d38aa0c4d42914e7a11…](https://github.com/supabase/pg_jsonschema/blob/cbe74b570d38aa0c4d42914e7a118bcb3adaee7a/README.md)

> March 10, 2026
>
> — [enterprisedb.com/blog/validating-shape-your-json-data](https://enterprisedb.com/blog/validating-shape-your-json-data)

> The test setup: a table with 100,000 rows of varied data (name, age, email, score fields), stored as both json and jsonb columns.
>
> — [enterprisedb.com/blog/validating-shape-your-json-data](https://enterprisedb.com/blog/validating-shape-your-json-data)

> Property + required (jsonb) 59 ms 348 ms 5.9x Property + required (json) 80 ms 334 ms 4.2x Regex patterns (jsonb) 48 ms 3,502 ms 73x Regex patterns (json) 71 ms 3,518 ms 50x Validation failure (jsonb) 16 ms 148 ms 9x
>
> — [enterprisedb.com/blog/validating-shape-your-json-data](https://enterprisedb.com/blog/validating-shape-your-json-data)

> This was tested on a single machine (aarch64 Linux) with PostgreSQL 17.2.
>
> — [enterprisedb.com/blog/validating-shape-your-json-data](https://enterprisedb.com/blog/validating-shape-your-json-data)

> Our extension implements a subset of the spec in C, which gives it less overhead but also fewer features.
>
> — [enterprisedb.com/blog/validating-shape-your-json-data](https://enterprisedb.com/blog/validating-shape-your-json-data)

> A quick benchmark in `eg/bench.sql` compares the performance for a simple validation a check constraint between the jsonschema and [pg_jsonschema]. Example testing `jsonschema` with PostgreSQL 16 on an M3 Max MacBook Pro with 32G of RAM:
>
> — [github.com/theory/pg-jsonschema-boon/blob/400ddfea0ff08eb9e046cf9d3…](https://github.com/theory/pg-jsonschema-boon/blob/400ddfea0ff08eb9e046cf9d3dca2e854d881056/README.md)

> # Test jsonschema JSONB validation for 200_000 iterations ###################################################################### Time: 2643.178 ms (00:02.643)
>
> — [github.com/theory/pg-jsonschema-boon/blob/400ddfea0ff08eb9e046cf9d3…](https://github.com/theory/pg-jsonschema-boon/blob/400ddfea0ff08eb9e046cf9d3dca2e854d881056/README.md)

> # Test pg_jsonschema JSONB validation for 200_000 iterations ###################################################################### Time: 1834.598 ms (00:01.835)
>
> — [github.com/theory/pg-jsonschema-boon/blob/400ddfea0ff08eb9e046cf9d3…](https://github.com/theory/pg-jsonschema-boon/blob/400ddfea0ff08eb9e046cf9d3dca2e854d881056/README.md)

> # Test without JSONB validation for 200_000 iterations ###################################################################### Time: 741.202 ms
>
> — [github.com/theory/pg-jsonschema-boon/blob/400ddfea0ff08eb9e046cf9d3…](https://github.com/theory/pg-jsonschema-boon/blob/400ddfea0ff08eb9e046cf9d3dca2e854d881056/README.md)

</details>

# pulse-jsonpath-ng (Rust parser front end for jsonpath-ng)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON querying (jq filters and JSONPath)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, abi3)` · `Apache-2.0` · 🟢 active

> Drop-in Rust parser for jsonpath-ng expressions; ~500x on parse() was measured before jsonpath-ng 1.10 stopped rebuilding its PLY tables per call.

| | |
|---|---|
| **Beats** | jsonpath_ng.parse (PLY-based, version not stated; the package accepts jsonpath-ng>=1.5) |
| **Claimed result** | Median parse of items[*].price ~2.5 ms for jsonpath_ng vs ~5 µs (~×500). jsonpath-ng 1.10.0 changelog: parser instantiation over 20 times faster, parsing over 50% faster |
| **Workload** | Parsing a 3-segment JSONPath expression (items[*].price) with no caching |
| **Metric** | Median time per parse() call |
| **Last commit** | 2026-06-18 |
| **Platforms** | abi3 wheels for CPython 3.11+ on Linux x86_64/aarch64, macOS Apple Silicon and Windows |
| **Install** | pip install pulse-jsonpath-ng |
| **Links** | [repository](https://github.com/astekgroup/pulse-jsonpath-ng) · [documentation](https://pypi.org/project/pulse-jsonpath-ng/) · [benchmark](https://github.com/astekgroup/pulse-jsonpath-ng/blob/cfb4fbb5d1afeff8fda1345a7e4e5c62b46d35a5/README.md#performance) |

## Verdict

The ~500x (about 2.5 ms against 5 µs per parse) is real against the jsonpath-ng it was measured on, where jsonpath_ng.parse() builds a new PLY parser and its LALR tables on every call. It is stale: jsonpath-ng 1.10.0 (October 2026) ships pre-generated PLY tables, which its changelog says makes parser instantiation over 20 times faster and parsing over 50% faster, so the gap against a current jsonpath-ng is roughly an order of magnitude smaller. The README itself notes that code which caches compiled expressions sees no gain, and only parsing is accelerated: .find() is still jsonpath-ng's Python evaluator.

**Why tier C:** First-party; the timing script is in the README, but no hardware, Python or jsonpath-ng version is given.

## Use it when

- Code on jsonpath-ng older than 1.10 that calls parse() inline on every request and cannot cache expressions

## Skip it when

- You already cache parsed expressions
- You can upgrade to jsonpath-ng 1.10 or later, which removes most of the per-call cost
- Your time goes into .find(), which is unchanged

## How it is fast

A hand-written recursive-descent parser in Rust builds jsonpath-ng's own AST classes directly, skipping PLY; anything outside the common dot/bracket subset falls back to jsonpath-ng.

## What it costs

- Extra native dependency on top of jsonpath-ng

## Problems with the evidence

- Measured against a jsonpath-ng that rebuilt its parse tables per call
- Descendant, filter and union expressions fall back to jsonpath-ng's parser

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | `jsonpath_ng.parse` | ~2.5 ms | — | | `pulse_jsonpath_ng.parse` | **~5 µs** | **~×500** |
>
> — [github.com/astekgroup/pulse-jsonpath-ng/blob/cfb4fbb5d1afeff8fda134…](https://github.com/astekgroup/pulse-jsonpath-ng/blob/cfb4fbb5d1afeff8fda1345a7e4e5c62b46d35a5/README.md)

> it's built on PLY with `write_tables=0`, so it **rebuilds the LALR parse table (and the lexer table) on every single call**
>
> — [github.com/astekgroup/pulse-jsonpath-ng/blob/cfb4fbb5d1afeff8fda134…](https://github.com/astekgroup/pulse-jsonpath-ng/blob/cfb4fbb5d1afeff8fda1345a7e4e5c62b46d35a5/README.md)

> If you already cache compiled expressions you won't see this
>
> — [github.com/astekgroup/pulse-jsonpath-ng/blob/cfb4fbb5d1afeff8fda134…](https://github.com/astekgroup/pulse-jsonpath-ng/blob/cfb4fbb5d1afeff8fda1345a7e4e5c62b46d35a5/README.md)

> We port **only the parser**; `find` stays in jsonpath_ng
>
> — [github.com/astekgroup/pulse-jsonpath-ng/blob/cfb4fbb5d1afeff8fda134…](https://github.com/astekgroup/pulse-jsonpath-ng/blob/cfb4fbb5d1afeff8fda1345a7e4e5c62b46d35a5/README.md)

> Use pre-generated PLY lex/parse tables.
>
> — [github.com/h2non/jsonpath-ng/blob/b55452c0b9f5ad05c3014d32ae0d8fbed…](https://github.com/h2non/jsonpath-ng/blob/b55452c0b9f5ad05c3014d32ae0d8fbed46295be/CHANGELOG.rst)

> Base parser instantiation is now over 20 times faster,     and extended parser instantiation is over 50 times faster.     In addition, actual parsing is over 50% faster.
>
> — [github.com/h2non/jsonpath-ng/blob/b55452c0b9f5ad05c3014d32ae0d8fbed…](https://github.com/h2non/jsonpath-ng/blob/b55452c0b9f5ad05c3014d32ae0d8fbed46295be/CHANGELOG.rst)

> 1.10.0 - 2026-10-09
>
> — [github.com/h2non/jsonpath-ng/blob/b55452c0b9f5ad05c3014d32ae0d8fbed…](https://github.com/h2non/jsonpath-ng/blob/b55452c0b9f5ad05c3014d32ae0d8fbed46295be/CHANGELOG.rst)

</details>

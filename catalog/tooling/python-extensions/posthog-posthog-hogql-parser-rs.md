# hogql_parser_rs (PostHog's hand-written Rust HogQL parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3) Python extension` · `MIT` · 🟢 active

> PostHog's hand-rolled Rust parser for its HogQL SQL dialect; about 15x faster than the ANTLR-generated C++ parser on expressions and 50-55x on SELECTs, by PostHog's own script.

| | |
|---|---|
| **Beats** | PostHog's C++ HogQL parser (ANTLR4-generated, shipped as the hogql_parser Python extension, backend cpp-json) |
| **Claimed result** | About 15× faster than the C++ parser on parse_expr and 50–55× on parse_select, same input and machine; backends table: '~15× / ~50× faster' |
| **Workload** | Parsing the HogQL query corpus used by PostHog's parser-parity tests with parse_expr and parse_select, C++ ANTLR backend vs the Rust backend, both returning the same JSON AST; per-call microseconds over repeated batches. |
| **Metric** | time per parse call |
| **Toolchain** | Built with maturin develop --release as a cp312-abi3 wheel (rustc version not stated) |
| **Last commit** | 2026-12-09 |
| **Platforms** | cp312-abi3 wheels for Linux x86_64/aarch64 (manylinux and musllinux) and macOS arm64/x86_64 |
| **Install** | pip install hogql-parser-rs |
| **Links** | [repository](https://github.com/PostHog/posthog) · [documentation](https://pypi.org/project/hogql-parser-rs/) · [benchmark](https://github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b57fa22/rust/hogql/parser/README.md) |

## Verdict

PostHog's README says the Rust parser is about 15x faster than the C++ ANTLR parser on parse_expr and 50-55x on parse_select, measured with a committed side-by-side script against the same queries; PostHog now uses it as its primary production backend. No machine or raw results are published.

**Why tier C:** First-party; the benchmark script (posthog/hogql/scripts/parser_bench.py) is public, but the README gives only rounded ratios with no hardware, versions or raw timings.

## Use it when

- You parse HogQL (PostHog's ClickHouse SQL dialect) from Python, especially many SELECT statements
- You run PostHog's query layer and parsing shows up in latency

## Skip it when

- You need guaranteed grammar parity: the C++ ANTLR parser remains the source of truth and the Rust one can lag grammar changes
- You are outside PostHog's stack; the parser only understands HogQL

## How it is fast

A hand-written lexer and Pratt/recursive-descent parser replaces ANTLR4's generated parser, which pays for adaptive LL(*) prediction and a generic parse tree before the AST is built; the Rust parser builds the AST directly, and its rust-py backend skips the JSON round trip by creating Python AST objects through PyO3.

## What it costs

- Grammar changes must be made twice, in the ANTLR grammar and by hand in Rust
- Python 3.12+ only (abi3 wheel)

## Problems with the evidence

- Rounded first-party ratios only; no hardware, timings or query counts are published in the README
- The script's docstring notes 5-7% run-to-run drift on the same machine

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> About **15× faster than the C++ parser on `parse_expr`** and **50–55× on `parse_select`**, against the same input, on the same machine. The numbers come from `posthog/hogql/scripts/parser_bench.py`
>
> — [github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b5…](https://github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b57fa22/rust/hogql/parser/README.md)

> | `rust-json`               | This crate. ~15× / ~50× faster, behaviour identical (modulo the long tail).    |
>
> — [github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b5…](https://github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b57fa22/rust/hogql/parser/README.md)

> | `cpp-json`                | Production default. ANTLR-based, oracle for everything below.                  |
>
> — [github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b5…](https://github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b57fa22/rust/hogql/parser/README.md)

> This crate, returning `posthog.hogql.ast` dataclasses directly via PyO3 (no JSON round-trip). Production primary.
>
> — [github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b5…](https://github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b57fa22/rust/hogql/parser/README.md)

> When grammar, AST shape, or any visible behaviour disagrees between the two, the C++ ANTLR parser is right and this one is wrong.
>
> — [github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b5…](https://github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b57fa22/rust/hogql/parser/README.md)

</details>

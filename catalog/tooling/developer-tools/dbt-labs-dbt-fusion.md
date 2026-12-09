# dbt Fusion engine (project parsing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Mixed licensing · `Rust` · `Elastic-2.0 AND Apache-2.0` · 🟢 active

> Rust rewrite of dbt's execution engine; an early build parsed a 100,000-model synthetic project in under 10 seconds where dbt Core took almost 20 minutes.

| | |
|---|---|
| **Beats** | dbt Core (Python) project parsing, cold and partial; version not stated |
| **Claimed result** | 10,000-model project parsed in under 600ms; 20,000 models in about a second vs well over a minute for a dbt Core cold parse and about 12 seconds for a partial parse; 100,000 models in under 10 seconds vs almost 20 minutes. minijinja evaluates a ref 30 times faster than dbt's static analyzer, itself about 3x faster than full Jinja rendering |
| **Workload** | Parse synthetic dbt projects of 10,000 to 100,000 models (Jinja rendering of ref and config calls, building the DAG) |
| **Metric** | parse wall time |
| **Measured** | 2025-02-19 |
| **Last commit** | 2026-06-04 |
| **Platforms** | Linux (x86_64, aarch64, armv7), macOS (x86_64, aarch64); precompiled binaries recommended |
| **Install** | Precompiled dbt Fusion binary from dbt Labs (see docs), or build the published crates from the repository |
| **Links** | [repository](https://github.com/dbt-labs/dbt-fusion) · [documentation](https://docs.getdbt.com/docs/fusion) · [benchmark](https://docs.getdbt.com/blog/faster-project-parsing-with-rust) |

## Verdict

dbt Labs' February 2025 post reports an early build of the Rust engine parsing a synthetic 20,000-model project in about a second, where dbt Core's cold parse takes well over a minute and a no-change partial parse about 12 seconds, and a 100,000-model project in under 10 seconds against almost 20 minutes. The gap is large and the mechanism (evaluating Jinja with minijinja instead of Python Jinja plus a static analyzer) is plausible, but the projects are synthetic, the figures are approximations read off charts, no hardware or dbt Core version is given, and it measures parsing only, not runs against a warehouse.

**Why tier D:** First-party blog with rounded figures and charts; synthetic projects on an unreleased build, no hardware or versions.

## Use it when

- Large dbt projects where parse time dominates the edit-run loop
- Projects that cannot use partial parsing today

## Skip it when

- You depend on dbt Core behaviours Fusion enforces more strictly, or on adapters Fusion does not support yet
- You need an OSI open-source licence: most of the engine is under ELv2

## How it is fast

Every model's Jinja is evaluated with minijinja, a Rust Jinja implementation, instead of rendering in Python or relying on dbt Core's static analyzer, and the engine is a single native binary.

## What it costs

- Source-available (ELv2) for most of the engine
- Stricter validation than dbt Core can require project fixes

## Problems with the evidence

- Synthetic projects on an early build
- Figures are approximate and partly chart-only
- Parsing only; warehouse execution time is unaffected

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> parsing a 10,000 model project in under 600ms
>
> — [docs.getdbt.com/blog/faster-project-parsing-with-rust](https://docs.getdbt.com/blog/faster-project-parsing-with-rust)

> Even a 20,000-model project finished parsing in about a second. The equivalent cold parse takes well over a minute, and a partial parse (with no changed files) took about 12 seconds.
>
> — [docs.getdbt.com/blog/faster-project-parsing-with-rust](https://docs.getdbt.com/blog/faster-project-parsing-with-rust)

> The new dbt engine parsed our 100,000 model example project in under 10 seconds, compared with almost 20 minutes.
>
> — [docs.getdbt.com/blog/faster-project-parsing-with-rust](https://docs.getdbt.com/blog/faster-project-parsing-with-rust)

> minijinja can fully evaluate a ref 30 times faster than today's dbt can even statically analyze it.
>
> — [docs.getdbt.com/blog/faster-project-parsing-with-rust](https://docs.getdbt.com/blog/faster-project-parsing-with-rust)

> dbt's parser has used a static analyzer to resolve refs when possible, which is about 3x faster than going through the whole rigmarole above.
>
> — [docs.getdbt.com/blog/faster-project-parsing-with-rust](https://docs.getdbt.com/blog/faster-project-parsing-with-rust)

> I've been running some synthetic projects against an early build of the new dbt engine
>
> — [docs.getdbt.com/blog/faster-project-parsing-with-rust](https://docs.getdbt.com/blog/faster-project-parsing-with-rust)

> February 19, 2025
>
> — [docs.getdbt.com/blog/faster-project-parsing-with-rust](https://docs.getdbt.com/blog/faster-project-parsing-with-rust)

> While dbt Core was written in Python, the dbt Fusion engine is written in Rust, and compiled to a single application binary.
>
> — [github.com/dbt-labs/dbt-fusion/blob/9977b6cbb1b761065536300037560d8…](https://github.com/dbt-labs/dbt-fusion/blob/9977b6cbb1b761065536300037560d8e3c037011/README.md)

> Unless otherwise specified, every folder and file in this repository is licensed under the Elastic License 2.0 (ELv2).
>
> — [github.com/dbt-labs/dbt-fusion/blob/9977b6cbb1b761065536300037560d8…](https://github.com/dbt-labs/dbt-fusion/blob/9977b6cbb1b761065536300037560d8e3c037011/LICENSES.md)

</details>

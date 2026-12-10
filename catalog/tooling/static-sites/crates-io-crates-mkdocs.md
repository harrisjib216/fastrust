# mkdocs (rusty-ssg's Rust MkDocs compiler crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · No open-source license · `Rust` · `AGPL-3.0` · ⚪ unknown

> A 0.0.0 Rust MkDocs reimplementation whose README claims 0.8s against MkDocs' 2.5s on a 100-page site, with no method and no public source.

| | |
|---|---|
| **Beats** | MkDocs (Python), the Markdown documentation site generator |
| **Claimed result** | Build time, 100-page site: Python MkDocs 2.5s vs Rust MkDocs Compiler 0.8s; peak memory 120MB vs 35MB |
| **Workload** | Building an unspecified 100-page MkDocs site |
| **Metric** | build time; peak memory |
| **Measured** | 2026-03-20 |
| **Last commit** | 2026-03-20 |
| **Install** | cargo install mkdocs (0.0.0) |
| **Links** | [documentation](https://docs.rs/mkdocs) · [benchmark](https://docs.rs/crate/mkdocs/0.0.0/source/README.md) |

## Verdict

The README of this 0.0.0 crate lists a 100-page site building in 0.8s against 2.5s for Python MkDocs and 35MB against 120MB peak memory, but gives no site, versions, hardware, method or script, and the GitHub repository it names is not public, so the figures cannot be traced or reproduced. The same README lists full theme support and a plugin system as unfinished roadmap items, so whatever was timed did not build what MkDocs builds.

**Why tier D:** Bare numbers in a README code block, with no method, environment or reachable source.

## Use it when

- Not recommended: no public source, and the README lists themes and plugins as unimplemented

## Skip it when

- You need a working MkDocs replacement; consider Zensical, which is catalogued separately

## How it is fast

Not documented beyond the README's general appeal to native code and async parallel processing.

## What it costs

- AGPL-3.0 licence

## Problems with the evidence

- No site, versions, hardware or script are given for the timing
- The repository named in the crate metadata is not public
- Theme support and plugins are listed as roadmap items, so the timed build was not equivalent to MkDocs

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> # Build time comparison (100-page site) Python MkDocs: 2.5s Rust MkDocs Compiler: 0.8s
>
> — [docs.rs/crate/mkdocs/0.0.0/source/README.md](https://docs.rs/crate/mkdocs/0.0.0/source/README.md)

> # Memory usage (peak) Python MkDocs: 120MB Rust MkDocs Compiler: 35MB
>
> — [docs.rs/crate/mkdocs/0.0.0/source/README.md](https://docs.rs/crate/mkdocs/0.0.0/source/README.md)

> - [ ] Full theme support - [ ] Plugin system
>
> — [docs.rs/crate/mkdocs/0.0.0/source/README.md](https://docs.rs/crate/mkdocs/0.0.0/source/README.md)

> - **Build Speed**: Significantly faster than the original Python implementation
>
> — [docs.rs/crate/mkdocs/0.0.0/source/README.md](https://docs.rs/crate/mkdocs/0.0.0/source/README.md)

</details>

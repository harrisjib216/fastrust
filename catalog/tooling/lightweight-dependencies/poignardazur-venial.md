# venial (lightweight declaration parser for proc macros)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Lightweight dependencies for faster builds](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Declaration-only parser for derive macros; cut a clean miniserde check by about 30% against syn, but its own author now recommends it only for niche cases.

| | |
|---|---|
| **Beats** | syn 1 (with quote and proc-macro2) as the parser behind miniserde's derive |
| **Claimed result** | miniserde clean cargo check: 6.30s with venial vs 9.52s with syn at -j1, 3.17s vs 4.79s at -j4; syn takes 2.11s to compile and venial 0.58s in 4-threaded builds; "switching to venial removes ~30% of the build time"; no change for incremental builds |
| **Workload** | Clean cargo check of miniserde at a 2022 commit against a fork that replaces syn with venial in its derive crate, with one and four jobs; per-crate times from cargo check --timings. |
| **Metric** | build time (cargo check) |
| **Hardware** | AMD Ryzen 7 1800X (8 cores, 16 threads), 32 GB RAM, SSD |
| **Measured** | 2022-03 |
| **Last commit** | 2025-02-01 |
| **Platforms** | Any host that builds proc macros |
| **Install** | cargo add venial (in the proc-macro crate, in place of syn) |
| **Links** | [repository](https://github.com/PoignardAzur/venial) · [documentation](https://docs.rs/venial) · [benchmark](https://github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f319eb29b959/README.md) |

## Verdict

Porting miniserde's derive from syn to venial cut a clean cargo check from 9.52s to 6.30s single-threaded and from 4.79s to 3.17s with four jobs, about 30%. The author now calls it worth it "Only for niche use-cases": incremental builds see no benefit, and the gap shrinks with parallelism and when syn is already in the build.

**Why tier C:** First-party single comparison with pinned commits of both miniserde variants and the CPU stated, but no rustc version and no repeated-run statistics.

## Use it when

- A derive macro whose dependency tree would otherwise contain no syn at all, where clean-build time matters (CI without caches, low-core machines)

## Skip it when

- Incremental builds: the author says venial never improves them
- syn is already compiled for other dependencies such as serde_derive, thiserror or clap_derive
- You need to inspect expressions or types inside the macro input

## How it is fast

venial parses only declarations (structs, enums, unions, functions, impls) at the item level and leaves types and expressions as unparsed token streams, so it is a far smaller crate than syn with its full grammar and AST. In a clean build the 0.58s venial compile replaces the 2.11s syn compile on the critical path.

## What it costs

- Accepts any syntactically valid declaration even when it isn't semantically valid
- Fewer helpers and a smaller ecosystem than syn
- Types and expressions stay as token streams that your macro must handle itself

## Problems with the evidence

- One project (miniserde), one machine, single runs from March 2022 with syn 1; no rustc version
- The maintainer says he has no intention to work on venial himself and will only merge PRs; the last release, 0.6.1, is from February 2025
- cargo check only; the README says release and codegen builds show roughly the same trend but gives no numbers

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> $ cargo check -j1 # miniserde-venial, clean build     Finished dev [unoptimized + debuginfo] target(s) in 6.30s $ cargo check -j1 # miniserde, clean build     Finished dev [unoptimized + debuginfo] target(s) in 9.52s
>
> — [github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f31…](https://github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f319eb29b959/README.md)

> $ cargo check -j4 # miniserde-venial, clean build     Finished dev [unoptimized + debuginfo] target(s) in 3.17s $ cargo check -j4 # miniserde, clean build     Finished dev [unoptimized + debuginfo] target(s) in 4.79s
>
> — [github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f31…](https://github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f319eb29b959/README.md)

> Most of the difference comes from syn and venial themselves: `cargo check --timings` shows that syn takes 2.11s to compile and venial takes 0.58s in 4-threaded builds.
>
> — [github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f31…](https://github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f319eb29b959/README.md)

> for the miniserde project, switching to venial removes ~30% of the build time.
>
> — [github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f31…](https://github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f319eb29b959/README.md)

> My machine is desktop computer with an AMD Ryzen 7 1800x (8 cores, 16 threads), I have 32GB of RAM and a 2.5TB SSD.
>
> — [github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f31…](https://github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f319eb29b959/README.md)

> Two years after starting the project, my answer is now "Only for niche use-cases".
>
> — [github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f31…](https://github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f319eb29b959/README.md)

> Venial never improves incremental build times at all (since dependencies are cached, even when incremental compilation is off).
>
> — [github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f31…](https://github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f319eb29b959/README.md)

> I have no intention to work on venial in the near future myself, but I will still merge PRs.
>
> — [github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f31…](https://github.com/poignardazur/venial/blob/c5b6039460d865a174b739511e94f319eb29b959/README.md)

</details>

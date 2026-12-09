# StaticWeaver (templating engine, against Tera, MiniJinja and Askama)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Templating engine billed as 'fast' and 'Tera-tier' that its own benchmarks show slower than Tera on 6 of 7 workloads.

| | |
|---|---|
| **Beats** | Tera, the default runtime template engine, plus MiniJinja and compiled Askama, on the same workloads |
| **Claimed result** | simple_sub 497 ns vs Tera 388 ns; each_1000 557 µs vs 171 µs (MiniJinja 184 µs); if_chain 2.51 µs vs 455 ns; escape_heavy 26.2 µs vs Tera 77.8 µs (Beats Tera 3.0×) |
| **Workload** | Rendering seven template micro-benchmarks: single and 32 substitutions, a 10 KB escape-heavy body, loops of 100 and 1,000 items, nested conditionals and a filter chain |
| **Metric** | time per render (Criterion) |
| **Hardware** | Apple M-series |
| **OS** | macOS |
| **Toolchain** | Rust stable |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any Rust target; core builds for no_std + alloc |
| **Install** | cargo add staticweaver |
| **Links** | [repository](https://github.com/sebastienrousseau/staticweaver) · [documentation](https://docs.rs/staticweaver) · [benchmark](https://github.com/sebastienrousseau/staticweaver/blob/82d2269f5435af96bc5acab2e417df261e29a6a4/README.md) |

## Verdict

The crate describes itself as a 'Small, safe, fast templating engine' and headlines 'Tera-tier templating', but its own Criterion table has Tera faster on six of seven workloads, by 1.3-5.5x (e.g. each_1000 557 µs vs 171 µs, if_chain 2.51 µs vs 455 ns); the only win is HTML-escape-heavy rendering (26.2 µs vs 77.8 µs, the README's 'Beats Tera 3.0×') (ratios derived from page data). The 'Wins or ties Minijinja on 4/7' line counts results 4-8% slower as ties, and loops and conditionals are 2.5-3.8x slower than MiniJinja. It is not faster than the default.

**Why tier C:** First-party; Criterion harness and settings are stated, hardware only as Apple M-series.

## Skip it when

- Rendering speed matters: Tera, MiniJinja or Askama were faster on loops and conditionals in its own table

## How it is fast

Interprets parsed templates at run time with an entity-aware scalar escape fast path; no compile-time code generation.

## What it costs

- Mustache-compatible syntax with Tera-style expressions; zero unsafe code

## Problems with the evidence

- Wins only on escape-heavy rendering
- Hardware given only as Apple M-series

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Small, safe, fast templating engine for Rust.
>
> — [github.com/sebastienrousseau/staticweaver/blob/82d2269f5435af96bc5a…](https://github.com/sebastienrousseau/staticweaver/blob/82d2269f5435af96bc5acab2e417df261e29a6a4/crates/staticweaver/Cargo.toml)

> Benchmarked on Apple M-series, Rust stable. All libraries compiled with `--release` via Criterion (2 s warm-up + 5 s measurement).
>
> — [github.com/sebastienrousseau/staticweaver/blob/82d2269f5435af96bc5a…](https://github.com/sebastienrousseau/staticweaver/blob/82d2269f5435af96bc5acab2e417df261e29a6a4/README.md)

> | Workload | staticweaver | Tera | Minijinja | Askama | | :--- | ---: | ---: | ---: | ---: | | `simple_sub` (1 tag) | **497 ns** | 388 ns | 591 ns | 95 ns | | `many_sub_32` (32 tags) | **12.85 µs** | 5.96 µs | 14.40 µs | 973 ns | | `escape_heavy` (10 KB body, 5% metachar) | 26.2 µs† | 77.8 µs | 24.3 µs | 23.2 µs | | `each_100` | 58.3 µs | 17.8 µs | 23.6 µs | 5.24 µs | | `each_1000` | 557 µs | 171 …
>
> — [github.com/sebastienrousseau/staticweaver/blob/82d2269f5435af96bc5a…](https://github.com/sebastienrousseau/staticweaver/blob/82d2269f5435af96bc5acab2e417df261e29a6a4/README.md)

> **Wins or ties Minijinja on 4/7 workloads.** Beats Tera 3.0× on `escape_heavy`.
>
> — [github.com/sebastienrousseau/staticweaver/blob/82d2269f5435af96bc5a…](https://github.com/sebastienrousseau/staticweaver/blob/82d2269f5435af96bc5acab2e417df261e29a6a4/README.md)

> Tera-tier templating in bytes.
>
> — [github.com/sebastienrousseau/staticweaver/blob/82d2269f5435af96bc5a…](https://github.com/sebastienrousseau/staticweaver/blob/82d2269f5435af96bc5acab2e417df261e29a6a4/README.md)

</details>

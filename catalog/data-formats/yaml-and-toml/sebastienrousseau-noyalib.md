# noyalib (YAML 1.2 with serde)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [YAML and TOML](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust YAML 1.2 library with serde and a lossless CST; parses 1.5x-2.8x faster than serde_yaml_ng and 2.5x-3.3x faster than serde-saphyr in its own runs.

| | |
|---|---|
| **Beats** | serde_yaml_ng (the maintained fork of the deprecated serde_yaml), plus serde-saphyr 1.2.0, yaml-rust2, serde_yml and yaml-spanned |
| **Claimed result** | Deserialize, Apple A18 Pro, noyalib vs serde-saphyr 1.2.0 vs serde_yaml_ng: simple 2.15 µs vs 5.49 µs (2.55×) vs 3.76 µs (1.75×); nested 13.32 µs vs 38.34 µs (2.88×) vs 19.26 µs (1.45×); large_list 1.09 ms vs 3.10 ms (2.84×) vs 2.12 ms (1.94×); github_actions 76.72 µs vs 250.41 µs (3.26×) vs 211.06 µs (2.75×); k8s multi-document 134.04 µs vs 380.09 µs for serde_yaml_ng (2.84×). yaml-rust2: 2.70 µs, 16.13 µs, 1.79 ms. Serialize vs serde_yaml_ng (Apple M4, fat LTO): 3.00×–4.34× |
| **Workload** | Parse five YAML fixtures (3-field, 20-field nested, 500-item list, a GitHub Actions workflow with comments, a multi-document Kubernetes file) into a Value; serialize typed values |
| **Metric** | time per document (Criterion median) |
| **Hardware** | Apple A18 Pro (same-session table); Apple M4 (tuned-build tables) |
| **Toolchain** | rustc 1.98.0, default bench profile (same-session table); Rust 1.95 with fat LTO, codegen-units=1 (M4 tables) |
| **Measured** | 2026-09-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; no_std with alloc; WebAssembly |
| **Install** | cargo add noyalib |
| **Links** | [repository](https://github.com/sebastienrousseau/noyalib) · [documentation](https://docs.rs/noyalib) · [benchmark](https://github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfaddf5d9e92b044ce0/docs/BENCHMARKS.md) |

## Verdict

In a same-session Criterion run on an Apple A18 Pro with rustc 1.98.0, noyalib parsed the five fixtures 1.45x to 2.84x faster than serde_yaml_ng and 2.55x to 3.26x faster than serde-saphyr 1.2.0, and an earlier tuned-build table shows serialization 3.00x to 4.34x faster than serde_yaml_ng. The lead over yaml-rust2 is narrower on the three simpler fixtures (1.21x to 1.64x). The serde-saphyr result runs against the catalog's serde-saphyr entry, which measured it 1.4x to 1.5x faster than serde-yaml, but on 1-50 MiB documents rather than these small fixtures.

**Why tier A:** Public comparison crate in the repository, host CPU and exact rustc version stated, all crates in one Criterion session; first-party, and the serde_yaml_ng arm has since been removed from the bench crate.

## Use it when

- You parse or emit many small-to-medium YAML documents (configs, CI files, manifests) through serde
- You need comment-preserving edits as well as serde binding

## Skip it when

- You need a mature 1.0 API: the crate is at 0.0.x
- Your documents are tens of megabytes; these fixtures are small

## How it is fast

Scalars borrow from the input (a zero-copy AST), a streaming deserializer can skip the Value tree, integers are parsed with SWAR, delimiter searches use memchr, and mapping keys use FxHash.

## What it costs

- Span tracking and tag preservation add work, which is why yaml-rust2 is close

## Problems with the evidence

- First-party; the serde_yaml_ng and serde_yml figures can no longer be rerun from the current bench crate, which dropped them for advisories
- Fixtures are small (up to a 500-item list); the catalog's serde-saphyr entry measured 1-50 MiB inputs
- Pre-1.0 version (0.0.65)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> Host: Apple A18 Pro. Toolchain: rustc 1.98.0 (88d9e12ae 2026-08-18). Times are criterion medians in the default `bench` profile (no LTO tuning), so they sit above the headline table's tuned numbers; the ratios are what to read.
>
> — [github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfad…](https://github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfaddf5d9e92b044ce0/docs/BENCHMARKS.md)

> | Deserialise simple | 2.15 µs | 5.49 µs | **2.55×** | 3.76 µs (1.75×) | 2.70 µs (1.25×) | 3.73 µs (1.73×) | | Deserialise nested | 13.32 µs | 38.34 µs | **2.88×** | 19.26 µs (1.45×) | 16.13 µs (1.21×) | 21.81 µs (1.64×) | | Deserialise large_list | 1.09 ms | 3.10 ms | **2.84×** | 2.12 ms (1.94×) | 1.79 ms (1.64×) | 2.12 ms (1.94×) | | Deserialise github_actions | 76.72 µs | 250.41 µs | **3.26×** …
>
> — [github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfad…](https://github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfaddf5d9e92b044ce0/docs/BENCHMARKS.md)

> ## Head-to-head with serde-saphyr (2026-09-06)
>
> — [github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfad…](https://github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfaddf5d9e92b044ce0/docs/BENCHMARKS.md)

> Serialize: **3.00×–4.34×** over `serde_yaml_ng`.
>
> — [github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfad…](https://github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfaddf5d9e92b044ce0/docs/BENCHMARKS.md)

> All numbers below were measured on **Apple M4 (aarch64-apple-darwin), Rust 1.95 stable**
>
> — [github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfad…](https://github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfaddf5d9e92b044ce0/docs/BENCHMARKS.md)

> both crates were retired from `benches/comparison.rs`, `serde_yml` in v0.0.6 (RUSTSEC-2025-0068) and `serde_yaml_ng` in v0.0.58
>
> — [github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfad…](https://github.com/sebastienrousseau/noyalib/blob/2b92abc0ea65c7d8fd3abbfaddf5d9e92b044ce0/docs/BENCHMARKS.md)

</details>

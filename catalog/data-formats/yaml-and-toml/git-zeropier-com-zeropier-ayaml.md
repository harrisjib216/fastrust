# ayaml (pure-Rust YAML 1.2.2 parser and Serde layer, against yaml-serde)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [YAML and TOML](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Safe, pure-Rust YAML 1.2.2 library with Serde support that parses to a Value tree 4.2x faster than yaml-serde and streams events 2.9x faster than C libyaml.

| | |
|---|---|
| **Beats** | yaml-serde 0.10.7 (the YAML organization's maintained fork of serde_yaml, libyaml-backed) parsing to its Value type; also yaml-rust2, saphyr and C libyaml |
| **Claimed result** | Geomean over the pinned fixture suite, Intel Skylake-class quad-core @ 2.60 GHz: Value DOM 4.22x faster than yaml-serde (5.06x lower peak heap, 5.3x fewer allocations), 2.93x to 3.26x faster than yaml-rust2 / saphyr, 7.14x faster than serde-saphyr; Tape DOM 7.51x faster than yaml-serde; events 2.91x faster than C libyaml, 4.68x faster than libfyaml; emission 11.14x faster than yaml-serde |
| **Workload** | Parsing seeded, SHA-256-verified fixtures (cluster manifests, OpenAPI specs, CI workflows, lockfiles, anchors and merge keys, Unicode, comment-dense configs, scaling ladders up to 1 MiB) into each library's generic value type, plus event streaming and emission |
| **Metric** | geometric mean of Criterion median times (median of three rounds), peak heap and allocation counts |
| **Hardware** | x86_64 Intel Skylake-class quad-core (8 threads) @ 2.60 GHz, pinned to one core with the performance governor |
| **Toolchain** | rustc 1.97.0, release/bench profile (opt-level 3, no LTO, 16 codegen units); GCC 16.1.1 -O3 for libyaml and libfyaml; ayaml v1.2.0 |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target (forbid(unsafe_code), MSRV 1.88) |
| **Install** | cargo add ayaml |
| **Links** | [repository](https://git.zeropier.com/zeropier/ayaml) · [documentation](https://docs.rs/ayaml) · [benchmark](https://git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf5a5e4a688571c74e/docs/benchmarks.md) |

## Verdict

Across a pinned suite of up to 26 generated YAML fixtures, ayaml's Value DOM parsed 4.22x faster than yaml-serde's (geometric mean) with 5.06x lower peak heap, 2.93-3.26x faster than yaml-rust2 and saphyr, and its event parser ran 2.91x faster than C libyaml. The harness pins a core, records the compiler, flags and versions and checks outputs semantically. These are generic-DOM numbers; typed struct deserialization against yaml-serde is not in the summary table.

**Why tier A:** First-party, but the Criterion harness, the seeded and SHA-256-pinned fixtures, the CPU, rustc and C compiler versions, build flags and three-round aggregation pinned to one core are all published with the release snapshot.

## Use it when

- Replacing serde_yaml or one of its forks in a project that parses a lot of YAML
- You want a safe-Rust YAML parser with spans, comments and DoS limits

## Skip it when

- YAML parsing is a negligible part of your run time
- You rely on serde_yaml-specific behaviour not covered by its migration guide

## How it is fast

A single scanner feeds every API, typed Serde decoding streams straight from parser events instead of building a tree first, the Tape DOM stores nodes in one flat zero-copy array, and the scanner avoids per-node allocation, which is where libyaml-backed yaml-serde spends its time and memory.

## What it costs

- A newer, single-vendor project compared with the serde_yaml lineage

## Problems with the evidence

- Fixtures are generated, though modelled on real config shapes
- Summary ratios are for generic Value trees and events; typed struct decoding against yaml-serde isn't in the summary table
- Single machine; build uses 16 codegen units and no LTO for every Rust library

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | Generic `Value` DOM vs Rust & C++ DOMs | **2.93x to 3.26x** faster than `yaml-rust2` / `saphyr`, **4.22x** faster than `yaml-serde` (**5.06x** lower peak heap, **5.3x** fewer allocs), **7.14x** faster than `serde-saphyr` (`serde_json::Value`), **2.57x** faster than C++ `fkYAML`, **1.37x** faster than `astral-yaml` `Value` at **4.19x** lower peak heap |
>
> — [git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf…](https://git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf5a5e4a688571c74e/README.md)

> | Flat-array zero-copy `Tape` DOM | **1.78x** faster than `ayaml::Value` (**1.93x** lower peak heap, **179x** fewer allocs); **7.51x** faster and **10.00x** lower peak heap than `yaml-serde`;
>
> — [git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf…](https://git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf5a5e4a688571c74e/README.md)

> | Streaming pull events (`parse_events`) | **2.91x** faster than C `libyaml` (**9.57x** lower peak heap), **4.68x** faster than C `libfyaml`;
>
> — [git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf…](https://git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf5a5e4a688571c74e/README.md)

> (**11.14x** geomean faster than `yaml-serde`, **4.46x** faster than C++ `fkYAML`)
>
> — [git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf…](https://git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf5a5e4a688571c74e/README.md)

> independent rounds pinned to CPU core `2` with the `performance` governor on   dedicated `x86_64` hardware (`x86_64 Intel Skylake-class quad-core (8 threads) @ 2.60 GHz`).
>
> — [git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf…](https://git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf5a5e4a688571c74e/docs/benchmarks.md)

> - **Rust build flags & compilers:** `release / bench (opt-level=3, lto=false, codegen-units=16, default target-cpu)`, compiled with   `rustc 1.97.0 (2d8144b78 2026-07-07)` and `cc (GCC) 16.1.1 20260625`.
>
> — [git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf…](https://git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf5a5e4a688571c74e/docs/benchmarks.md)

> `yaml-rust2 0.13.0`, `yaml-serde 0.10.7`.
>
> — [git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf…](https://git.zeropier.com/zeropier/ayaml/raw/commit/b59edab77dd67659b885cdaf5a5e4a688571c74e/docs/benchmarks.md)

> serde_yaml maintained by The YAML Organization
>
> — [crates.io/api/v1/crates/yaml-serde](https://crates.io/api/v1/crates/yaml-serde)

</details>

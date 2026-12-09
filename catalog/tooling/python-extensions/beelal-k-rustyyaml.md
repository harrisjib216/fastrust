# RustyYAML (Rust YAML loader for Python on serde_yaml, against PyYAML)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, serde_yaml)` · `MIT OR Apache-2.0` · 🟢 active

> Rust (serde_yaml) YAML loader for Python with a PyYAML-like API: about 30x faster than PyYAML's default pure-Python loader but roughly 2.5-4.5x faster than PyYAML's own LibYAML loader.

| | |
|---|---|
| **Beats** | PyYAML's yaml.safe_load (pure-Python SafeLoader, the default call) and PyYAML with LibYAML (CSafeLoader) |
| **Claimed result** | Apple M2, Python 3.11, a Kubernetes manifest parsed 5000 times: PyYAML pure Python 12.3s, PyYAML with LibYAML 1.8s (6.8x), RustyYAML 0.4s (30x; 4.5x over LibYAML, derived from page data). Batch loading 100 files 0.8s vs 0.2s (4x), 1000 files 8.2s vs 1.1s (7.5x). Benchmark README sample results vs PyYAML-C: ~3x (1 key), ~2.5x (small and medium configs), ~3x (large), ~4x (XL), ~7x (100-document batch, parallel) |
| **Workload** | Loading a Kubernetes manifest repeatedly; config files from 1 key to 5000+ lines; batches of 100 and 1000 files |
| **Metric** | total and per-document load time (lower is better) |
| **Hardware** | Apple M2 |
| **Toolchain** | Python 3.11; PyO3 0.22 (abi3), serde_yaml 0.9 |
| **Last commit** | 2026-02-04 |
| **Platforms** | CPython 3.9+ abi3 wheels |
| **Install** | pip install rustyyaml |
| **Links** | [repository](https://github.com/beelal-k/rustyyaml) · [documentation](https://rustyyaml.readthedocs.io) · [benchmark](https://github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b6acc37c0/README.md) |

## Verdict

The 10-100x headline is against PyYAML's pure-Python loader; against PyYAML's own C loader (CSafeLoader, in PyYAML's standard wheels) the README's table shows 4.5x (0.4 s vs 1.8 s) and the benchmark README's sample results about 2.5-4x. The tables are rounded and approximate, and the loader uses serde_yaml 0.9 (a YAML 1.2 parser, deprecated upstream) whose results differ from PyYAML's YAML 1.1 rules on some scalars.

**Why tier C:** First-party; benchmark scripts are in the repository and the README names an Apple M2 with Python 3.11, but the published figures are rounded ('~') sample results rather than recorded runs.

## Use it when

- You load many YAML documents with yaml.safe_load and can accept YAML 1.2 semantics

## Skip it when

- Passing Loader=yaml.CSafeLoader to PyYAML is enough; it closes most of the gap without a new dependency
- Your YAML relies on YAML 1.1 behaviour (yes/no/on/off booleans, sexagesimal numbers) or custom tags

## How it is fast

serde_yaml parses the document into Rust values that are converted to Python dicts and lists in one pass, avoiding PyYAML's pure-Python scanner, parser, composer and constructor stages; safe_load_many parses multiple documents in parallel.

## What it costs

- YAML 1.2 parsing via serde_yaml rather than PyYAML's YAML 1.1
- Compiled wheel

## Problems with the evidence

- The headline compares against PyYAML's pure-Python loader; PyYAML's C loader is the fair baseline
- Benchmark tables are rounded sample results ('Here's what to expect'), not recorded runs
- serde_yaml is deprecated upstream
- The 7.5x batch figure uses parallel loading

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - ⚡ **10-100x faster** than pure Python PyYAML
>
> — [github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b…](https://github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b6acc37c0/README.md)

> Tested on Apple M2, Python 3.11, parsing a Kubernetes manifest 5000 times:
>
> — [github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b…](https://github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b6acc37c0/README.md)

> | PyYAML (pure Python) | 12.3s | 1x (baseline) | | PyYAML (with LibYAML) | 1.8s | 6.8x | | **RustyYAML** | **0.4s** | **30x** |
>
> — [github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b…](https://github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b6acc37c0/README.md)

> | 100 files | 0.8s | 0.2s | 4x | | 1000 files | 8.2s | 1.1s | 7.5x |
>
> — [github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b…](https://github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b6acc37c0/README.md)

> Results vary by hardware. Here's what to expect on a modern system:
>
> — [github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b…](https://github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b6acc37c0/benchmarks/README.md)

> | Minimal (1 key) | ~5μs | ~50μs | ~15μs | ~3x | | Small config | ~15μs | ~150μs | ~40μs | ~2.5x | | Medium config | ~100μs | ~1ms | ~250μs | ~2.5x | | Large config | ~500μs | ~5ms | ~1.5ms | ~3x | | XL config | ~2ms | ~25ms | ~8ms | ~4x | | Batch (100 docs) | ~200μs | ~5ms | ~1.5ms | ~7x* |
>
> — [github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b…](https://github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b6acc37c0/benchmarks/README.md)

> - **PyYAML (C Extension)**: `yaml.load(Loader=CSafeLoader)` with libyaml
>
> — [github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b…](https://github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b6acc37c0/benchmarks/README.md)

> serde_yaml = "0.9"
>
> — [github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b…](https://github.com/beelal-k/rustyyaml/blob/b854619f4829041bd4e0e2cd75d6ee3b6acc37c0/Cargo.toml)

</details>

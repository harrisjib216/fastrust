# serde-saphyr (serde YAML deserializer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [YAML and TOML](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust serde YAML deserializer, 1.4x-1.5x faster than the deprecated serde_yaml on one generated document in its author's benchmark.

| | |
|---|---|
| **Beats** | serde_yaml 0.9.34+deprecated (libyaml translated to Rust) deserializing into typed structs |
| **Claimed result** | Median time, serde-saphyr (budget=none) vs serde-yaml: 1MiB 11.110 vs 15.753 ms (1.418x); 5MiB 56.975 vs 84.381 ms (1.481x); 10MiB 115.486 vs 171.786 ms (1.487x); 25MiB 290.844 vs 449.994 ms (1.547x); 50MiB 583.486 vs 902.112 ms (1.546x). With the budget pre-check on (budget=max), 10MiB 116.697 ms; serde-yml 167.351 ms and serde-yaml (norway) 163.140 ms at 10MiB |
| **Workload** | Deserialize one generated YAML document (a defaults block with anchors, then a list of items that reference it through aliases, each with a description and 20 notes) into typed serde structs, at 1, 5, 10, 25 and 50 MiB; criterion with 64 samples, 30 s warm-up and 600 s measurement per case. |
| **Metric** | time |
| **Hardware** | Intel Core i7-8700K @ 3.70 GHz (6 cores / 12 threads), 64 GB DDR4-3000, CPU governor powersave |
| **OS** | Ubuntu 22.04.5 LTS, Linux 5.15.0-156-generic |
| **Toolchain** | rustc 1.90.0 (1159e78c4 2025-09-14) per the environment table; cargo bench defaults (release, no LTO) |
| **Measured** | 2026-01-24 |
| **Last commit** | 2026-12-06 |
| **Platforms** | portable; builds for wasm32-unknown-unknown and wasm32-wasip1 |
| **Install** | cargo add serde-saphyr |
| **Links** | [repository](https://github.com/bourumir-wyngs/serde-saphyr) · [documentation](https://docs.rs/serde-saphyr) · [benchmark](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md) |

## Verdict

Its author's criterion run has serde-saphyr deserializing a generated document 1.4x to 1.5x faster than serde_yaml at every size from 1 MiB to 50 MiB, ahead of serde_yml and serde_norway too. But that is one synthetic document shape, measured on serde-saphyr 0.0.16 before it switched to the granit-parser fork and went to 3.0, and the author has since removed the comparison from the README because it would need re-running on every release.

**Why tier A:** Public benchmark repository with code, Cargo.lock, CPU, OS and rustc stated; first-party, and the environment table was written for an earlier run than the published numbers.

## Use it when

- You are moving off the deprecated serde_yaml and deserialize into typed structs
- You parse untrusted YAML: the budget pre-check limits alias expansion and document size, and costs about 1% in this benchmark
- You want merge keys, nested enums and duplicate-key rejection handled during deserialization

## Skip it when

- You need a YAML value tree to edit and write back; serde-saphyr is built to deserialize into your own types
- You rely on serde_yaml's exact behaviour: it rejects duplicate keys by default and treats plain null forms differently for String fields

## How it is fast

It feeds parser events straight into serde's visitors, so there is no intermediate tree of YAML values, and it can borrow &str fields from the input. The parser is a pure-Rust YAML 1.2 implementation (saphyr-parser when measured, now its fork granit-parser) rather than serde_yaml's mechanical Rust translation of libyaml.

## What it costs

- Stricter than serde_yaml by default (duplicate keys rejected, schema-driven scalar typing), so some documents that serde_yaml accepted need options or quoting
- Young crate with fast-moving major versions (0.0.x to 3.0 within about 14 months)

## Problems with the evidence

- One synthetic document shape (repeated items with anchors and aliases); no real-world corpus such as Kubernetes manifests or CI configs
- Measured on serde-saphyr 0.0.16 (git master, January 2026) on saphyr-parser 0.0.6; the crate now uses granit-parser and is at 3.0.0, with no newer published numbers
- The serde-saphyr author removed the benchmark section from the README in July 2026, saying it needs re-benchmarking on every release of the tested packages
- The benchmark README's environment table lists serde-saphyr 0.0.4 and dates from an October 2025 run; the January 2026 numbers came from the lockfile shown, so the rustc version is not certain
- CPU governor set to powersave; first-party benchmark, no independent run

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> | 1 | serde-saphyr (budget=none) | 11.110 | 11.103 | 11.120 | 1.000x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | 4 | serde-yaml | 15.753 | 15.745 | 15.763 | 1.418x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | 1 | serde-saphyr (budget=none) | 56.975 | 56.953 | 57.015 | 1.000x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | 5 | serde-yaml | 84.381 | 84.315 | 84.453 | 1.481x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | 1 | serde-saphyr (budget=none) | 115.486 | 115.449 | 115.569 | 1.000x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | 2 | serde-saphyr (budget=max) | 116.697 | 116.650 | 116.798 | 1.010x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | 3 | serde-yaml (norway) | 163.140 | 163.084 | 163.304 | 1.413x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | 4 | serde-yml | 167.351 | 167.306 | 167.415 | 1.449x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | 5 | serde-yaml | 171.786 | 171.705 | 171.866 | 1.487x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | 1 | serde-saphyr (budget=none) | 290.844 | 290.711 | 291.084 | 1.000x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | 5 | serde-yaml | 449.994 | 449.707 | 450.705 | 1.547x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | 1 | serde-saphyr (budget=none) | 583.486 | 583.228 | 583.915 | 1.000x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | 5 | serde-yaml | 902.112 | 901.408 | 902.953 | 1.546x |
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/figures/yaml_parse/summary.md)

> | **CPU** | Intel® Core™ i7-8700K @ 3.70 GHz (6 cores / 12 threads)
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/README.md)

> | **Rust Toolchain** | rustc 1.90.0 (1159e78c4 2025-09-14)
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/README.md)

> | **CPU Governor** | powersave
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f5…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/2f209db1b68f59156e150ac255c7ebc6e5e6531f/README.md)

> name = "serde-saphyr" version = "0.0.16"
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/9d368f7237e60…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/9d368f7237e60ef1cb273b177b2d26bace144d5e/Cargo.lock)

> name = "serde_yaml" version = "0.9.34+deprecated"
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/9d368f7237e60…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/9d368f7237e60ef1cb273b177b2d26bace144d5e/Cargo.lock)

> group.measurement_time(Duration::from_secs(600));
>
> — [github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/9d368f7237e60…](https://github.com/bourumir-wyngs/serde-saphyr-benchmark/blob/9d368f7237e60ef1cb273b177b2d26bace144d5e/benches/compare_yaml.rs)

> As you can see, serde-saphyr outperforms the others, even with the budget check enabled.
>
> — [github.com/bourumir-wyngs/serde-saphyr/blob/9a727e3e74362aa611574b1…](https://github.com/bourumir-wyngs/serde-saphyr/blob/9a727e3e74362aa611574b12a464abaec4a1465b/README.md)

> The crate deserializes YAML *directly into your Rust types* without constructing an intermediate tree of “abstract values.”
>
> — [github.com/bourumir-wyngs/serde-saphyr/blob/9c7d4cb6aab1b57aa976986…](https://github.com/bourumir-wyngs/serde-saphyr/blob/9c7d4cb6aab1b57aa976986a851f9de71930a612/README.md)

</details>

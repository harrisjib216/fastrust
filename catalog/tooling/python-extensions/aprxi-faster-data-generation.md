# faster-data-generation (fake-data generator examples: Rust fake crate vs Python Faker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (compared with a Python script)` · `MIT` · 🟡 stale

> Example Rust fake-data generator that claims 100-150x over Python Faker, without publishing a single timing.

| | |
|---|---|
| **Beats** | Python Faker generating the same rows and columns in a plain Python script (version not stated) |
| **Claimed result** | README: 100-150x gain for a typical dataset/configuration in v1 (title: 100x faster); no timings published |
| **Workload** | Generating 10,000 rows of fake records (ids, first and last names, emails, company names, phone numbers) row-wise and column-wise; v2 adds rayon threading and Parquet export through Polars. |
| **Metric** | time |
| **Toolchain** | cargo build --release with opt-level = 3; fake 2.9 |
| **Measured** | 2024-01 |
| **Last commit** | 2024-01-24 |
| **Platforms** | Any platform with Rust and Python; Dockerfile provided |
| **Install** | Clone and run cargo build --release in examples/rsfake-v1 or rsfake-v2 |
| **Links** | [repository](https://github.com/aprxi/faster-data-generation) · [benchmark](https://github.com/aprxi/faster-data-generation/blob/1962cb098eb813bfdee3032a2684b4362d06ebc5/README.md) |

## Verdict

The repository's title claims 100x and the README '100-150x gain for a typical dataset', but no timings, dataset sizes, hardware or versions are published; the Python side ships benchmark functions whose results are never shown. It is a pair of example programs (a Rust binary using the fake crate and a Python script using Faker), not a library, and has not changed since January 2024. A large gap over pure-Python Faker is plausible, but the stated range is unsupported.

**Why tier D:** Directional first-party claim: code to reproduce is public, but no measured numbers, machine or versions are given.

## Use it when

- As a starting point for generating large synthetic datasets with the Rust fake crate

## Skip it when

- You need Faker's locales and providers from Python code, or a maintained tool

## How it is fast

The Rust fake crate generates values in compiled code with no per-row interpreter overhead, and v2 spreads generation across threads with rayon and writes Parquet through Polars.

## What it costs

- Schemas must be expressed in Rust or the v2 JSON schema instead of Faker's Python API

## Problems with the evidence

- No published measurements behind the 100-150x range
- Example scripts, not a packaged library
- The author notes v2's rayon threading does not saturate the cores

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> # Generating data 100x faster with Rust
>
> — [github.com/aprxi/faster-data-generation/blob/1962cb098eb813bfdee303…](https://github.com/aprxi/faster-data-generation/blob/1962cb098eb813bfdee3032a2684b4362d06ebc5/README.md)

> Example scripts to demonstrate the ability of Rust to accelerate data generation. Performance improvement can vary, initial measurements currently show 100-150x gain for a typical dataset/ configuration in v1.
>
> — [github.com/aprxi/faster-data-generation/blob/1962cb098eb813bfdee303…](https://github.com/aprxi/faster-data-generation/blob/1962cb098eb813bfdee3032a2684b4362d06ebc5/README.md)

> Performance with Rayon threading is still something I am exploring, when scaling up it does not saturate all the cores perfectly.
>
> — [github.com/aprxi/faster-data-generation/blob/1962cb098eb813bfdee303…](https://github.com/aprxi/faster-data-generation/blob/1962cb098eb813bfdee3032a2684b4362d06ebc5/README.md)

> # v1 requires faker pip install faker
>
> — [github.com/aprxi/faster-data-generation/blob/1962cb098eb813bfdee303…](https://github.com/aprxi/faster-data-generation/blob/1962cb098eb813bfdee3032a2684b4362d06ebc5/README.md)

> # benchmark row (average over 10 runs)
>
> — [github.com/aprxi/faster-data-generation/blob/1962cb098eb813bfdee303…](https://github.com/aprxi/faster-data-generation/blob/1962cb098eb813bfdee3032a2684b4362d06ebc5/README.md)

</details>

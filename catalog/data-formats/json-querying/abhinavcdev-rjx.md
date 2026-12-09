# rjx (jq-like JSON processor, against jq)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON querying (jq filters and JSONPath)](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> Small jq-like JSON query tool whose '4-7x faster than jq' rests on unpublished runs over a 21 KB file.

| | |
|---|---|
| **Beats** | jq (version not stated) |
| **Claimed result** | Simple property access 4-7x faster; nested property access 4-5x; array indexing 5-7x; array iteration 4-5x; object operations 4-6x |
| **Workload** | jq-style filters (.version, .resources[0].type, .resources[] \| select(...)) over a sample Terraform state file |
| **Metric** | wall time per process (hyperfine) |
| **Last commit** | 2025-10-04 |
| **Platforms** | Any platform Rust targets |
| **Install** | cargo install rjx |
| **Links** | [repository](https://github.com/abhinavcdev/rjx) · [documentation](https://docs.rs/rjx) · [benchmark](https://github.com/abhinavcdev/rjx/blob/26886316c2381f8ee2516b6b3e0a78d0019d82eb/README.md) |

## Verdict

The README gives only speedup ranges (4-7x) with no times, jq version, machine or run data, and its benchmark script queries a single bundled terraform.tfstate (21 KB in the repository), where both tools' runs are dominated by process startup. Nothing measures the 'large JSON files' the README says benefit most, and rjx implements only a subset of jq's language.

**Why tier D:** First-party ranges only; the hyperfine script is public but no output, versions or hardware are published.

## Skip it when

- You need jq's full language, or numbers for large inputs: none are published

## How it is fast

A native binary with a direct evaluator for a subset of jq's syntax; on tiny inputs the difference is mostly process startup.

## What it costs

- Subset of jq's filter language

## Problems with the evidence

- No timings, versions or hardware
- Only input is a ~21 KB file

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | Simple property access | 4-7x faster | | Nested property access | 4-5x faster | | Array indexing | 5-7x faster | | Array iteration | 4-5x faster | | Object operations | 4-6x faster |
>
> — [github.com/abhinavcdev/rjx/blob/26886316c2381f8ee2516b6b3e0a78d0019…](https://github.com/abhinavcdev/rjx/blob/26886316c2381f8ee2516b6b3e0a78d0019d82eb/README.md)

> These improvements are particularly noticeable when processing large JSON files like Terraform state files or API responses.
>
> — [github.com/abhinavcdev/rjx/blob/26886316c2381f8ee2516b6b3e0a78d0019…](https://github.com/abhinavcdev/rjx/blob/26886316c2381f8ee2516b6b3e0a78d0019d82eb/README.md)

> TF_STATE="terraform.tfstate"
>
> — [github.com/abhinavcdev/rjx/blob/26886316c2381f8ee2516b6b3e0a78d0019…](https://github.com/abhinavcdev/rjx/blob/26886316c2381f8ee2516b6b3e0a78d0019d82eb/benches/sample-benchmarks/run_benchmarks.sh)

> Compares RJX performance against jq using hyperfine
>
> — [github.com/abhinavcdev/rjx/blob/26886316c2381f8ee2516b6b3e0a78d0019…](https://github.com/abhinavcdev/rjx/blob/26886316c2381f8ee2516b6b3e0a78d0019d82eb/benches/sample-benchmarks/run_benchmarks.sh)

</details>

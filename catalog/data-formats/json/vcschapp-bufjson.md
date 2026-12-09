# bufjson (streaming, low-allocation JSON pull parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Zero-copy streaming JSON tokenizer and parser that reports about 1.35x serde_json's parse throughput, without building values or mapping into types.

| | |
|---|---|
| **Beats** | serde_json 1.x parsing (the bench arm deserializes into serde::de::IgnoredAny) |
| **Claimed result** | About 1.35X more throughput than serde_json on general-purpose single-threaded parsing; simd-json is about 1.74X faster than bufjson and 2.35X faster than serde_json on pure parsing. bufjson's own throughput: FixedAnalyzer 1.26 GiB/s (1.18 GiB/s fetching content), Parser + FixedAnalyzer 1.1 GiB/s (950 MiB/s), ReadAnalyzer 1.0 GiB/s (810 MiB/s) |
| **Workload** | Tokenizing/parsing standard JSON benchmark files (canada, citm_catalog, twitter, github_events, mesh and others) held in memory, with and without fetching token content |
| **Metric** | Throughput (GiB/s, MiB/s) and throughput ratio |
| **Hardware** | Intel Core i7 1.8 GHz, four physical cores (README throughput table) |
| **OS** | Ubuntu 22 |
| **Toolchain** | criterion (cargo bench --bench throughput); rustc version not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Any Rust target; no_std (with alloc); runtime-dispatched SIMD via the wide crate |
| **Install** | cargo add bufjson |
| **Links** | [repository](https://github.com/vcschapp/bufjson) · [documentation](https://docs.rs/bufjson) · [benchmark](https://github.com/vcschapp/bufjson/blob/6e3eeeae93d0a971e6d44186ee25deed36a985af/COMPARE.md) |

## Verdict

The claim is modest and hedged: about 1.35x the throughput of serde_json on single-threaded parsing, with the author noting serde_json does more work (allocating strings, unescaping, converting numbers) and that simd-json is faster still. The criterion harness with a serde_json arm is in the repository, but only the summary ratio is published, not per-input results.

**Why tier C:** First-party; public criterion benchmark (benches/throughput.rs) with standard JSON corpora, and the README's own throughput table names the machine, but the serde_json ratio comes as a single summary figure without hardware, rustc version or per-file numbers.

## Use it when

- You scan, validate, filter or redact large or streaming JSON without needing it as Rust types
- You parse JSON in a highly concurrent server where allocator pressure matters, or need exact token positions and lossless re-serialization

## Skip it when

- You want to deserialize into structs or a Value tree: it has no serde integration
- Raw parse throughput over a whole in-memory buffer is all that matters: simd-json was about 1.74x faster

## How it is fast

It is a pull lexer over borrowed buffers or zero-copy Bytes: tokens are located but their content is not copied, unescaped or converted to numbers unless the caller asks, so a scan does near-zero allocation; SIMD (via the wide crate) speeds up the lexer.

## What it costs

- A lower-level pull API: you write the code that turns tokens into your data
- No serialization or writing support

## Problems with the evidence

- Only a summary ratio against serde_json is published, with no per-file figures or machine for that comparison
- The author notes which library is faster depends on the application, since serde_json does work bufjson defers

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> On the parsing performance side, `bufjson` provides about 1.35X more throughput than `serde_json` on general-purpose, single-threaded, JSON parsing. The `bufjson` advantage grows in highly concurrent multi-tenant contexts like web servers, because allocators are inherently contended resources and `bufjson` can be used with zero or near-zero allocation. More subtly, `bufjson` can be used without cr…
>
> — [github.com/vcschapp/bufjson/blob/6e3eeeae93d0a971e6d44186ee25deed36…](https://github.com/vcschapp/bufjson/blob/6e3eeeae93d0a971e6d44186ee25deed36a985af/COMPARE.md)

> as it performs about 1.74X faster than `bufjson` and 2.35X faster than `serde_json` on eligible pure-parsing use cases.  (When `simd-json` is used to build an in-memory tree, which `bufjson` does not do, `bufjson` is 1.14X faster, though this comparison is admittedly apples-to-oranges.)
>
> — [github.com/vcschapp/bufjson/blob/6e3eeeae93d0a971e6d44186ee25deed36…](https://github.com/vcschapp/bufjson/blob/6e3eeeae93d0a971e6d44186ee25deed36a985af/COMPARE.md)

> | `FixedAnalyzer`            | Never                | 1.26 GiB/s | | `FixedAnalyzer`            | Always               | 1.18 GiB/s | | `Parser` + `FixedAnalyzer` | Never                | 1.1 GiB/s  | | `Parser` + `FixedAnalyzer` | Always               | 950 MiB/s  | | `PipeAnalyzer`             | Never                | 1.1 GiB/s  | | `PipeAnalyzer`             | Always               | 830 MiB/s  …
>
> — [github.com/vcschapp/bufjson/blob/6e3eeeae93d0a971e6d44186ee25deed36…](https://github.com/vcschapp/bufjson/blob/6e3eeeae93d0a971e6d44186ee25deed36a985af/README.md)

> 1 Running on Ubuntu 22 with an Intel Core i7 1.8 GHz with four physical cores.
>
> — [github.com/vcschapp/bufjson/blob/6e3eeeae93d0a971e6d44186ee25deed36…](https://github.com/vcschapp/bufjson/blob/6e3eeeae93d0a971e6d44186ee25deed36a985af/README.md)

> black_box(serde_json::from_slice::<serde::de::IgnoredAny>(d.as_ref()).unwrap());
>
> — [github.com/vcschapp/bufjson/blob/6e3eeeae93d0a971e6d44186ee25deed36…](https://github.com/vcschapp/bufjson/blob/6e3eeeae93d0a971e6d44186ee25deed36a985af/benches/throughput.rs)

</details>

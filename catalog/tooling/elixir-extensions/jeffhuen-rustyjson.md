# RustyJson (Rust NIF JSON encoder/decoder for Elixir, against Jason)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust NIF (Rustler) with an Elixir API` · `MIT` · 🟢 active

> Jason-compatible JSON for Elixir with a Rust NIF core: about 5-6x faster encoding and 2.5-3.5x faster decoding of large payloads than Jason on an M1 Pro, untested against OTP's :json.

| | |
|---|---|
| **Beats** | Jason (pure Elixir), the long-standing default JSON library for Elixir and Phoenix; Elixir 1.18+ also ships a built-in JSON module on OTP 27's :json, which the published tables do not include |
| **Claimed result** | Apple M1 Pro, Elixir 1.19.4, OTP 28.2, against Jason. Encoding the settlement reports: 10.87 MB 24 ms vs 131 ms (5.5x), 9.79 MB 21 vs 124 ms (5.9x), 9.38 MB 21 vs 104 ms (5.0x); canada.json 6 ms vs 18 ms (3x), twitter.json 1.2 ms vs 3.5 ms (2.9x). Decoding: 10.87 MB 61 ms vs 152 ms (2.5x), 9.79 MB 55 vs 134 ms (2.4x), canada.json 8 ms vs 29 ms (3.5x). Decode+encode roundtrip: canada 14 vs 48 ms (3.4x), citm_catalog 6 vs 14 ms (2.5x), twitter 4 vs 9 ms (2.3x). Encode memory for 10 MB: ~8 MB vs ~18 MB. No published numbers against OTP's :json |
| **Workload** | Encoding and decoding three 9-11 MB Amazon SP-API settlement-report JSON files (not public) and the nativejson-benchmark files canada.json, citm_catalog.json and twitter.json, with Benchee |
| **Metric** | time per operation (lower is better); BEAM memory delta for the memory column |
| **Hardware** | Apple M1 Pro (10 cores, 16 GB) |
| **OS** | macOS |
| **Toolchain** | Elixir 1.19.4, Erlang/OTP 28.2; Rust NIF built with Rustler 0.38 on nightly-2026-07-27 (portable_simd) |
| **Last commit** | 2026-08-25 |
| **Platforms** | Erlang/OTP with Elixir 1.12+; precompiled NIFs for common targets, source builds need nightly Rust |
| **Install** | {:rustyjson, "~> 0.4"} in mix.exs; config :phoenix, :json_library, RustyJson |
| **Links** | [repository](https://github.com/jeffhuen/rustyjson) · [documentation](https://hexdocs.pm/rustyjson) · [benchmark](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/docs/BENCHMARKS.md) |

## Verdict

Against Jason the gains are plausible and consistent across the tables: 5.0-5.9x faster encoding and 2.4-2.5x faster decoding of roughly 10 MB files, 2.3-3.5x on the public nativejson-benchmark files. But the headline files are private Amazon settlement reports, the published results leave out OTP's :json (the built-in default on current Elixir) even though the repository's benchmark script runs it, and the memory method relies on mimalloc, which is no longer bundled by default.

**Why tier C:** First-party; the CPU, OS and Elixir/OTP versions are stated and the benchmark script is in the repository, but the 10 MB files are private, the nativejson-benchmark data is not committed, and no result for the third library the script measures (:json) is published.

## Use it when

- Profiling shows JSON encoding or decoding of multi-megabyte payloads (exports, ingestion, large API responses) on the hot path
- You use Jason today and want a mostly drop-in swap (module name change)

## Skip it when

- Your payloads are small; the gains shrink with payload size
- You rely on keys: :atoms decoding, which RustyJson removed
- A native dependency is unwelcome, or OTP's :json already meets your latency needs (it was not benchmarked here)

## How it is fast

The NIF walks BEAM terms and writes JSON bytes directly (and parses JSON straight into BEAM terms) without an intermediate Rust value tree or serde, using portable SIMD for string scanning and escaping. Work moves off the BEAM, so the encode of a 10 MB file costs 404 reductions instead of 11.6 million; large decodes run on a dirty scheduler.

## What it costs

- A NIF: a crash in native code takes down the VM, and large uncompressed encodes block a normal scheduler unless scheduler: :dirty is passed
- Source builds need a pinned nightly Rust toolchain
- Stricter than Jason: unknown options raise, decoded keys stay strings

## Problems with the evidence

- The 5.5x headline uses private Amazon settlement reports
- bench/stress_bench.exs also measures :json (OTP), but no :json numbers are published
- The memory explanation says Rust allocations go through mimalloc; Cargo.toml now bundles no allocator by default, so the published memory figures may not describe the current build
- Several results are labelled as measured on 0.3.3; the current release is 0.4.2
- Single machine, first-party

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> On this repository's Apple M1 Pro benchmarks, encoding a roughly 10 MB payload is about 5-6x faster than Jason and uses 2-3x less total memory. Large decodes are about 2.4-3.5x faster.
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/README.md)

> | canada.json (2.1 MB) | 6 ms | 18 ms | **3x faster** | **2-3x less** |
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/README.md)

> | twitter.json (617 KB) | 1.2 ms | 3.5 ms | **2.9x faster** | similar |
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/README.md)

> | canada.json (2.1 MB) | 8 ms | 29 ms | **3.5x faster** |
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/README.md)

> Precompiled binaries cover the supported targets, while source builds require nightly Rust.
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/README.md)

> | CPU | Apple M1 Pro |
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/docs/BENCHMARKS.md)

> | Elixir | 1.19.4 |
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/docs/BENCHMARKS.md)

> | Erlang/OTP | 28.2 |
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/docs/BENCHMARKS.md)

> These are production JSON files from Amazon SP-API settlement reports
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/docs/BENCHMARKS.md)

> | 10.87 MB | 24 ms | 131 ms | **5.5x faster** | **2.7x less** | | 9.79 MB | 21 ms | 124 ms | **5.9x faster** | **2-3x less** | | 9.38 MB | 21 ms | 104 ms | **5.0x faster** | **2-3x less** |
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/docs/BENCHMARKS.md)

> | 10.87 MB | 61 ms | 152 ms | **2.5x faster** | similar | | 9.79 MB | 55 ms | 134 ms | **2.4x faster** | similar |
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/docs/BENCHMARKS.md)

> | canada.json | 14 ms | 48 ms | **3.4x faster** | | citm_catalog.json | 6 ms | 14 ms | **2.5x faster** | | twitter.json | 4 ms | 9 ms | **2.3x faster** |
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/docs/BENCHMARKS.md)

> | 10.87 MB encode | 404 | 11,570,847 | **28,641x fewer** |
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/docs/BENCHMARKS.md)

> | **Total** | **~8 MB** | **~18 MB** |
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/docs/BENCHMARKS.md)

> RustyJson allocates memory in **Rust via mimalloc**, completely invisible to BEAM tracking.
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/docs/BENCHMARKS.md)

> # No allocator is bundled by default.
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/native/rustyjson/Cargo.toml)

> channel = "nightly-2026-07-27"
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/native/rustyjson/rust-toolchain.toml)

> # Stress Benchmark: RustyJson vs Jason vs :json (OTP)
>
> — [github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818c…](https://github.com/jeffhuen/rustyjson/blob/12574488a14d360dc2ec5972d9e4818cadbfdeca/bench/stress_bench.exs)

</details>

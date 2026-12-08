# json-escape-simd

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT (the shared escape-simd kernels are MIT AND Apache-2.0)` · 🟢 active

> sonic-rs's SIMD JSON string escaper as a standalone crate: 1.5-2.8x faster than serde_json::to_string on a &str on three of four tested machines.

| | |
|---|---|
| **Beats** | serde_json::to_string on a &str (serde_json 1.x), with sonic-rs, v_jsonescape 0.7 and json-escape 0.3 also measured |
| **Claimed result** | Median time to escape a set of strings, json-escape-simd vs serde_json. x86_64 ubuntu-latest (AVX2): short strings 56.23 ns vs 111.65 ns (1.99×), RxJS sources 246.84 µs vs 649.19 µs (2.63×), AFFiNE fixtures 9.1461 ms vs 21.240 ms (2.32×). aarch64 ubuntu-24.04-arm: 65.42 ns vs 110.73 ns (1.69×), 283.40 µs vs 567.23 µs (2.00×), 10.46 ms vs 18.01 ms (1.72×). macOS Apple M1: 113.16 ns vs 128.52 ns (1.14×), 395.41 µs vs 720.05 µs, 12.60 ms vs 23.33 ms. Apple M3 Max: 90.58 ns vs 139.23 ns (1.54×), 196.07 µs vs 553.08 µs (2.82×), 10.36 ms vs 19.00 ms (1.83×). sonic-rs on the same rows: 261.87 µs and 9.3410 ms on x86_64, 202.21 ns on short strings. M1 ratios 1.8x and 1.9x (ratios derived from page data) |
| **Workload** | Criterion; each iteration escapes every string in a set into a new quoted JSON String: four short strings (ASCII, an emoji, mixed CJK with a newline), the RxJS 7 TypeScript sources from node_modules, and the TypeScript/JavaScript sources of AFFiNE v0.24.2 (about 300 iterations per sample). |
| **Metric** | time (criterion median) |
| **Hardware** | GitHub Actions runners: ubuntu-latest x86_64 with AVX2, ubuntu-24.04-arm (aarch64), macos-latest (Apple M1); plus an Apple M3 Max |
| **OS** | Ubuntu (GitHub Actions) and macOS |
| **Toolchain** | Rust stable, version not stated (dtolnay/rust-toolchain@stable in CI, October 2025); RUSTFLAGS=-C target-cpu=native; bench profile lto = true, codegen-units = 1; json-escape-simd 1.1.0 |
| **Measured** | 2025-10-12 |
| **Last commit** | 2026-12-03 |
| **Platforms** | AVX2, SSE2 and optional AVX-512 (feature avx512) on x86_64 chosen at runtime, NEON on aarch64, a portable scalar fallback elsewhere; MSRV 1.85 |
| **Install** | cargo add json-escape-simd |
| **Links** | [repository](https://github.com/napi-rs/escape-simd) · [documentation](https://docs.rs/json-escape-simd) · [benchmark](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md) |

## Verdict

In the project's criterion runs json-escape-simd escaped strings 1.5x to 2.8x faster than serde_json::to_string on x86_64 (AVX2), Linux aarch64 and an Apple M3 Max, for short strings and for whole TypeScript source files alike; the weakest case was short strings on an Apple M1 runner at 1.14x. On large inputs it is level with sonic-rs, whose kernel it copies, so the gain is over serde_json's scalar escaper, not over the fastest Rust JSON library. The numbers are from version 1.1.0 in October 2025, built with target-cpu=native; the crate now picks its kernel at runtime and is at 3.1.

**Why tier C:** First-party criterion benchmarks with the code, payloads and CI workflow in the repository and the runner types named, but no rustc version, a single run per platform and the same authors as the crate.

## Use it when

- You emit JSON strings by hand (code generators, loggers, napi bindings) and serde_json's string escaping shows up in profiles
- You need only string escaping and do not want to pull in sonic-rs

## Skip it when

- You already serialize with sonic-rs: on large inputs it is as fast
- Strings are short and you are on Apple M1-class hardware, where the measured gain was 1.14x
- You serialize whole structures with serde: this escapes one &str and adds the quotes, nothing more

## How it is fast

Stores 16, 32 or 64 bytes at a time straight into the output (speculatively, which is why it needs worst-case scratch space) while comparing the whole vector against the characters that need escaping (quote, backslash, control bytes); only when the bitmask finds one does it write that byte's replacement from an 8-byte-padded lookup table and continue. Clean runs, the common case in source text, are copied at vector width without per-byte branching.

## What it costs

- Uses unsafe SIMD code adapted from sonic-rs (Apache-2.0 notice applies)
- escape allocates a worst-case buffer of 6 times the input length plus 35 bytes up front, and escape_into reserves the same scratch space in the caller's Vec<u8>

## Problems with the evidence

- First-party numbers, one run per runner on shared CI hardware
- Measured on version 1.1.0 with target-cpu=native; releases since then added runtime CPU detection and an AVX-512 kernel, and the README tables have not been rerun
- serde_json::to_string includes the serde Serializer path and its own allocation, so the comparison is of the convenient API rather than serde_json's inner escape loop alone
- v_jsonescape was measured at 0.7, through its Display wrapper and before its aarch64 SIMD backend, so its slow rows say little about v_jsonescape 1.0

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-08</summary>

> JSON implementation is from [sonic-rs](https://github.com/cloudwego/sonic-rs); we only take the string escaping part to avoid the abstraction overhead.
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> Numbers below come from `cargo bench` runs on GitHub Actions hardware. Criterion reports are summarized to make it easier to spot relative performance. "vs fastest" shows how much slower each implementation is compared to the fastest entry in the table (1.00× means fastest).
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> ### GitHub Actions x86_64 (`ubuntu-latest`)  `AVX2` enabled.  **Short string payload (~89M iterations)**  | Implementation        | Median time  | vs fastest | | --------------------- | ------------ | ---------- | | **`escape simd`**     | **56.23 ns** | **1.00×**  | | `escape generic`      | 111.58 ns    | 1.98×      | | `serde_json`          | 111.65 ns    | 1.99×      | | `json-escape`         …
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> **RxJS payload (~10k iterations)**  | Implementation        | Median time   | vs fastest | | --------------------- | ------------- | ---------- | | **`escape simd`**     | **246.84 µs** | **1.00×**  | | `escape sonic`        | 261.87 µs     | 1.06×      | | `escape v_jsonescape` | 531.77 µs     | 2.15×      | | `json-escape`         | 561.93 µs     | 2.28×      | | `escape generic`      | 664.00 µ…
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> **Fixtures payload (~300 iterations)**  | Implementation        | Median time   | vs fastest | | --------------------- | ------------- | ---------- | | **`escape simd`**     | **9.1461 ms** | **1.00×**  | | `escape sonic`        | 9.3410 ms     | 1.02×      | | `json-escape`         | 19.077 ms     | 2.09×      | | `escape v_jsonescape` | 20.015 ms     | 2.19×      | | `serde_json`          | 21.2…
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> ### GitHub Actions aarch64 (`ubuntu-24.04-arm`)  Neon enabled.  **Short string payload (~76M iterations)**  | Implementation        | Median time  | vs fastest | | --------------------- | ------------ | ---------- | | **`escape simd`**     | **65.42 ns** | **1.00×**  | | `escape generic`      | 108.28 ns    | 1.66×      | | `serde_json`          | 110.73 ns    | 1.69×      |
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> **RxJS payload (~10k iterations)**  | Implementation        | Median time   | vs fastest | | --------------------- | ------------- | ---------- | | **`escape simd`**     | **283.40 µs** | **1.00×**  | | `escape sonic`        | 305.34 µs     | 1.08×      | | `json-escape`         | 468.04 µs     | 1.65×      | | `escape generic`      | 548.50 µs     | 1.94×      | | `serde_json`          | 567.23 µ…
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> **Fixtures payload (~300 iterations)**  | Implementation        | Median time  | vs fastest | | --------------------- | ------------- | ---------- | | **`escape simd`**     | **10.46 ms** | **1.00×**  | | `escape sonic`        | 11.18 ms     | 1.07×      | | `json-escape`         | 15.45 ms     | 1.48×      | | `escape generic`      | 17.75 ms     | 1.70×      | | `serde_json`          | 18.01 ms …
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> ### GitHub Actions macOS (`macos-latest`)  > Apple M1 chip  **Short string payload (~45M iterations)**  | Implementation        | Median time   | vs fastest | | --------------------- | ------------- | ---------- | | **`escape simd`**     | **113.16 ns** | **1.00×**  | | `serde_json`          | 128.52 ns     | 1.14×      |
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> **RxJS payload (~10k iterations)**  | Implementation        | Median time   | vs fastest | | --------------------- | ------------- | ---------- | | **`escape sonic`**    | **379.94 µs** | **1.00×**  | | `escape simd`         | 395.41 µs     | 1.04×      | | `json-escape`         | 618.74 µs     | 1.63×      | | `escape generic`      | 690.86 µs     | 1.82×      | | `serde_json`          | 720.05 µ…
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> **AFFiNE sources payload (~300 iterations)**  | Implementation        | Median time  | vs fastest | | --------------------- | ------------ | ---------- | | **`escape simd`**     | **12.60 ms** | **1.00×**  | | `escape sonic`        | 14.04 ms     | 1.11×      | | `json-escape`         | 21.54 ms     | 1.71×      | | `serde_json`          | 23.33 ms     | 1.85×      |
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> ### Apple M3 Max  **Short string benchmark**  | Implementation        | Median time   | vs fastest | | --------------------- | ------------- | ---------- | | **`escape simd`**     | **90.58 ns**  | **1.00×**  | | `serde_json`          | 139.23 ns     | 1.54×      |
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> **RxJS payload (~10k iterations)**  | Implementation        | Median time   | vs fastest | | --------------------- | ------------- | ---------- | | **`escape simd`**     | **196.07 µs** | **1.00×**  | | `escape sonic`        | 196.32 µs     | 1.00×      | | `json-escape`         | 446.94 µs     | 2.28×      | | `escape generic`      | 488.37 µs     | 2.49×      | | `serde_json`          | 553.08 µ…
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> **AFFiNE sources payload (~300 iterations)**  | Implementation        | Median time  | vs fastest | | --------------------- | ------------ | ---------- | | **`escape simd`**     | **10.36 ms** | **1.00×**  | | `escape sonic`        | 10.57 ms     | 1.02×      | | `escape generic`      | 17.61 ms     | 1.70×      | | `json-escape`         | 18.01 ms     | 1.74×      | | `serde_json`          | 19.0…
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/README.md)

> black_box(serde_json::to_string(source).unwrap());
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/crates/json-escape-simd/benches/escape.rs)

> "中文 English 🚀 \n❓ 𝄞".to_string(),
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/crates/json-escape-simd/benches/escape.rs)

> let rxjs_paths = glob_utf8("node_modules/rxjs/src/**/*.ts");
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/crates/json-escape-simd/benches/escape.rs)

> https://github.com/toeverything/AFFiNE/archive/refs/tags/v0.24.2/v0.24.2.tar.gz
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/download-fixtures.js)

> name = "json-escape-simd" version = "1.1.0"
>
> — [github.com/napi-rs/escape-simd/blob/931286ddfd4de4044060caf6e9dd9e5…](https://github.com/napi-rs/escape-simd/blob/931286ddfd4de4044060caf6e9dd9e559db8bbde/Cargo.toml)

> v_jsonescape = "0.7"
>
> — [github.com/napi-rs/escape-simd/blob/931286ddfd4de4044060caf6e9dd9e5…](https://github.com/napi-rs/escape-simd/blob/931286ddfd4de4044060caf6e9dd9e559db8bbde/Cargo.toml)

> [profile.bench] lto = true codegen-units = 1
>
> — [github.com/napi-rs/escape-simd/blob/931286ddfd4de4044060caf6e9dd9e5…](https://github.com/napi-rs/escape-simd/blob/931286ddfd4de4044060caf6e9dd9e559db8bbde/Cargo.toml)

> - name: Run benchmarks         run: cargo bench         env:           RUSTFLAGS: '-C target-cpu=native'
>
> — [github.com/napi-rs/escape-simd/blob/931286ddfd4de4044060caf6e9dd9e5…](https://github.com/napi-rs/escape-simd/blob/931286ddfd4de4044060caf6e9dd9e559db8bbde/.github/workflows/CI.yml)

> uses: dtolnay/rust-toolchain@stable
>
> — [github.com/napi-rs/escape-simd/blob/931286ddfd4de4044060caf6e9dd9e5…](https://github.com/napi-rs/escape-simd/blob/931286ddfd4de4044060caf6e9dd9e559db8bbde/.github/workflows/CI.yml)

> runtime detect simd features
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/crates/json-escape-simd/CHANGELOG.md)

> *(avx512)* working, optimized AVX-512 escape kernel + escape_into overflow fix
>
> — [github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3f…](https://github.com/napi-rs/escape-simd/blob/9dfae6183b56d3f4e135d77d2a06c3fa0c915651/crates/json-escape-simd/CHANGELOG.md)

</details>

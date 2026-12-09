# Torque (sonic-rs JSON NIF for Elixir and Erlang)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (Rustler NIF over a vendored sonic-rs)` · `MIT` · 🟢 active

> A Rustler NIF around sonic-rs that decodes JSON 3-5x faster than OTP json and Jason and encodes 2-6x faster, level with the fastest C NIF on decode.

| | |
|---|---|
| **Beats** | OTP's built-in json module (OTP 27+, which Elixir's JSON wraps) and Jason, the long-standing Elixir default; jiffy and glazer (C NIFs) as other references |
| **Claimed result** | Decode 1.2 KB OpenRTB, arm64: torque 403.3K ips vs otp json 138.8K vs jason 103.8K (glazer 351.5K); x86_64: 183.0K vs 60.1K vs 53.0K. Decode 750 KB Twitter, arm64: 740.9 vs 205.2 vs 143.2 ips; x86_64: 356.5 vs 88.6 vs 70.8. Encode 1.2 KB, arm64: torque encode!/1 2200K ips vs otp json 1120K vs jason encode!/1 370K. Encode 750 KB, arm64: 1514.0 vs 259.1 vs 134.2 ips |
| **Workload** | Benchee runs of decode, encode, parse and field extraction on a 1.2 KB OpenRTB bid request/response and the 750 KB twitter.json |
| **Metric** | iterations per second; memory per call |
| **Hardware** | Apple M1 Pro (arm64); Intel Xeon E5-2630 v3, pinned to one core of a shared server (x86_64) |
| **OS** | macOS; Ubuntu 22.04 container |
| **Toolchain** | OTP 29, Elixir 1.20.3/1.20.2, rustc 1.98.1/1.99.0; PGO builds with -C target-cpu=native; glazer 1.1.5 |
| **Last commit** | 2026-11-19 |
| **Platforms** | Elixir and Erlang; precompiled NIFs for macOS and glibc Linux on aarch64 and x86_64, source build elsewhere |
| **Install** | {:torque, "~> 0.5.6"} in mix.exs |
| **Links** | [repository](https://github.com/lpgauth/torque) · [documentation](https://hexdocs.pm/torque) · [benchmark](https://github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa2026f14/README.md) |

## Verdict

On two machines and two payload sizes Torque decodes about 3-4x faster than OTP json and 4-5x faster than Jason, and encodes 2-6x faster, with far less BEAM memory; the margin over glazer, the fastest C NIF, is only 1.0-1.2x on decode, and both NIFs were built with PGO and target-cpu=native for the tables.

**Why tier A:** First-party, but the benchmark script and PGO build scripts are committed, both machines are described with OTP, Elixir, C compiler and rustc versions, competitor versions are stated, and per-commit results are published.

## Use it when

- JSON-heavy services (ad tech, APIs, event ingestion) where encode/decode shows up in profiles
- You only need a few fields from each document: the parse-and-get API avoids building the whole term

## Skip it when

- You cannot ship NIFs (a crash takes down the VM) or need pure-BEAM code
- Small, occasional payloads where OTP json is already fast enough

## How it is fast

sonic-rs parses with SIMD (AVX2 or NEON) and Torque builds BEAM terms directly from it in one NIF call, rather than walking binaries in Erlang code; the encoder writes into a single binary, which is why it allocates 64-88 bytes per call against kilobytes for json/Jason. Inputs over 20 KB are moved to a dirty scheduler.

## What it costs

- A native NIF dependency instead of pure Elixir/Erlang
- Small encodes run on the normal scheduler unless dirty: true is passed

## Problems with the evidence

- The published numbers are PGO builds with target-cpu=native; the precompiled hex packages are not PGO-tuned to your CPU
- The x86_64 machine is an older Haswell Xeon on a shared server

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Every table below comes from one run of `bench/torque_bench.exs`, against glazer 1.1.5, on each of two machines:  - **arm64**: Apple M1 Pro, macOS, OTP 29, Elixir 1.20.3, Apple clang 21, rustc 1.98.1 - **x86_64**: Intel Xeon E5-2630 v3 (Haswell, 2.4 GHz), Ubuntu 22.04 container pinned to one core of a shared server, OTP 29, Elixir 1.20.2, GCC 13.4, rustc 1.99.0
>
> — [github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa202…](https://github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa2026f14/README.md)

> Both libraries are profile-guided optimised (PGO) builds on both machines: **Torque PGO** (via `scripts/pgo-build.sh`, which builds with `-C target-cpu=native`) and **Glazer PGO** (via
>
> — [github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa202…](https://github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa2026f14/README.md)

> ### Decode (1.2 KB OpenRTB)  **arm64**  | Library | ips | mean | median | p99 | memory | |---|---|---|---|---|---| | **torque** | **403.3K** | **2.48 μs** | **2.38 μs** | **2.79 μs** | 1.56 KB | | **glazer** | 351.5K | 2.85 μs | 2.75 μs | 3.67 μs | 1.56 KB | | **jiffy** | 205.2K | 4.87 μs | 4.54 μs | 8.25 μs | **1.55 KB** | | **otp json** | 138.8K | 7.20 μs | 7.00 μs | 10.71 μs | 7.73 KB | | **jas…
>
> — [github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa202…](https://github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa2026f14/README.md)

> ### Decode (750 KB Twitter)  **arm64**  | Library | ips | mean | median | p99 | memory | |---|---|---|---|---|---| | **torque** | **740.9** | **1.35 ms** | **1.24 ms** | **1.71 ms** | **1.57 KB** | | **glazer** | 611.9 | 1.63 ms | 1.55 ms | 2.06 ms | 1.58 KB | | **jiffy** | 298.1 | 3.35 ms | 3.47 ms | 3.81 ms | 2.30 MB | | **otp json** | 205.2 | 4.87 ms | 4.93 ms | 5.59 ms | 2.48 MB | | **jason** …
>
> — [github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa202…](https://github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa2026f14/README.md)

> | **torque** | `encode!/1` | map, atom keys | 2200K | 0.45 μs | 0.42 μs | 0.50 μs | 88 B |
>
> — [github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa202…](https://github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa2026f14/README.md)

> | **otp json** | `json:encode/1` | map, atom keys | 1120K | 0.89 μs | 0.83 μs | 1.12 μs | 3.84 KB |
>
> — [github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa202…](https://github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa2026f14/README.md)

> | **jason** | `encode!/1` | map, atom keys | 370K | 2.69 μs | 2.50 μs | 4.08 μs | 3.82 KB |
>
> — [github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa202…](https://github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa2026f14/README.md)

> | **torque** | `encode!/1` | map, binary keys | 1514.0 | 0.66 ms | 0.64 ms | 0.77 ms | 88 B |
>
> — [github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa202…](https://github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa2026f14/README.md)

> | **otp json** | `json:encode/1` | map, binary keys | 259.1 | 3.86 ms | 4.23 ms | 5.08 ms | 5.40 MB |
>
> — [github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa202…](https://github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa2026f14/README.md)

> | **jason** | `encode!/1` | map, binary keys | 134.2 | 7.45 ms | 7.31 ms | 8.52 ms | 4.96 MB |
>
> — [github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa202…](https://github.com/lpgauth/torque/blob/bcd8c6aa39c1914aa53670da9fde172aa2026f14/README.md)

</details>

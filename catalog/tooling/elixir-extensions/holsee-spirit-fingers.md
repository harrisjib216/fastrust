# SpiritFingers (SimHash NIF for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> SimHash fingerprints and similarity for Elixir as a Rust NIF, about 276x faster than the pure-Elixir packages on short strings and over 1,000x on megabyte inputs.

| | |
|---|---|
| **Beats** | The pure-Elixir SimHash packages: preciz/similarity (Similarity.simhash) and UniversalAvenue/simhash-ex |
| **Claimed result** | Benchee, Apple M3 Max, Elixir 1.19.1, Erlang 28.1.1, spirit_fingers 0.5.1: 115 bytes 1239.54 K ips vs simhash-ex 4.49 K (275.93x slower) and similarity 4.48 K (276.85x slower); 1150000 bytes 137.41 ips (0.00728 s) vs similarity 0.130 ips (7.68 s, 1055.07x slower). Older 0.4.x run: 399.92x and 470.50x at 115 bytes, 914.98x at 1150000 bytes |
| **Workload** | SimHash similarity of a string with itself, at 115 bytes and 1.15 MB (and 11.5 MB for SpiritFingers alone) |
| **Metric** | iterations per second (Benchee, 10 s run after 2 s warmup) |
| **Hardware** | Apple M3 Max, 16 cores, 128 GB |
| **OS** | macOS |
| **Toolchain** | Elixir 1.19.1, Erlang/OTP 28.1.1 (JIT); spirit_fingers 0.5.1 (Rustler 0.37, siphasher) |
| **Measured** | 2025-10 |
| **Last commit** | 2025-12-26 |
| **Platforms** | Elixir/Erlang on the BEAM, built with Rustler (Rust toolchain required) |
| **Install** | {:spirit_fingers, "~> 0.5"} in mix.exs |
| **Links** | [repository](https://github.com/holsee/spirit_fingers) · [documentation](https://hexdocs.pm/spirit_fingers) · [benchmark](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/README.md) |

## Verdict

In the author's separate Benchee comparison (v0.5.1, Apple M3 Max) SpiritFingers computed SimHash similarity of two 115-byte strings 276x faster than either pure-Elixir package (1,239.54K vs 4.49K ips) and of two 1.15 MB inputs 1,055x faster than similarity (0.00728 s vs 7.68 s per call), where simhash-ex errored. The README's '400-900x' summary comes from the older 0.4.x run. Benchee's memory column does not see the NIF's own allocations, so the 'orders of magnitude' memory claim is not shown by this data.

**Why tier A:** Runnable public Benchee project with the machine, Elixir and Erlang versions and Benchee settings printed, though written by the SpiritFingers author and without the Rust toolchain stated.

## Use it when

- You compute SimHash fingerprints or near-duplicate similarity for many documents in Elixir
- Inputs are large: the pure-Elixir packages took seconds or failed at 1.15 MB

## Skip it when

- You need fingerprints identical to another package's: hashing and shingling choices differ between implementations
- You hash very large binaries in latency-sensitive processes: the NIF runs on a normal scheduler and took 73 ms on 11.5 MB

## How it is fast

Shingling, SipHash hashing and the 64-bit weighted bit vote run in a tight Rust loop over the binary with no per-feature allocation. The Elixir packages build lists of shingles and hashes on the process heap (over 5 GB for the 1.15 MB input in similarity's case).

## What it costs

- A NIF on a normal (not dirty) scheduler: long inputs block a scheduler thread for tens of milliseconds
- Needs a Rust toolchain to compile; no precompiled NIFs

## Problems with the evidence

- Benchmarked by the SpiritFingers author
- Benchee's memory column counts only BEAM-heap allocations, so the NIF's 40 B is not its real memory use
- The README's 400-900x summary is from the older 0.4.x run
- Each case compares a string with itself

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> ### Version 0.5.1
>
> — [github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128…](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/README.md)

> Operating System: macOS CPU Information: Apple M3 Max Number of Available Cores: 16 Available memory: 128 GB Elixir 1.19.1 Erlang 28.1.1 JIT enabled: true
>
> — [github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128…](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/README.md)

> holsee/spirit_fingers          1239.54 K UniversalAvenue/simhash-ex        4.49 K - 275.93x slower +221.80 μs preciz/similarity                 4.48 K - 276.85x slower +222.54 μs
>
> — [github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128…](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/README.md)

> === Using binary size: 1150000 bytes ===
>
> — [github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128…](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/README.md)

> holsee/spirit_fingers        137.41      0.00728 s     ±3.14%      0.00722 s      0.00806 s preciz/similarity             0.130         7.68 s     ±8.42%         7.68 s         8.14 s
>
> — [github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128…](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/README.md)

> preciz/similarity             0.130 - 1055.07x slower +7.67 s
>
> — [github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128…](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/README.md)

> preciz/similarity             5.16 GB - 138427795.20x memory usage +5.16 GB
>
> — [github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128…](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/README.md)

> holsee/spirit_fingers (11.5 MB)           13.68       73.09 ms     ±1.23%       73.01 ms       75.17 ms
>
> — [github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128…](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/README.md)

> ### Version 0.4.x
>
> — [github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128…](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/README.md)

> UniversalAvenue/simhash-ex        2.15 K - 399.92x slower +463.72 μs preciz/similarity                 1.83 K - 470.50x slower +545.78 μs
>
> — [github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128…](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/README.md)

> preciz/similarity            0.0805 - 914.98x slower +12.40 s
>
> — [github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128…](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/README.md)

> "holsee/spirit_fingers" => fn -> SpiritFingers.SimHash.similarity(binary, binary) end
>
> — [github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128…](https://github.com/holsee/simhash_benchmarks/blob/d7c08eff04ffd3689b45cd128741b69d21b570ed/benchmarks/simhashing.exs)

> [Simhash Benchmarks](https://github.com/holsee/simhash_benchmarks) TL;DR 400-900x faster, orders of magnitude more memory efficient and handles large binaries where others cannot.
>
> — [github.com/holsee/spirit_fingers/blob/e9697e240d96dda0330a3d67db7eb…](https://github.com/holsee/spirit_fingers/blob/e9697e240d96dda0330a3d67db7eb86f3d4d1996/README.md)

> #[rustler::nif]
>
> — [github.com/holsee/spirit_fingers/blob/e9697e240d96dda0330a3d67db7eb…](https://github.com/holsee/spirit_fingers/blob/e9697e240d96dda0330a3d67db7eb86f3d4d1996/native/simhash/src/lib.rs)

</details>

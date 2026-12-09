# UUIDv7 (Elixir UUID v7 generator and Ecto type; Rust NIF before 1.0)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Elixir (Rust NIF through rustler in versions before 1.0.0)` · `MIT` · 🟢 active

> UUID v7 for Elixir/Ecto that dropped its Rust NIF in 1.0; the NIF's 1.72x over Ecto.UUID shrank to a 1.05x tie in pure Elixir.

| | |
|---|---|
| **Beats** | Ecto.UUID.generate/0 (UUID v4 in Elixir), Ecto's default; Uniq (pure-Elixir UUID v7) also measured |
| **Claimed result** | Rust NIF releases (Erlang 25.1.2): uuidv7 1.75 M ips vs ecto (uuid v4) 1.02 M (1.72x slower) and uniq 1.07 M; forum: 'a whopping 72% faster'. Pure-Elixir release (Erlang 27.0.1): uuidv7 1.82 M vs ecto 1.72 M (1.05x slower) and uniq 1.80 M |
| **Workload** | Benchee: generate one UUID per call with UUIDv7.generate/0, Uniq.UUID.uuid7/0 and Ecto.UUID.generate/0 (v4), 5 s warmup and 10 s timing |
| **Metric** | throughput (iterations per second) |
| **Hardware** | Apple M2 Pro, 10 cores, 16 GB |
| **OS** | macOS |
| **Toolchain** | Rust era: Elixir 1.14.2, Erlang 25.1.2, uuid crate 1.6.1 via rustler 0.30; current: Elixir 1.17.2, Erlang 27.0.1 (JIT) |
| **Measured** | 2023-12 |
| **Last commit** | 2026-04-27 |
| **Platforms** | Any Erlang/OTP platform (1.0+ has no native code) |
| **Install** | {:uuidv7, "~> 1.0"} in mix.exs |
| **Links** | [repository](https://github.com/martinthenth/uuidv7) · [documentation](https://hexdocs.pm/uuidv7) · [benchmark](https://github.com/martinthenth/uuidv7/blob/feafdf38a8675534d5acfe67e93d2741726f5c1f/README.md) |

## Verdict

The announced 72% speedup was real but small and is gone: the Rust-NIF releases generated 1.75 M UUIDs/s against Ecto.UUID's 1.02 M (1.72x, about 400 ns per id) on Erlang 25, and the author then replaced the NIF with plain Elixir in 1.0.0. The current README, on Erlang 27 with the JIT, shows the Elixir version at 1.82 M against Ecto's 1.72 M and Uniq's 1.80 M, all within 1.05x, so the Rust dependency bought nothing worth keeping and the package no longer contains any Rust.

**Why tier A:** First-party, but the Benchee script is in the repository and both READMEs print the machine, Elixir and Erlang versions and Benchee settings.

## Use it when

- You want time-ordered UUID v7 primary keys in Ecto; pick it for the ordering, not for speed

## Skip it when

- You are looking for a Rust-accelerated UUID generator: current releases are pure Elixir
- UUID generation is not a bottleneck: every option here costs well under a microsecond

## How it is fast

The 0.x releases called the Rust uuid crate's v7 generator through a precompiled NIF, saving Elixir-side binary building and random-byte handling (about 400 ns per id on Erlang 25). Version 1.0 builds the 128-bit value in Elixir from the system time and :crypto random bytes, which on Erlang 27's JIT runs about as fast as the NIF did.

## What it costs

- Versions before 1.0 shipped a NIF; 1.0 removed it, and generate_from_ms/1 became generate/1

## Problems with the evidence

- The Rust-era and pure-Elixir numbers were taken on different Elixir/Erlang versions, so the gap's disappearance is partly the JIT
- Deviations of thousands of percent in both runs; one machine
- Ecto.UUID generates v4, not v7, so the baseline does different work

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Because it’s based on Rust, the UUID generation is a whopping 72% faster than the default Ecto.UUID version 4 generator.
>
> — [elixirforum.com/t/uuidv7-a-uuid-v7-implementation-and-ecto-type-for…](https://elixirforum.com/t/uuidv7-a-uuid-v7-implementation-and-ecto-type-for-elixir-based-on-rust/56666)

> This library defers the UUID v7 implementation to the Rust create [UUID](https://crates.io/crates/uuid) using an Erlang NIF.
>
> — [github.com/martinthenth/uuidv7/blob/feafdf38a8675534d5acfe67e93d274…](https://github.com/martinthenth/uuidv7/blob/feafdf38a8675534d5acfe67e93d2741726f5c1f/README.md)

> CPU Information: Apple M2 Pro Number of Available Cores: 10 Available memory: 16 GB Elixir 1.14.2 Erlang 25.1.2
>
> — [github.com/martinthenth/uuidv7/blob/feafdf38a8675534d5acfe67e93d274…](https://github.com/martinthenth/uuidv7/blob/feafdf38a8675534d5acfe67e93d2741726f5c1f/README.md)

> uuidv7                1.75 M      570.22 ns  ±3940.19%         500 ns         667 ns uniq (uuid v7)        1.07 M      937.20 ns  ±1852.78%         916 ns        1000 ns ecto (uuid v4)        1.02 M      978.17 ns  ±1593.54%         958 ns        1042 ns
>
> — [github.com/martinthenth/uuidv7/blob/feafdf38a8675534d5acfe67e93d274…](https://github.com/martinthenth/uuidv7/blob/feafdf38a8675534d5acfe67e93d2741726f5c1f/README.md)

> ecto (uuid v4)        1.02 M - 1.72x slower +407.95 ns
>
> — [github.com/martinthenth/uuidv7/blob/feafdf38a8675534d5acfe67e93d274…](https://github.com/martinthenth/uuidv7/blob/feafdf38a8675534d5acfe67e93d2741726f5c1f/README.md)

> uuid = { version = "1.6.1", features = ["v7"] }
>
> — [github.com/martinthenth/uuidv7/blob/feafdf38a8675534d5acfe67e93d274…](https://github.com/martinthenth/uuidv7/blob/feafdf38a8675534d5acfe67e93d2741726f5c1f/native/uuidv7/Cargo.toml)

> Removes the dependency on Rust, it is now an Elixir-based implementation
>
> — [github.com/martinthenth/uuidv7/blob/dbdaabdd8ed86aea168b6d53aef6b16…](https://github.com/martinthenth/uuidv7/blob/dbdaabdd8ed86aea168b6d53aef6b1626f4ece34/CHANGELOG.md)

> Elixir 1.17.2 Erlang 27.0.1 JIT enabled: true
>
> — [github.com/martinthenth/uuidv7/blob/dbdaabdd8ed86aea168b6d53aef6b16…](https://github.com/martinthenth/uuidv7/blob/dbdaabdd8ed86aea168b6d53aef6b1626f4ece34/README.md)

> uuidv7                1.82 M      550.49 ns ±15102.40%         417 ns        1291 ns uniq (uuid v7)        1.80 M      554.54 ns ±19362.74%         417 ns        1292 ns ecto (uuid v4)        1.72 M      579.75 ns ±12640.39%         458 ns        1208 ns
>
> — [github.com/martinthenth/uuidv7/blob/dbdaabdd8ed86aea168b6d53aef6b16…](https://github.com/martinthenth/uuidv7/blob/dbdaabdd8ed86aea168b6d53aef6b1626f4ece34/README.md)

> ecto (uuid v4)        1.72 M - 1.05x slower +29.25 ns
>
> — [github.com/martinthenth/uuidv7/blob/dbdaabdd8ed86aea168b6d53aef6b16…](https://github.com/martinthenth/uuidv7/blob/dbdaabdd8ed86aea168b6d53aef6b1626f4ece34/README.md)

</details>

# rust-nrm (npm registry switcher, against nrm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Native nrm replacement whose 98-99.9% faster table times nrm as a Node process but rust-nrm as an in-process call on a mock store.

| | |
|---|---|
| **Beats** | nrm, the Node.js npm registry manager, run as a subprocess |
| **Claimed result** | ls 108.57 ms vs 137.92 µs; use 105.46 ms vs 2.0982 ms; add 108.76 ms vs 2.6138 ms; remove 97.447 ms vs 379.37 µs (nrm vs rust-nrm means) |
| **Workload** | ls, use, add and remove registry commands; nrm as a spawned process, rust-nrm as an in-process call with a mock store |
| **Metric** | time per command (Criterion) |
| **Last commit** | 2024-12-04 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install rust-nrm |
| **Links** | [repository](https://github.com/BQXBQX/rnrm) · [documentation](https://docs.rs/rust-nrm) · [benchmark](https://github.com/BQXBQX/rnrm/blob/8aa3fa3b5e95377e6a787cc8ce862a7caa5d9bb9/README.md) |

## Verdict

The table's 97.6-99.9% reductions (e.g. ls 137.92 µs vs 108.57 ms) compare two different things: the nrm side spawns the real nrm CLI, paying Node.js start-up and reading the user's registry file, while the rust-nrm side calls the CommandExecutor in-process against a mock store holding one registry, never starting a process or touching the user's configuration. A native binary should still beat a Node CLI that mostly measures interpreter start-up, but these figures leave out rust-nrm's own process start and file I/O, so the size of the gap is not measured. The project has had no commits since December 2024.

**Why tier C:** First-party; both Criterion benches are public, but they measure different scopes and no hardware or nrm version is stated.

## Use it when

- Switching npm registries often from scripts, where Node start-up for each call adds up

## Skip it when

- You need nrm features beyond ls/use/add/remove/test

## How it is fast

A compiled binary avoids starting Node.js; the measured figures additionally skip process start and config-file I/O.

## What it costs

- Separate config handling from nrm

## Problems with the evidence

- Benchmarks measure different scopes on the two sides
- Unmaintained since December 2024

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | `ls`     | 106.27 ms, 108.57 ms, 110.87 ms | 136.21 µs, 137.92 µs, 139.85 µs | -99.87% (rust-nrm is faster) | | `use`    | 102.87 ms, 105.46 ms, 108.01 ms | 1.9379 ms, 2.0982 ms, 2.2669 ms | -98.02% (rust-nrm is faster) | | `add`    | 106.83 ms, 108.76 ms, 110.57 ms | 2.4322 ms, 2.6138 ms, 2.7835 ms | -97.60% (rust-nrm is faster) | | `remove` | 95.288 ms, 97.447 ms, 99.657 ms | 369.44 µs, 379.37…
>
> — [github.com/BQXBQX/rnrm/blob/8aa3fa3b5e95377e6a787cc8ce862a7caa5d9bb…](https://github.com/BQXBQX/rnrm/blob/8aa3fa3b5e95377e6a787cc8ce862a7caa5d9bb9/README.md)

> let mut cmd = Command::new("nrm");
>
> — [github.com/BQXBQX/rnrm/blob/8aa3fa3b5e95377e6a787cc8ce862a7caa5d9bb…](https://github.com/BQXBQX/rnrm/blob/8aa3fa3b5e95377e6a787cc8ce862a7caa5d9bb9/benches/nrm_benchmark.rs)

> // Create a mock store             let mut store = Store {                 registries: std::collections::HashMap::new(),             };
>
> — [github.com/BQXBQX/rnrm/blob/8aa3fa3b5e95377e6a787cc8ce862a7caa5d9bb…](https://github.com/BQXBQX/rnrm/blob/8aa3fa3b5e95377e6a787cc8ce862a7caa5d9bb9/benches/rnrm_benchmark.rs)

> let mut executor = CommandExecutor::new(store);                 executor.execute(Commands::Ls).await;
>
> — [github.com/BQXBQX/rnrm/blob/8aa3fa3b5e95377e6a787cc8ce862a7caa5d9bb…](https://github.com/BQXBQX/rnrm/blob/8aa3fa3b5e95377e6a787cc8ce862a7caa5d9bb9/benches/rnrm_benchmark.rs)

</details>

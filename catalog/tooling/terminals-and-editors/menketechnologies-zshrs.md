# zshrs (zsh-compatible shell with a bytecode VM and JIT)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> zsh port in Rust with a bytecode VM, Cranelift JIT and in-process coreutils; faster than zsh at command substitution and string appends, slower at start-up and loops.

| | |
|---|---|
| **Beats** | zsh 5.9 (zsh 5.9.2 for the recursive-glob test), with fish, nushell, bash, ksh, mksh and dash in the cross-shell table |
| **Claimed result** | Claimed: builtins 2000-5000x per invocation (2-5ms fork overhead → 0.001ms builtin call); warm vs cold script 7ms vs 717ms. Measured, mean ms, zshrs vs zsh: startup 7.4 vs 4.6, arithmetic loop 178.4 vs 122.3, function calls 124.8 vs 107.6, string append 23.8 vs 52.4, command substitution 90.3 vs 268.9, external spawn 226.1 vs 315.4, glob 7.0 vs 3.9; recursive **/*.rs 58.4 (parallel) and 99.6 (serial) vs 89.1. |
| **Workload** | Shell micro-workloads run with config files skipped: no-op start-up, a 100,000-iteration arithmetic loop, 20,000 function calls, 5,000 string appends, 500 command substitutions, 200 spawns of /usr/bin/true, a sort pipeline and globs; recursive globs over 30,000 files in 1,100 directories |
| **Metric** | mean wall time (hyperfine, 3 warm-ups, 15 runs) |
| **Hardware** | Apple Silicon Mac (18 logical cores; model not named) |
| **OS** | macOS (Darwin 25.6.0 arm64) |
| **Toolchain** | zshrs 0.13.27 and 0.13.34 release builds; rustc not stated |
| **Measured** | 2026-10-10 |
| **Last commit** | 2026-12-08 |
| **Platforms** | macOS and Linux; x86-64 and aarch64 JIT |
| **Install** | cargo install zshrs |
| **Links** | [repository](https://github.com/MenkeTechnologies/zshrs) · [documentation](https://docs.rs/zshrs) · [benchmark](https://github.com/MenkeTechnologies/zshrs/blob/95394066a496f3d968a2f2e6c437fb14d4c0d40a/README.md) |

## Verdict

The 2000-5000x builtin figure is arithmetic from an assumed 2-5 ms fork cost, and the 100x is cached versus uncached compilation of its own scripts. In the project's hyperfine table against zsh, zshrs is slower at start-up, arithmetic loops, function calls and globbing, and faster at string appends, command substitution and spawning; recursive globbing wins only through parallel descent.

**Why tier C:** First-party hyperfine runs with the scripts in the repository (bench/run.sh, bench/rglob.sh), versions and run counts, on an unnamed Apple Silicon Mac; no rustc version.

## Use it when

- Scripts dominated by command substitution, string building or coreutils calls that zshrs runs in-process
- Large recursive globs on many-core machines, where parallel descent helps

## Skip it when

- Interactive start-up time or arithmetic and function-heavy scripts: zsh was faster in the project's own table
- You need exact zsh behaviour in production; it is a young reimplementation

## How it is fast

Commands compile to fusevm bytecode, hot blocks go to a Cranelift JIT, compiled chunks are cached across runs as rkyv images, a persistent worker pool replaces fork+exec, and 48 coreutils commands run as in-process builtins.

## What it costs

- Caches compiled bytecode under ~/.zshrs/
- A large workspace with a JIT and daemon instead of a small C binary

## Problems with the evidence

- The 2000-5000x and 100x figures are not comparisons with zsh
- The cross-shell table has zshrs behind zsh on four of eight workloads
- Serial recursive globbing was slower than zsh on every pattern
- Unnamed machine; single host

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> **Speedup: 2000-5000x** per invocation (2-5ms fork overhead → 0.001ms builtin call).
>
> — [github.com/MenkeTechnologies/zshrs/blob/95394066a496f3d968a2f2e6c43…](https://github.com/MenkeTechnologies/zshrs/blob/95394066a496f3d968a2f2e6c437fb14d4c0d40a/README.md)

> **Benchmark: 100x warm start speedup**  ``` Cold (cache miss):  717ms  — lex + parse + compile + cache write + execute Warm (cache hit):     7ms  — deserialize + execute ```
>
> — [github.com/MenkeTechnologies/zshrs/blob/95394066a496f3d968a2f2e6c43…](https://github.com/MenkeTechnologies/zshrs/blob/95394066a496f3d968a2f2e6c437fb14d4c0d40a/README.md)

> Mean wall time in milliseconds, lower is better. Release build of zshrs 0.13.27; hyperfine --warmup 3 --runs 15; Darwin 25.6.0 arm64; generated 2026-10-10 13:42:51 UTC. Source: `bench/results.md`.  | Workload | zshrs | zsh | fish | nu | bash | ksh | mksh | dash | |:---|---:|---:|---:|---:|---:|---:|---:|---:| | Startup (no-op) | 7.4 | 4.6 | 5.9 | 11.0 | 6.5 | 5.5 | 2.3 | 2.3 | | Arithmetic loop (1…
>
> — [github.com/MenkeTechnologies/zshrs/blob/95394066a496f3d968a2f2e6c43…](https://github.com/MenkeTechnologies/zshrs/blob/95394066a496f3d968a2f2e6c437fb14d4c0d40a/README.md)

> Mean wall time in milliseconds, lower is better. Release build of zshrs 0.13.34; zsh 5.9.2; 30000 files in 1100 directories; 18 logical cores; hyperfine --warmup 3 --runs 15; Darwin 25.6.0 arm64; generated 2026-10-13 21:24:48 UTC. Source: `bench/results_rglob.md`.  | Pattern | zsh | zshrs (parallel) | zshrs (serial) | |:---|---:|---:|---:| | `**/*` | 131.3 | 104.7 | 151.0 | | `**/*.rs` | 89.1 | 58…
>
> — [github.com/MenkeTechnologies/zshrs/blob/95394066a496f3d968a2f2e6c43…](https://github.com/MenkeTechnologies/zshrs/blob/95394066a496f3d968a2f2e6c437fb14d4c0d40a/README.md)

</details>
